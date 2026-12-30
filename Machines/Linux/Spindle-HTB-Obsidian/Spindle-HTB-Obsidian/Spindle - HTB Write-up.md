---
title: "Spindle — Hack The Box Write-up"
platform: "Hack The Box"
machine: "Spindle"
os: "Linux"
difficulty: "Easy"
topics:
  - reconnaissance
  - Langflow
  - LiteLLM
  - container security
  - MCP
  - ONNX Runtime
  - systemd
  - privilege escalation
status: "Completed"
source: "https://medium.com/@z9mohamed74/spindle-htb-write-up-0446b753b3da"
---

# Spindle — Hack The Box Write-up

> [!abstract] Overview
> Spindle is a Linux machine built around modern AI application infrastructure. The path described in the source article moves from a Langflow instance, through an internal LiteLLM gateway, and finally to a privileged ONNX model-loading service. The important theme is that each component creates a trust boundary: web application code execution, container-to-host communication, and a privileged native-library loader.

> [!info] Source and scope
> This note is based primarily on Mohamed Abd almalek's [Spindle — HTB Write-up](https://medium.com/@z9mohamed74/spindle-htb-write-up-0446b753b3da) and the screenshots in the supplied `Spindle.zip`.
>
> The article reports the CVE identifiers and technical behavior described below. This note explains those claims; it does not independently establish that the CVE identifiers, affected versions, or exploitability claims have been verified by the vendors. Treat the commands and findings as lab notes for the authorized HTB target only.

## 1. Attack-chain overview

```text
External attacker
      |
      | HTTP :80
      v
 nginx / spindle.htb
      |
      v
 Langflow 1.10.0
      |
      | auto-login token + unsafe Python validation
      v
 Code execution inside Langflow container
      |
      | inspect live process environment
      v
 Discover internal LiteLLM gateway
      |
      | MCP stdio test endpoint
      v
 Code execution as litellm on the host
      |
      | writable model package + watched manifest
      v
 systemd restarts model server as root
      |
      | ONNX Runtime loads custom native library
      v
 Root context
```

The key transitions are:

1. **Web application → container:** an unauthenticated Langflow path leads to Python code execution inside the application container.
2. **Container → host:** a reachable service on the Docker host exposes an MCP test feature that, according to the article, launches a local process.
3. **Unprivileged host user → root service:** a low-privileged account can influence files consumed by a model server that runs as root.

The machine is not simply about finding one vulnerable service. It is about connecting several individually understandable weaknesses.

---

## 2. Reconnaissance

### 2.1 Full TCP port scan

The article begins with a full TCP scan:

```bash
nmap -p- --min-rate=1000 -Pn <TARGET_IP>
```

**What the options mean**

| Option | Meaning |
|---|---|
| `-p-` | Scan all TCP ports rather than only Nmap's default top ports. |
| `--min-rate=1000` | Ask Nmap to send probes at a minimum rate; this can be aggressive and may be unsuitable for fragile systems. |
| `-Pn` | Skip host discovery and treat the target as online. |

The reported result contains two open ports:

| Port | Service | Reported software |
|---|---|---|
| 22/tcp | SSH | OpenSSH 10.2p1 Ubuntu |
| 80/tcp | HTTP | nginx 1.28.3 Ubuntu |

The HTTP service redirects to `spindle.htb`.

> [!important] Why the hostname matters
> A web server can host multiple websites on one IP address. The HTTP `Host` header tells the server which virtual host the client wants. If the application redirects to a machine-specific hostname, add the hostname-to-IP mapping to your lab machine's hosts file before browsing.

The article uses:

```text
<TARGET_IP> spindle.htb
```

Add that mapping to `/etc/hosts` with administrator privileges on your own lab machine. Replace the placeholder with the IP assigned to your HTB instance.

### 2.2 Identify the web application

Opening `http://spindle.htb/` reveals a Langflow instance. The article identifies the version as **Langflow 1.10.0**.

Langflow is a visual workflow builder for AI applications. Instead of writing every integration manually, a developer can connect components—such as prompts, language models, data sources and tools—into a workflow.

