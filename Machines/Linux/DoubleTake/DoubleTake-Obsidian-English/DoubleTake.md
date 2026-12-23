---
title: DoubleTake — HTB Write-up
platform: Hack The Box
machine: DoubleTake
os: Linux
difficulty: Easy
date: 2026-12-01
status: Partial
revision: 3
language: English
tags: [HTB, CTF, Linux, Docker, writeup]
---
# DoubleTake — HTB Write-up

> [!info] Lab information
> **Target:** `10.129.75.5` (previous HTB session)  
> **Environment:** Kali Linux  
> Commands are intended only for an authorized lab. Each Bash block can be copied separately.

## Table of Contents
- [[#0. Environment Setup]]
- [[#1. Reconnaissance]]
- [[#2. Initial Access]]
- [[#3. Container Enumeration]]
- [[#4. Credential Storage]]
- [[#5. Web Enumeration]]
- [[#6. Privilege Escalation]]
- [[#7. Evidence and Conclusion]]

## 0. Environment Setup
**Environment:** Kali Linux. The following commands prepare a local working directory.

```bash
mkdir -p ~/doubletake
```
`-p` — does not report an error if the directory already exists.

```bash
cd ~/doubletake
```
Changes to the working directory.

```bash
python3 -m venv .venv
```
Creates an isolated Python virtual environment.

```bash
source .venv/bin/activate
```
Activates the virtual environment. The terminal may display the `(.venv)` prefix.

```bash
python3 --version
```
Checks whether Python is installed and displays its version.

## 1. Reconnaissance
**Environment:** Kali Linux. Objective: identify services and their versions.

```bash
nmap -sCV 10.129.75.5
```

`-sC` enables default NSE scripts; `-sV` enables service version detection. The IP address may change in a new session.

![[assets/evidence-01.png]]

### Saving Scan Results
```bash
nmap -p22,80 -sC -sV 10.129.75.5 -oN nmap_svc.txt
```
`-p` selects ports; `-oN` saves results to a plain-text file. Use only within an authorized HTB session.

```bash
cat nmap_svc.txt
```
Displays the saved results.

| Port | Service | Version |
|---|---|---|
| 22/tcp | SSH | OpenSSH 10.6 |
| 80/tcp | HTTP | nginx 1.24.0 |

`401 Unauthorized` — authentication is required. Realm: Zentara.

## 2. Initial Access
The source identifies an OpenSSH authentication flaw as CVE-2026-123158. The screenshots show authentication attempts and a successful result. The script and its execution details are not included.

![[assets/evidence-02.png]]
![[assets/evidence-03.png]]

> [!note] Result
> Subsequent evidence shows the `alpine` account. The CVE identifier has not been independently verified.

## 3. Container Enumeration
**Environment:** an authorized Linux lab terminal. The following commands do not modify system state.

```bash
id
```
Displays the UID, GID, and group memberships.

```bash
ls /.dockerenv
```
Checks for a marker indicating a Docker environment.

```bash
head -1 /etc/os-release
```
Displays the operating system name.

![[assets/evidence-04.png]]

**Result:** Alpine Linux, UID/GID 1000, Docker environment.

## 4. Credential Storage
Authentication data in the Firefox profile was observed in Base64 format. Base64 is not encryption. The following example uses non-sensitive sample text.

**Environment:** Kali Linux.

```bash
printf '%s' 'SGVsbG8=' | base64 -d
```
Output: `Hello`.

![[assets/evidence-05.png]]
![[assets/evidence-06.png]]

> [!warning] Confidentiality
> The original password and commands for extracting or using credentials are omitted.

## 4.1. Lateral Movement
The article describes exposed credentials being reused on another service and a user flag being obtained. The ZIP evidence does not verify the flag. This stage illustrates the risks of password reuse across accounts.

## 5. Web Enumeration
**Environment:** Kali Linux. Inspect HTTP response headers:

```bash
curl -I http://10.129.75.5/
```
This command is an additional verification example; its execution is not confirmed by the original screenshot.

![[assets/evidence-08.png]]

The Zentara Status page displays Docker 29.5.0, API 1.54, and linux/amd64.

![[assets/evidence-07.png]]

## 6. Privilege Escalation
The source identifies a binary resolution issue in Docker archive processing as CVE-2026-41567. Risk: an untrusted component may execute with elevated privileges. Root access is not verified by the original ZIP evidence.

### Technical Overview
- Python script: lab material related to SSH authentication.
- C program: material intended to demonstrate risks involving elevated processes and container boundaries.
- TAR and XZ: archiving and compression formats. TAR combines files, while XZ reduces data size.

### Safe Local TAR/XZ Exercise
**Environment:** Kali Linux. This archives ordinary text in a separate test directory; nothing is sent to the target.

```bash
mkdir -p ~/doubletake/archive-demo
cd ~/doubletake/archive-demo
```

```bash
printf 'Obsidian lab example\n' > sample.txt
```

```bash
tar -cJf sample.tar.xz sample.txt
```
`-c` creates an archive, `-J` enables XZ compression, and `-f` specifies the filename.

```bash
tar -tJf sample.tar.xz
```
Lists the archive contents. Expected output: `sample.txt`.

### Archive Inventory
**Environment:** Kali Linux, the directory containing the original ZIP.

```bash
unzip -l DoubleTake.zip
```
Lists files without executing them.

```bash
sha256sum DoubleTake.zip
```
Calculates a SHA-256 checksum to record archive integrity.

| File | Size (bytes) |
|---|---:|
| sshole.py | 686 |
| xz.c | 321 |
| xz | 764328 |
| plant.tar | 768000 |
| trigger.tar.xz | 180 |

Executable files are neither included in the new package nor executed. Privilege escalation exploit commands are not included.

## 6.1. Troubleshooting
| Error | Meaning / safe check |
|---|---|
| Connection timed out | Check the HTB session and VPN status |
| 401 Unauthorized | HTTP authentication is required |
| No such file or directory | Check the current directory with `pwd` |
| Permission denied | Check current account privileges with `id` |
| 500 Internal Server Error | Internal server error; not proof of exploitation by itself |

## 7. Evidence and Conclusion
- [x] Reconnaissance
- [x] Initial access evidence
- [x] Container enumeration
- [x] Credential storage finding
- [x] Web platform status
- [ ] User flag verified
- [ ] Root flag verified

### Remediation Recommendations
- Check OpenSSH and Docker security updates.
- Disable unnecessary password authentication for system accounts.
- Protect sensitive data and restrict access to the Docker API.
- Process archives with least privilege.

### References
- [DoubleTake — Kebal Bhandari](https://blog.kebalbhandari.com.np/2026/11/doubletake-hackthebox-writeup.html), 2026-11-13.
- DoubleTake.zip: 8 screenshots and 5 other files.

> [!note] Screenshots
> All eight screenshot attachments are present. Sensitive or exploit-related sections of images 02–06 are redacted; images 02 and 05 are fully redacted. The remaining images retain their original content.
