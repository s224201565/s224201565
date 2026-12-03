# Hi, I'm Singalakha Nguluzane 👋

**Network Engineer | Cybersecurity Postgraduate | Rugby Player**

I'm a network engineer based in Gqeberha, South Africa, with a Postgraduate Diploma in Cybersecurity at Nelson Mandela University. I build, secure, and automate networks — and I'm expanding into cloud engineering and DevOps.

## Education

- 🎓 **Postgraduate Diploma in Cybersecurity** — Nelson Mandela University *(2026 – present)*
- 🎓 **Advanced Diploma in Information Technology** — Nelson Mandela University *(2025)*
- 🎓 **Diploma in IT (Communication Networks)** — Nelson Mandela University *(2024)*

## Cisco Networking Academy courses

Completed as Nelson Mandela University modules.

- CyberOps Associate
- CCNA: Enterprise Networking, Security & Automation
- CCNAv7: Introduction to Networks
- Introduction to Cybersecurity

## Technical skills

| Area | Tools & Technologies |
|------|---------------------|
| **Networking** | Cisco IOS, VLANs, OSPF, HSRP, STP, EtherChannel, ACLs, NAT, VPNs, firewalls |
| **Cybersecurity** | Penetration testing, vulnerability assessment, exploitation & privilege escalation, OSINT, incident analysis, security frameworks & compliance, Kali Linux |
| **Automation** | Ansible, Python, C# |
| **Cloud & DevOps** | Docker, Terraform, AWS, CI/CD |
| **Tools** | Nmap, Metasploit, Burp Suite, Wireshark, Packet Tracer, GNS3, Git |

## Current research

🔐 **Securing Image Provenance Through Lightweight Cryptography and Hardware-Based Identity at the Image Sensor Level**

## Beyond the keyboard

🏉 Rugby player for **Madibaz** (Nelson Mandela University) and part-time high school rugby coach.

## Languages

English · isiXhosa · isiZulu

## Get in touch

- 📍 Gqeberha, South Africa
- 🎓 Nelson Mandela University

---

## Featured projects

> A read-only showcase of my work. Browse the folders below to view each project.

### 🖧 Germany Network — Enterprise campus network
🔗 **[View repository](https://github.com/s224201565/Germany-Network)**

A three-tier campus network (access, distribution, core) built in Cisco Packet Tracer with full
redundancy: VLANs and VTP, OSPF routing, HSRP first-hop redundancy, Rapid PVST+ spanning tree,
DHCP, NAT/PAT, ACLs, port security, SSH, and Cisco CME telephony. Includes the live Packet Tracer
project, all device configurations, an RFC design document, and an Ansible automation project.

### 🛡️ ITAI402/ICCT401 — Practical security coursework
🔒 *Full evidence (screenshots + walkthrough) available privately on request*

Hands-on offensive-security labs, performed only in controlled lab environments or against public,
authorised testing targets (e.g. `scanme.nmap.org`, `testphp.vulnweb.com`) — never against systems
I do not own or lack permission to test. The work spans the full methodology from reconnaissance to
reporting:

| Area | What I did | Tools |
|---|---|---|
| Reconnaissance & OSINT | Passive information gathering and automated OSINT footprinting | SpiderFoot, page source review, `robots.txt`, Wayback Machine, Google dorking |
| Network enumeration | Host discovery, full-port SYN stealth scanning, service/version detection | Nmap (`-sn`, `-sS`, `-sV`, `-p-`) |
| Vulnerability assessment | Web-app scanning (MD5 hash disclosure, CSRF, missing security headers — CWE) and service-layer CVE identification (vsftpd, Samba, distccd) | OWASP ZAP, Nmap NSE `vuln`, Greenbone/OpenVAS |
| Web application security | SQL injection, reflected XSS, CSRF with a crafted form | SQLMap, browser dev tools |
| Request interception & tampering | Proxying, intercept, Repeater, Base64 decoding, IDOR/auth testing | Burp Suite |
| Wireless security | WPA2 4-way handshake capture and offline dictionary cracking | Wireshark, Aircrack-ng |
| Exploitation | Gained a root session via two backdoors — vsftpd 2.3.4 bind shell (CVE-2011-2523) and Samba `usermap_script` (CVE-2007-2447) | Metasploit, Meterpreter |
| Privilege escalation | Escalated from an unprivileged SSH user (`uid=1000`) to root (`euid=0`) by abusing a misconfigured SUID binary (`nmap --interactive`) | SUID exploitation, Linux CLI |
| Credential access | Extracted `/etc/shadow` and `/etc/passwd` and cracked the weak MD5-crypt hashes offline | John the Ripper, Hashcat |
| Persistence | Created a hidden backdoor user with shell access to survive patching of the original vector | `useradd`, `openssl passwd` |
| Exfiltration & anti-forensics | Concealed data inside a JPEG (AES-128) to exfiltrate past traffic inspection | Steghide |
| Log analysis & forensics | `auth.log` review, Samba log correlation, Cyber Kill Chain mapping and attacker-artefact identification | Linux CLI (`grep`, `awk`) |

**Cyber Kill Chain mapping — Metasploitable 2 engagement:**

| # | Kill Chain stage | What I did | Tools |
|---|---|---|---|
| 1 | Reconnaissance | Host discovery, full-port SYN scan, service/version detection, and OSINT footprinting | Nmap, SpiderFoot, Google dorking |
| 2 | Weaponisation | Selected and configured matching exploit + payload modules (vsftpd backdoor; Samba `usermap_script` with a reverse shell) | Metasploit |
| 3 | Delivery | Delivered the exploit to the vulnerable service — malicious FTP username (`:)`) and crafted Samba username map | Metasploit |
| 4 | Exploitation | Triggered the backdoors for remote code execution (CVE-2011-2523, CVE-2007-2447) | Metasploit |
| 5 | Installation | Established a foothold, escalated to root via a SUID binary, and planted a backdoor user for persistence | Meterpreter, SUID (`nmap`), `useradd` |
| 6 | Command & Control | Operated the compromised host through an interactive root session (bind shell / reverse netcat) | Meterpreter, netcat |
| 7 | Actions on Objectives | Enumerated and exfiltrated sensitive data — `/etc/shadow`/`/etc/passwd`, offline hash cracking, steganographic exfiltration | John the Ripper, Hashcat, Steghide |

**Blue-team reflection:** traced the attacker's artefacts in `auth.log` and the Samba logs back to each Kill Chain stage, and proposed detection and prevention controls per stage.

Includes a step-by-step penetration test of an isolated Metasploitable 2 lab VM, a formally assessed
practical exam (Samba exploitation, Greenbone vulnerability scan, log analysis and Kill Chain
mapping), and a 48-page portfolio of evidence. The materials are kept in a private repository and
shared with reviewers on request.

### 🤖 ARTEX — AI-Driven Penetration Testing
🔗 **[View repository](https://github.com/s224201565/artex-pentest-portfolio)**

Deployed ARTEX, an autonomous AI-driven penetration testing framework, with a local LLM (Ollama
running `qwen3:1.7b`) in a resource-constrained VM lab. Set up Docker containers, configured the
LLM, and launched a live autonomous scan against Metasploitable 2 — the same target from the manual
assessments above. The scan connected, ran nmap reconnaissance, and started mapping the attack
surface autonomously, but couldn't complete a full cycle due to RAM constraints (~7.67 GB shared
across host + 2 VMs + Docker + LLM). The repo includes the full setup guide, troubleshooting
journal, and screenshots of the live scan.