That architecture matters for security because a workflow platform may:
- store API credentials;
- execute or validate user-defined component code;
- communicate with internal services;
- expose administrative APIs.

A workflow builder therefore deserves the same scrutiny as any other application that processes code and secrets.

> [!question] Recon checkpoint
> At this point, what do we know?
> - The target is a Linux host.
> - SSH and HTTP are exposed.
> - HTTP uses a virtual host named `spindle.htb`.
> - The web application is reported to be Langflow 1.10.0.
>
> The next task is to understand the application's authentication and code-validation behavior.

> **Langflow application interface shown in the supplied screenshots.**

![[Attachments/03-Pasted-image-3-.png]]


---

## 3. Initial foothold — Langflow

### 3.1 The vulnerability chain described by the article

The article associates the initial foothold with **CVE-2026-9198** and describes two linked behaviors:

1. An auto-login API endpoint issues a privileged token when automatic login is enabled.
2. A code-validation endpoint evaluates supplied Python component code using `exec()`.

These behaviors are dangerous together. The first removes the authentication barrier; the second provides a path from submitted code to server-side Python execution.

### 3.2 Why the auto-login setting matters

An endpoint that returns an access token is effectively an authentication mechanism. If an application is configured to automatically log in users and that behavior is exposed to unauthenticated visitors, the application may issue a token without proving the visitor's identity.

A token is not just a random string. In a bearer-token design, possession of the token is sufficient to authenticate requests that accept it. That is why a privileged token must be protected like a password.

The article reports that the endpoint returns a `SUPERUSER` token. A superuser token can potentially reach administrative functionality, so the impact is much greater than an ordinary guest session.

### 3.3 Why Python `exec()` is sensitive

Python's `exec()` evaluates Python code dynamically. It is useful for legitimate plugin systems and developer tools, but it is dangerous when untrusted users can control the input.

The article's second observation involves **default argument evaluation**.

Consider this harmless example:

```python
def example(value=2 + 3):
    return value
```

Python evaluates the default expression when the function definition is executed, not each time the function is called. The default value is then stored with the function.

That distinction becomes security-critical if the default expression has side effects. If a service executes attacker-controlled Python source merely to validate a component, code embedded in a function definition may run during validation—even if the function is never called.

**The underlying design failure:** validation is being performed by executing code rather than by safely parsing and checking its structure.

### 3.4 Understanding the proof-of-execution response

The article describes running a subprocess and arranging for its output to appear in an exception raised during validation.

The concept is:

1. Python evaluates the function definition.
2. The default expression runs.
3. The expression invokes a subprocess.
4. The subprocess output is captured.
5. An exception is raised containing the captured output.
6. The API returns an error response that may expose that message.

This is an example of an **error-based output channel**. The application does not need to provide a dedicated command-output API: an error message can unintentionally become that channel.

> [!warning] Security lesson
> Error messages should not disclose command output, secrets, internal paths, stack traces, or other sensitive runtime information. Detailed diagnostics belong in protected server-side logs, not in responses available to untrusted clients.

### 3.5 The supplied exploit script: an important code-quality observation

The uploaded archive contains `exploit.py`, which identifies itself as a Langflow RCE proof of concept. Its string construction uses `%s` to insert a command into generated Python source.

The article recommends `%r` instead. The difference is important:

- `%s` inserts a string representation without automatically making it a valid Python string literal.
- `%r` uses Python's representation of the value, which includes appropriate quoting and escaping for a string literal.

This is a general lesson about generating source code: string interpolation is not a safe substitute for structured data handling. Even in a lab proof of concept, quoting mistakes can make generated code syntactically invalid or change its meaning.

I have not embedded the executable proof-of-concept script in this note. The explanation preserves the relevant code-review lesson without making an exploit script the centerpiece of the study material.

> **The supplied screenshot shows the Langflow code-validation/API testing context.**

![[Attachments/05-Pasted-image-5-.png]]
> **Browser view of the Langflow interface from the supplied archive.**

![[Attachments/04-Pasted-image-4-.png]]


---

## 4. Enumerating the Langflow container

