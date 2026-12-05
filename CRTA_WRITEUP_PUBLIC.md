# CRTA EXAM — Writeup (Public Version)

> **Note** : This is a public writeup. IPs, credentials, hashes, and flags have been redacted to respect CyberWarFare Labs confidentiality policy. The goal is to share the methodology and attack chain, not the answers.

---

## General Info

- **My IP** : `<attacker-ip>`
- **Scope** : `<exam-network>/24`

---

## Phase 1 — Reconnaissance

### Initial Scan

```shell
nmap -sV -p- <scope> --exclude <out-of-scope> --min-rate 3000
```

**Result** : One active host discovered on the network.

| Port | Service |
|------|---------|
| 22 | SSH |
| XXXX | HTTP — Node.js application |
| XXXX | HTTP — Python/Flask application |

---

## Phase 2 — SSRF Exploitation

### Detection

One of the web applications exposed a route that directly hinted at its own functionality — no fuzzing needed. The error message itself revealed the SSRF endpoint and expected parameter format.

> Lesson : Always read error messages carefully — applications sometimes disclose more than intended.

### Exploitation

The SSRF vulnerability allowed reading internal files via the `file://` protocol, including sensitive system files on the host.

A plaintext credential was discovered inside a system file that is not normally expected to store passwords.

---

## Phase 3 — Initial Access via SSH

Using the credentials found via SSRF, SSH access was obtained on the target machine.

---

## Phase 4 — Privilege Escalation

### Enumeration

```shell
sudo -l
```

A sudo misconfiguration was found — a standard Linux binary was allowed to run as root.

### Exploitation — GTFOBins

The binary was leveraged using a known GTFOBins technique to spawn a root shell.

> Reference : [gtfobins.github.io](https://gtfobins.github.io)

---

## Phase 5 — Docker Containers Enumeration

After gaining root, two Docker containers were discovered running on the host.

```shell
docker ps
```

- Container 1 → Python/Flask SSRF application
- Container 2 → Internal monitoring application

---

## Phase 6 — Internal Application Enumeration

### Accessing the container

```shell
docker exec -it <container> /bin/sh
```

### Findings inside the container

- Environment variables revealed admin credentials for the internal application
- A JSON config file contained a password stored as an MD5 hash
- A hidden route in the application exposed a secret token

> Lesson : Environment variables and config files inside containers are often overlooked but contain critical information.

---

## Phase 7 — Internal Network Discovery

```shell
cat /var/log/auth.log | grep "Accepted"
```

Repeated automated SSH connections were observed in the auth logs, revealing an internal host IP that was not visible from the initial scan.

---

## Phase 8 — Enumeration of Internal Host

### Nmap scan

```shell
nmap -sC -sV -p- <internal-host> --min-rate 1000
```

An Apache web server was discovered on the internal host.

### Directory Brute Force

```shell
gobuster dir -u http://<internal-host> -w /usr/share/wordlists/dirb/common.txt
```

A file manager directory was discovered, exposing a sensitive text file containing Active Directory service account credentials.

---

## Phase 9 — Domain Controller Discovery

```shell
nmap -sV <internal-subnet> --min-rate 3000
```

A Domain Controller was identified by its open ports (53, 88, 389, 445) and LDAP banner.

---

## Phase 10 — DCSync Attack

The service account found in Phase 8 turned out to be an AD sync account with **DS-Replication** privileges — the kind used by Azure AD Connect.

This allowed performing a **DCSync attack** using Impacket to dump all domain hashes, including `krbtgt` and `Administrator`.

```shell
impacket-secretsdump <domain>/<sync_user>:'<password>'@<DC-IP>
```

> Lesson : AD sync accounts are high-value targets. Always check replication privileges during AD enumeration.

---

## Phase 11 — Pass-the-Hash → DC Access

Using the Administrator NT hash obtained via DCSync, SMB access was gained on the Domain Controller without needing the plaintext password.

```shell
smbclient //<DC-IP>/C$ -U 'Administrator' --pw-nt-hash <NT-hash>
```

The final flag was retrieved from the Administrator's Desktop.

---

## Attack Chain Summary

```
[VPN] → Nmap → Target host discovered
↓
[Web App] Flask SSRF → file:// read → Credentials in system file
↓
[SSH] Initial access as low-privilege user
↓
[sudo -l] GTFOBins → ROOT
↓
[Docker] Container enumeration → env vars + JSON config → credentials + token
↓
[auth.log] → Internal host discovered
↓
[Internal host] gobuster → file manager → AD service account credentials
↓
[DCSync] impacket-secretsdump → krbtgt + Administrator NT hashes
↓
[Pass-the-Hash] smbclient → Domain Controller → Final flag ✅
```

---

## Key Takeaways

- **SSRF** can go far beyond reading web content — file:// reads on the host filesystem can expose credentials stored in unexpected places
- **Docker containers** are often treated as isolated but share the host's filesystem and expose environment variables
- **Auth logs** are a goldmine for internal network discovery during post-exploitation
- **AD sync accounts** (Azure AD Connect) carry replication privileges that make DCSync trivial
- **Pass-the-Hash** removes the need to crack passwords — NT hashes are enough for SMB authentication
- The entire chain from web to Domain Controller is possible through small, chained misconfigurations — nothing exotic was needed

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Nmap | Network & port scanning |
| curl | Web application testing |
| SSH | Remote access |
| GTFOBins | Privilege escalation reference |
| Docker | Container enumeration |
| Gobuster | Directory brute force |
| Impacket (secretsdump) | DCSync / hash dumping |
| smbclient | SMB access via Pass-the-Hash |

---

*Certified Red Team Analyst (CRTA) — CyberWarFare Labs*  
*Passed : December 2026*  
*Credential : [https://labs.cyberwarfare.live/credential/achievement/6b14521bc931387107c4198a](https://labs.cyberwarfare.live/credential/achievement/6b14521bc931387107c4198a)*
