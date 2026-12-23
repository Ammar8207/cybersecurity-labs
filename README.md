# Cybersecurity Labs & Writeups
Started from zero. Documenting everything as I go.

## Hack The Box

### Tier 0
- [Meow](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/meow.md) - Telnet, default credentials
- [Fawn](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/fawn.md) - FTP, anonymous login
- [Dancing](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/dancing.md) - SMB, unauthenticated access
- [Redeemer](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/redeemer.md) - Redis, no authentication

### Tier 1
- [Appointment](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/appointment.md) - SQL injection, auth bypass
- [Sequel](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/sequel.md) - MySQL, no root password
- [Crocodile](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/crocodile.md) - FTP + HTTP, credential harvesting
- [Responder](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/responder.md) - RFI, NTLM hash capture, password cracking
- [Three](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/three.md) - S3 bucket misconfiguration, RCE via file upload

### Tier 2
- [Archetype](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/archetype.md) - SMB, MSSQL, privilege escalation
- [Oopsie](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/oopsie.md) - IDOR, cookie manipulation, file upload
- [Vaccine](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/vaccine.md) - FTP, zip cracking, SQL injection, sudo vi privesc
- [Unified](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/unified.md) - Log4Shell, MongoDB, privilege escalation

### Easy
- [Cap](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/cap.md) - IDOR, PCAP analysis, FTP credentials, cap_setuid privesc
- [Reactor](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/reactor.md) - CVE-2025-55182 Next.js RCE, Node.js inspector privesc
- [Nexus](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/nexus.md) - Gitea exposed credentials in commit history, Krayin CRM file upload RCE, credential reuse, git tree path traversal privesc via template sync
- [Orion](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/orion.md) - CSRF validation bypass, CraftCMS RCE (CVE-2025-32432), exposed env file credential leak, telnetd auth bypass (CVE-2026-24061)
- [Paperwork](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/paperwork.md) - LPD command injection, Jetdirect path traversal, Unix socket FD passing
- [Enigma](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/enigma.md) - NFS, virtual host enumeration, CVE-2026-38751, OliveTin command injection

### Medium
- [Abducted](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/abducted.md) - Samba print-spooler RCE (CVE-2026-4480), rclone credential decoding, SMB force user/wide links symlink abuse, systemd drop-in privesc
- [Fireflow](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/fireflow.md) - Langflow unauthenticated RCE (CVE-2026-33017), JWT alg:none forgery, Kubernetes kubelet WebSocket exec privesc

## HTB Challenges

### Reversing
- [SpookyPass](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/spookypass.md) - Static binary analysis, hardcoded password extraction