After the initial foothold, the article reports a shell inside the Langflow Docker container, running as the `user` account.

The next phase is not to immediately guess passwords. It is to understand the application environment and identify where the application stores configuration and credentials.

### 4.1 Application data and the SQLite database

The article highlights two locations:

```text
/app/data/.cache/langflow/secret_key
/app/.venv/lib/python3.14/site-packages/langflow/langflow.db
```

The first is described as a key used by Langflow's credential-encryption mechanism. The second is a SQLite database containing application state, including a `variable` table.

**Why inspect application data?**

Modern applications often keep useful information in more than one place:

- environment variables configure the running process;
- database rows store application settings and user-created objects;
- cache directories may contain keys or temporary state;
- workflow definitions may reveal internal service URLs;
- virtual environments reveal installed packages and versions.

The database is valuable not because every stored value will be usable, but because it can reveal how the application was configured.

### 4.2 Encrypted credentials and the failed decryption attempt

The article describes trying to reconstruct Langflow's Fernet key derivation manually. Those attempts returned `InvalidToken`.

Fernet is a symmetric authenticated-encryption format from the Python `cryptography` ecosystem. In simplified terms, decryption requires the correct key and a valid token. If either is wrong—or if the stored data is not a compatible Fernet token—decryption fails.

The article then tries the application's own decryption function. That function returns the ciphertext unchanged, which suggests the database value is not the intended credential path in this instance.

**Why this is a useful troubleshooting lesson**

A failed decryption attempt does not automatically mean the cryptographic algorithm is broken. Possible explanations include:

- the wrong key was selected;
- the value was encrypted by a different application version;
- the database value is stale;
- the value is not actually a Fernet token;
- the application intentionally handles decryption failure without raising an obvious error.

When possible, use the application's own supported code and configuration rather than independently reimplementing its cryptographic behavior. But do not assume that every encrypted database value is relevant to the intended solution.

### 4.3 Live process environment

The article's key discovery is that the process environment contains:

```text
OPENAI_API_KEY=...
OPENAI_API_BASE=http://172.17.0.1:4000/v1
```

The secret value is intentionally omitted here.

Linux exposes process information through `/proc`. The environment of a process is represented in `/proc/<PID>/environ`, with entries separated by null bytes.

The important conceptual distinction:

- **Configuration on disk** describes what an application may have been configured to use.
- **The live process environment** describes values supplied to the running process.

The latter can be more authoritative when investigating the behavior of a currently running service.

> [!danger] Secret-handling note
> Environment variables can expose API keys and other credentials to users who can inspect the relevant process. Avoid printing secrets into shared terminals, screenshots, shell history, or public notes. Redact them before documenting findings.

### 4.4 The internal address is the next clue

The value `172.17.0.1` is commonly used as the default Docker bridge gateway on Linux installations.

A Docker bridge network allows containers to communicate with other endpoints on the bridge. The gateway address often provides a route from a container to the Docker host.

The configuration therefore suggests that the Langflow container is not sending model requests directly to an external provider. Instead, it is configured to use an internal service at:

```text
http://172.17.0.1:4000/v1
```

That is a major architectural discovery: the container can reach a service running on the host.

> **Environment/configuration evidence from the supplied screenshots. Treat displayed credentials as sensitive and do not reuse them.**

![[Attachments/11-Pasted-image-11-.png]]
> **Terminal evidence from the container-enumeration stage.**

![[Attachments/09-Pasted-image-9-.png]]


---

## 5. Discovering LiteLLM

### 5.1 What LiteLLM does

LiteLLM is an LLM proxy and gateway. It provides a common API interface for applications that need to communicate with different language-model providers.

A simplified architecture looks like this:

```text
Langflow
   |
   | OpenAI-compatible API request
   v
LiteLLM gateway
   |
   +---- Provider A
   +---- Provider B
   +---- Provider C
```

The application can use one API format while LiteLLM handles provider-specific details.

This is operationally convenient, but it also creates a sensitive central service. A gateway may hold provider credentials, master keys, routing configuration and access to multiple model backends.

### 5.2 Confirming the service from configuration

