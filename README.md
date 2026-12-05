# CRTA Exam Writeup — Certified Red Team Analyst

> **CyberWarFare Labs** | Passed : December 2026  
> Credential : [https://labs.cyberwarfare.live/credential/achievement/6b14521bc931387107c4198a](https://labs.cyberwarfare.live/credential/achievement/6b14521bc931387107c4198a)

---

## What is the CRTA ?

The **Certified Red Team Analyst (CRTA)** is a hands-on red team certification offered by [CyberWarFare Labs](https://cyberwarfare.live). It is designed for security professionals who want to understand real-world attack techniques against enterprise environments.

The certification validates the ability to perform a full red team engagement — from initial reconnaissance to full domain compromise — across a multi-network environment that simulates a real enterprise infrastructure.

### Exam Format

| Detail | Info |
|--------|------|
| Duration | 6 hours |
| Format | Fully practical, live environment |
| Questions | Flag-based (no multiple choice) |
| Environment | Multi-network, Linux + Windows AD |
| Passing | Submit flags proving each compromise step |

---

## Skills Covered

- Network reconnaissance and enumeration
- Web application exploitation (SSRF)
- Linux privilege escalation (GTFOBins, sudo misconfigurations)
- Docker container enumeration and exploitation
- Network pivoting across segmented environments
- Active Directory enumeration and attacks
- DCSync attack (DS-Replication privileges)
- Pass-the-Hash (PTH) with Impacket / smbclient
- MITRE ATT&CK Red Team TTPs

---

## Prerequisites

This certification is entry-to-intermediate level. Coming in with the following background will make a significant difference :

### Technical Knowledge
- Basic Linux command line (navigation, file system, permissions)
- Networking fundamentals (TCP/IP, subnets, ports, routing)
- Basic understanding of how Active Directory works
- Familiarity with web application concepts (HTTP, routes, parameters)

### Recommended Experience
- Some CTF or lab experience (Hack The Box, TryHackMe)
- Comfortable using tools like Nmap, curl, SSH
- Basic understanding of privilege escalation concepts

### Recommended TryHackMe Rooms (before the exam)

| Topic | Room |
|-------|------|
| Active Directory | Hacking Active Directory module (5 rooms) |
| SSRF | SSRF dedicated room |
| Linux PrivEsc | Linux PrivEsc |
| Windows PrivEsc | Windows PrivEsc |
| Pivoting | Wreath (best pre-exam lab) |
| Pass-the-Hash / Impacket | AttacktiveDirectory |
| Docker | Intro to Docker |
| BloodHound | BloodHound room |

> The **Wreath** room on TryHackMe is the closest simulation to the CRTA exam environment.

### Tools to Know
- `nmap` — network and port scanning
- `curl` — web application testing
- `gobuster` / `dirb` — directory brute force
- `impacket` suite — AD attacks (secretsdump, smbclient, psexec)
- `GTFOBins` — Linux privilege escalation reference
- Basic Docker commands
- SSH tunneling / proxychains for pivoting
- `ligolo-ng` — advanced network pivoting (highly recommended)

---

## About this Writeup

This is a **public version** of my exam writeup. All sensitive information has been redacted (IPs, credentials, hashes, flags) to respect CyberWarFare Labs confidentiality policy.

The goal is to share the **methodology and attack chain** — not the answers.

The full writeup covers :

1. Reconnaissance — network scanning and service discovery
2. SSRF exploitation — reading internal files via file:// protocol
3. Initial access — SSH using credentials found via SSRF
4. Privilege escalation — sudo misconfiguration + GTFOBins
5. Docker enumeration — extracting credentials from containers
6. Internal network discovery — pivoting via auth log analysis
7. Web server enumeration — directory brute force, sensitive file discovery
8. Domain Controller discovery — AD port fingerprinting
9. DCSync attack — dumping domain hashes via replication privileges
10. Pass-the-Hash — Domain Controller access via SMB

### Attack Chain (simplified)

```
Nmap → SSRF → Credentials → SSH → PrivEsc (root)
↓
Docker enumeration → Internal host discovery (auth.log)
↓
Gobuster → AD credentials → DCSync → Domain hashes
↓
Pass-the-Hash → Domain Controller → Final flag ✅
```

---

## Key Takeaways

- SSRF vulnerabilities can expose credentials far beyond web content — always test `file://` reads
- Docker containers often leak sensitive data through environment variables and config files
- Auth logs are valuable during post-exploitation for internal network discovery
- AD sync accounts carry replication rights that make DCSync straightforward
- Pass-the-Hash eliminates the need to crack passwords — NT hashes alone are enough for SMB
- Full domain compromise is achievable by chaining small misconfigurations — no exotic exploits needed

---

## Author

**Walid Regragui**  
[LinkedIn]([https://www.linkedin.com/in/walid-regragui](https://www.linkedin.com/in/walid-regragui-351890378/)) | [GitHub](https://github.com/walidreg05)

---

*This writeup is for educational purposes only. All techniques were performed in an authorized exam environment.*