### Web
- [FlagCommand](https://github.com/Ammar8207/cybersecurity-labs/blob/main/htb/flagcommand.md) - Client-side JS enumeration, hidden secret command disclosure


  
## TryHackMe

### SOC & Defensive
- [Defensive Security Intro](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/defensive-security-intro.md)
- [Junior Security Analyst Intro](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/junior-security-analyst-intro.md)
- [SOC L1 Alert Triage](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/soc-l1-alert-triage.md)
- [SOC L1 Alert Reporting](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/soc-l1-alert-reporting.md)
- [SOC Role in Blue Team](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/soc-role-in-blue-team.md)

### Networking & Fundamentals
- [What is Networking](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/what-is-networking.md)
- [Linux Fundamentals Pt 1](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/linux-fundamentals-pt1.md)
- [Active Directory Basics](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/active-directory-basics.md)

### Offensive Security
- [Offensive Security Intro](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/offensive-security-intro.md)

### Web & Cloud Security
- [Hacker Holidays Day 1](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day1.md) - AI prompt injection, information disclosure
- [Hacker Holidays Day 2](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day2.md) - Exposed Git repository, source code disclosure
- [Hacker Holidays Day 3](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day3.md) - AWS Cognito misconfiguration, DynamoDB data exposure
- [Hacker Holidays Day 4](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day4.md) - PCAP analysis, covert data exfiltration via HTTP cookies
- [Hacker Holidays Day 5](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day5.md) - YAML injection, RCE, credential reuse, OliveTin privesc
- [Hacker Holidays Day 6](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day6.md) - OSINT, Gravatar email hash, Base64 decoding
- [Hacker Holidays Day 7](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day7.md) - NoSQL injection, EJS SSTI, Node.js inspector privesc, disk group exploitation
- [Hacker Holidays Day 8](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day8.md) - Race condition, business logic flaw, Burp parallel requests
- [Hacker Holidays Day 9](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day9.md) - Azure SAS token exposure, blob storage enumeration, service principal credential leak, Key Vault secret versioning
- [Hacker Holidays Day 10](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day10.md) - Exposed credentials in HTML source, Zip Slip, Python reverse shell, hook worker RCE
- [Hacker Holidays Day 11](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day11.md) - Command injection, internal service enumeration, DPAPI-style credential chain, SSH tunneling, root via automation API
- [Hacker Holidays Day 12](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day12.md) - WMI persistence forensics, base64 + DEFLATE payload extraction, .NET binary decompilation
- [Hacker Holidays Day 13](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day13.md) - Indirect prompt injection, AI agent tool abuse, override exploitation, double base64 decoding
- [Hacker Holidays Day 14](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/hacker-holidays-day14.md) - KAPE triage, NT hash cracking, DPAPI decryption, Chrome saved password extraction, VeraCrypt container, PDF OCR

### Advent of Cyber 2026
- [Day 1: Who's Home?](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day1.md) - Local Users and Groups, Event Viewer, Event ID 4720/4624, account auditing
- [Day 2: Key Under the Mat](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day2.md) - Password cracking patterns, credential stuffing, OSINT password guessing, MFA
- [Day 3: Gone Phishing](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day3.md) - Phishing red flags, lookalike domains, link/sender verification, social engineering
- [Day 4: /home Alone](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day4.md) - CGI script analysis, stdin keyword filtering, source code review
- [Day 5: Open House](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day5.md) - robots.txt enumeration, PDF metadata extraction, exiftool
- [Day 6: hLLM Alone](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day6.md) - LLM token prediction, typosquatting, phishing verification
- [Day 7: Home (Page) Alone](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day7.md) - HTML inspection, CSS fundamentals, user-agent strings
- [Day 8: Behind Every Door](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day8.md) - gobuster directory brute force, .env file leak, CMS credentials
- [Day 9: Next Door Neighbour](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day9.md) - IDOR, user ID enumeration, broken access control
- [Day 10: Let Myself In](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day10.md) - SQL injection, authentication bypass, MySQL comment tricks
- [Day 11: Say the Magic Words](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day11.md) - Prompt injection, LLM jailbreak, secret extraction
- [Day 12: Last Cookie Standing](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day12.md) - Race condition, concurrent requests, duplicate token issuance
- [Day 13: Neighbourhood Watch](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day13.md) - SIEM log analysis, detection rules, incident triage
- [Day 14: The Pickpocket](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day14.md) - Credential exposure, browser saved passwords, vault lock check
- [Day 15: Who Turned Out the Lights?](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day15.md) - Packet capture analysis, HTTP basic auth, admin endpoint abuse
- [Day 16: Footprints in the Snow](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day16.md) - SSH authentication, Hydra brute-force concepts, auth.log forensic analysis
- [Day 17: Unwrap the Evidence](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day17.md) - File signature repair, EXIF/GPS metadata, strings/binwalk, hidden zip extraction
- [Day 18: Homemade](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day18.md) - ClickFix phishing, LOLBins (certutil, schtasks), fileless PowerShell execution, Sysmon analysis
- [Day 19: Battle Plan](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day19.md) - Red team scope and authorisation, attacker loop methodology, reversible proof of impact, security finding reporting
- [Day 20: Casing the Joint](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day20.md) - nmap port scanning, banner grabbing, UDP beacon, port knocking
- [Day 21: Top of the Stairs](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day21.md) - sudo CVE-2025-32463, chroot exploit, privilege escalation
- [Day 22: Booby-Trapped Invite](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/advent-cyber-day22.md) - Indirect prompt injection, LLM agent exploitation, calendar/email poisoning
  
### OWASP
- [OWASP Top 10 2025: IAAA Failures](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/owasp-iaaa-failures.md) - Broken access control, authentication failures, logging failures
- [OWASP Top 10 2025: Application Design Flaws](https://github.com/Ammar8207/cybersecurity-labs/blob/main/thm/owasp-appflaws.md) - Unauthenticated API access, mobile app backend exposure