The article finds the internal base URL in a custom Langflow workflow stored in the SQLite database:

```text
http://172.17.0.1:4000/v1
```

This illustrates why workflow definitions should be included in application enumeration. A visual workflow is not merely a diagram; it can contain real configuration values that describe the internal architecture.

The article reports that the service root responds with a LiteLLM Swagger interface.

Swagger/OpenAPI documentation describes an application's API routes, request formats and response structures. In a security assessment, exposed API documentation can make it easier to understand the intended functionality and identify sensitive administrative endpoints.

> **API request/response evidence associated with the internal gateway.**

![[Attachments/12-Pasted-image-12-.png]]


---

## 6. LiteLLM and the MCP integration

### 6.1 What MCP means

**MCP** stands for Model Context Protocol. It is a protocol for connecting AI applications to external tools and data sources.

A simplified MCP arrangement can look like this:

```text
AI application
      |
      v
MCP client / gateway
      |
      v
MCP server
      |
      +---- tools
      +---- resources
      +---- prompts
```

MCP servers can use different transports. The article focuses on `stdio`, where a client starts a local process and communicates with it through standard input and standard output.

This transport is powerful because it is designed to launch local programs. That also means a service that accepts arbitrary process configuration must treat that configuration as highly sensitive.

### 6.2 The test endpoint behavior described in the article

The article identifies two LiteLLM routes:

```text
POST /mcp-rest/test/connection
POST /mcp-rest/test/tools/list
```

The intended purpose is to test an MCP server configuration before saving it.

According to the article, the test functionality accepts a `stdio` configuration containing a command and arguments, then starts that process on the machine running the LiteLLM proxy.

The security issue is not simply that an API accepts JSON. It is that user-controlled configuration influences **which local process is launched**.

A safe design would need strong controls around:
- who can access the endpoint;
- which commands and arguments are permitted;
- which operating-system identity runs the process;
- whether the process is sandboxed;
- what files and network resources it can access;
- how its output and errors are handled.

### 6.3 Authentication behavior and the master key

The article compares two kinds of responses:

- no API key produces an authentication error;
- a non-empty but arbitrary key passes an initial check and fails later with a database-related error.

This is a useful example of why error messages need careful interpretation. Passing one authentication-related check does not prove that a caller has the intended privileges. It may only show that the request passed an early validation layer.

The article then finds a `LITELLM_MASTER_KEY` in the process environment and reports that its value matches the configured OpenAI-compatible key.

A master key is a high-impact secret. Depending on the gateway's configuration, it can authorize administrative or privileged operations. It should not be exposed to application users or placed in a container environment unless that access is necessary and tightly controlled.

> [!important] Do not copy secrets into your notes
> The original screenshots may contain live-looking credential strings. This write-up intentionally redacts them. In a real assessment, record the secret's location and purpose, not its raw value.

### 6.4 The trust-boundary failure

The important finding is that the LiteLLM process is running on the host, while Langflow is running inside a container.

If a feature exposed by the host service starts a process on behalf of a request originating from the container, the resulting process executes in the host's security context—not automatically inside the original container.

This is the conceptual reason the chain crosses the container boundary.

> **LiteLLM/API evidence from the supplied archive.**

![[Attachments/02-Pasted-image-2-.png]]
> **Terminal evidence from the gateway interaction stage.**

![[Attachments/06-Pasted-image-6-.png]]


---

## 7. Host access — understanding the pivot

The article reports that the next shell is running as:

```text
User: litellm
Hostname: spindle
```

The hostname change is an important observation.

Before the pivot, the shell was inside the Langflow container. After the pivot, the shell identifies the actual host machine.

### 7.1 Why identity and hostname are both useful

When assessing a shell, check at least:

| Evidence | What it tells you |
|---|---|
| Current username | Which local account is running the process. |
| Hostname | Which system or container the shell appears to be on. |
| Process environment | Which application configuration is inherited. |
| Filesystem layout | Which filesystem and mount namespace are visible. |
| Network interfaces/routes | Which network environment the process can access. |

No single indicator should be trusted in isolation. A container can have a custom hostname, and a host can run many services under different accounts. Correlate several observations.

### 7.2 User flag

The article reports obtaining the user flag from the `litellm` account's home directory.

In an HTB write-up, the important evidence is not the flag string itself. It is the account context and the fact that the service-level weakness provided access to the host.

> [!success] User-stage conclusion
> The initial web application compromise was not the end of the chain. It provided visibility into an internal gateway, and the gateway's process-launch behavior created a route to a host-level account.

> **Screenshot showing the host-side shell context from the supplied archive.**

![[Attachments/08-Pasted-image-8-.png]]


---

## 8. Privilege escalation — ONNX Runtime custom operators

### 8.1 What ONNX is

ONNX stands for Open Neural Network Exchange. It is a format for representing machine-learning models so they can be used by different frameworks and runtimes.

ONNX Runtime executes ONNX models. It can also support custom operators—additional operations implemented outside the standard operator set.

A custom operator can be supplied as a native shared library, commonly a `.so` file on Linux.

### 8.2 Why loading a shared library is security-sensitive

A Linux shared library is not merely passive data. Loading it maps native code into a process.

Native libraries can contain initialization routines. In C and C++, a constructor function can be configured to execute when the library is loaded.

This means that a program may execute native code as a side effect of loading a library, even before it calls a particular custom operator.

This behavior is legitimate for plugin systems, but it makes library-loading paths security-sensitive.

### 8.3 The model-loader logic

The article shows a simplified loader that:

1. Reads a JSON manifest.
2. Reads a list of custom operator paths.
3. Resolves each path relative to the model package.
4. Checks whether the resolved path remains inside the package directory.
5. Registers each library with ONNX Runtime.
6. Creates an inference session.

The path check is intended to prevent a path traversal from escaping the package directory.

However, **path containment and file trust are different security properties**.

A path can be safely located inside an approved directory while the file at that path is still untrusted or attacker-controlled.

For example:

- Path validation asks: "Does this path remain inside the allowed directory?"
- File-integrity validation asks: "Is this the exact trusted library that the administrator approved?"
- Permission validation asks: "Who can create, replace, or modify this file?"

All three matter.

### 8.4 File ownership is the decisive clue

The article reports that the model directory is writable by the `litellm` account.

That matters because the loader trusts files in that directory. If a low-privileged account can change a file that a privileged process later loads, the privileged process may consume attacker-controlled native code.

The weakness is therefore a mismatch between:
- the identity allowed to modify model package files; and
- the identity used to load and execute those files.

### 8.5 The systemd relationship

The article identifies two systemd units:

- a path unit that watches the model manifest;
- a service unit that restarts the model server when the manifest changes.

It also reports that the model server runs as `root`.

A systemd path unit can monitor filesystem changes and activate another unit when a configured path changes. This is useful for automated deployment and reload workflows.

But a privileged reload mechanism becomes dangerous if an unprivileged user can modify the content that the privileged service consumes.

The trust chain is:

```text
litellm account can modify model package
                |
                v
manifest change is observed by systemd
                |
                v
model-loader service is activated
                |
                v
model server restarts as root
                |
                v
root process loads configured custom library
```

The critical issue is not that systemd is insecure. The issue is that a privileged service trusts mutable input controlled by a less-privileged account.

> **Model directory ownership and permissions shown in the supplied screenshots.**

![[Attachments/16-Pasted-image-16-.png]]
> **The current model package contents shown in the supplied screenshots.**

![[Attachments/17-Pasted-image-17-.png]]
> **Additional model-loader and filesystem evidence.**

![[Attachments/14-Pasted-image-14-.png]]
> **Manifest/configuration evidence from the model-loader stage.**

![[Attachments/15-Pasted-image-15-.png]]


---

## 9. The `nosuid` observation

The article describes an unsuccessful attempt to use a SUID binary in `/tmp`.

### 9.1 What SUID means

On Linux, the Set User ID permission bit can cause an executable to run with the effective user ID of the file's owner, rather than simply the identity of the user who launched it.

A root-owned executable with SUID set can therefore have elevated behavior. This is why SUID files need careful auditing.

### 9.2 What `nosuid` does

The `nosuid` mount option tells the kernel not to honor SUID and SGID permission bits for files on that mounted filesystem.

This is a defense-in-depth measure. Temporary directories are often mounted with restrictive options because they are intended for temporary data, not trusted privileged executables.

The lesson from the article is that a security mechanism can be working exactly as intended even when an attempted technique fails.

For defenders, `nosuid` is useful but not sufficient on its own. It does not prevent a privileged service from loading an untrusted shared library from a writable directory.

---

## 10. Root-stage conclusion

The article reports that the final privileged action is triggered when the model server loads a custom operator library after the manifest changes.

The important security concept is **execution in the loader's privilege context**.

If a process running as root loads an untrusted native library, that library's initialization code executes with the privileges of that process unless additional isolation changes the effective security context.

This is why plugin loading must be treated as code execution, not as ordinary file parsing.

> [!success] Root-stage conclusion
> The final privilege boundary fails because a lower-privileged account can influence a native library that a root-owned service loads. The manifest watcher automates the reload, connecting the writable directory to the privileged process.

> **Final-stage terminal evidence included in the supplied screenshots.**

![[Attachments/10-Pasted-image-10-.png]]
> **Additional terminal output from the model-loader stage.**

![[Attachments/13-Pasted-image-13-.png]]
> **Additional evidence screenshot from the supplied archive.**

![[Attachments/18-Pasted-image-18-.png]]


---

## 11. Root-cause analysis

The machine demonstrates three distinct classes of trust-boundary failure.

| Stage | Weakness | Security impact |
|---|---|---|
| Langflow | Unauthenticated privileged token issuance combined with unsafe dynamic code execution | Application/container code execution |
| LiteLLM | MCP test functionality reportedly launches configured local processes | Host-side process execution under the proxy account |
| ONNX model loader | Privileged process loads native code from a directory writable by a lower-privileged account | Root-context code execution |

### 11.1 Why the chain works

Each stage exposes information or functionality that makes the next stage possible:

- Langflow provides a foothold and access to its runtime configuration.
- The runtime environment reveals the internal gateway address and credentials.
- The gateway exposes process-launch functionality.
- The host account can write to the model package.
- A root service loads a library selected through a mutable manifest.

The overall lesson is that a system's security is determined by the relationships between components, not only by the security of each component considered separately.

---

## 12. Defensive recommendations

The same chain can be used as a defensive review checklist.

### 12.1 Langflow

- Disable automatic login in production.
- Require authentication for administrative APIs.
- Never execute untrusted component code as a validation technique.
- Prefer static parsing, schema validation and isolated execution.
- Keep Langflow patched and monitor vendor security advisories.
- Avoid exposing detailed exception output to clients.

### 12.2 Container and secret management

- Do not place broad host-level credentials in application containers.
- Give each service only the secrets it needs.
- Restrict access to process environments and sensitive application files.
- Use a dedicated secret manager where appropriate.
- Avoid mounting host directories into containers with unnecessary write access.
- Restrict container-to-host network access.

### 12.3 LiteLLM and MCP

- Protect administrative and test endpoints with strong authentication and authorization.
- Restrict which MCP transports and commands can be configured.
- Apply allowlists to approved executables and arguments.
- Run tool processes with minimal privileges.
- Use process isolation, filesystem restrictions and network controls.
- Treat master keys as high-value secrets and rotate exposed credentials.

### 12.4 ONNX model-loading pipeline

- Make model packages writable only by a trusted deployment identity.
- Do not let low-privileged service accounts replace native libraries.
- Verify library integrity using trusted hashes or signatures.
- Use an explicit allowlist of approved custom operators.
- Separate model upload/deployment from model execution.
- Run model servers as an unprivileged account whenever possible.
- Use systemd sandboxing and restrictive service settings.
- Ensure that a manifest change cannot cause unreviewed native code to be loaded by a privileged process.

### 12.5 systemd

- Review every privileged service that consumes files from writable locations.
- Audit path units and their associated services together.
- Check ownership and permissions of watched files and parent directories.
- Avoid running a model-serving process as root unless strictly necessary.
- Consider controls such as `NoNewPrivileges`, `ProtectSystem`, `ProtectHome`, `PrivateTmp`, and filesystem access restrictions where compatible with the service.

---

## 13. Important concepts to remember

| Concept | Meaning |
|---|---|
| Virtual host | Multiple websites served from one IP, selected using the HTTP host name. |
| Bearer token | A credential where possession of the token grants the associated access. |
| `exec()` | Python function that dynamically executes Python code. |
| Default argument evaluation | Python evaluates default parameter expressions when a function is defined. |
| Fernet | Authenticated symmetric-encryption format from Python's cryptography ecosystem. |
| `/proc` | Linux pseudo-filesystem exposing process and kernel information. |
| Docker bridge gateway | Network gateway that can provide a route between a container and its host. |
| LiteLLM | Proxy/gateway for routing LLM API requests. |
| MCP | Protocol for connecting AI applications to tools and contextual resources. |
| `stdio` transport | Communication with a local process through standard input and output. |
| ONNX | Portable representation format for machine-learning models. |
| Shared library | Native code that can be loaded into a process at runtime. |
| Library constructor | Initialization function that can run when a shared library is loaded. |
| systemd path unit | Unit that watches filesystem paths and can activate another unit. |
| SUID | Permission bit that can make an executable use its file owner's effective UID. |
| `nosuid` | Mount option that prevents SUID/SGID bits from being honored on that filesystem. |

---

## 14. Lessons learned

1. **Enumerate the application, not just the ports.** Workflow definitions, environment variables and application databases can reveal internal architecture.
2. **Understand the runtime.** The environment of a running process may reveal the actual configuration more accurately than stale database values.
3. **Treat validation code as a security boundary.** Executing user-supplied source code to validate it is fundamentally unsafe.
4. **Understand container networking.** A container is not automatically isolated from every service on its host.
5. **Treat process-launch features as privileged capabilities.** An endpoint that starts local processes needs strict authorization and isolation.
6. **Treat native plugin loading as code execution.** A `.so` file is executable code, not passive model metadata.
7. **Check ownership, not only path traversal.** A path can remain inside an approved directory while still pointing to an untrusted file.
8. **Review systemd units as a group.** A path watcher and the service it activates form one security-sensitive workflow.
9. **Do not mistake a failed technique for a broken defense.** `nosuid` is a deliberate kernel protection.
10. **Keep secrets out of reports.** Record where a credential was found and what it enabled, but redact its value.

---

## 15. Final attack-path summary

```text
1. Discover SSH and HTTP.
2. Identify spindle.htb and the Langflow application.
3. Understand the reported Langflow authentication/code-validation weakness.
4. Obtain execution inside the Langflow container.
5. Enumerate application files, database state and process configuration.
6. Discover the internal LiteLLM gateway.
7. Understand the MCP test endpoint's process-launch behavior.
8. Reach the host as the litellm service account.
9. Enumerate the ONNX model-loading pipeline.
10. Identify the writable model package and privileged systemd service.
11. Understand how the manifest watcher causes a privileged model reload.
12. Identify the unsafe native-library trust relationship.
```

## 16. References

- **Primary walkthrough:** [Spindle — HTB Write-up by Mohamed Abd almalek](https://medium.com/@z9mohamed74/spindle-htb-write-up-0446b753b3da)
- **Langflow:** [Official website](https://www.langflow.org/)
- **LiteLLM:** [Official documentation](https://docs.litellm.ai/)
- **Model Context Protocol:** [Official documentation](https://modelcontextprotocol.io/)
- **ONNX Runtime:** [Official documentation](https://onnxruntime.ai/)
- **systemd:** [systemd documentation](https://www.freedesktop.org/software/systemd/man/)

> [!note] Source caveat
> The attack sequence and machine-specific findings above follow the supplied Medium write-up. The defensive explanations and conceptual definitions are supplementary context. Verify version-specific behavior and CVE details against official advisories before using them in a real security assessment.

---

# End of Spindle notes
