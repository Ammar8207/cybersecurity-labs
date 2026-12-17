THM - Advent of Cyber 2026 Day 16: Footprints in the Snow
Category: Forensics / Log Analysis
Difficulty: Easy

Tools Used

* SSH
* grep, awk, sed
* /etc/passwd

Steps

1. Reviewed how SSH authentication works — username + password check, and how it differs from key-based login. Learned why weak passwords make SSH a common target.
2. Connected to the compromised host over SSH using provided credentials, then ran `id` to confirm access and check the logged-in user's UID and group memberships.
3. Reviewed how brute-force attacks work — repeated login attempts using a password list — and learned that Hydra is the standard tool attackers (and pentesters) use to automate this against SSH.
4. Investigated `/var/log/auth.log.1` to reconstruct the attack:
   * Counted failed login attempts with `grep "Failed password" | wc -l` — 1200 hits confirmed a brute-force attack, not normal login noise.
   * Extracted the source IP from the failed-attempt lines — all 1200 attempts came from a single IP: 192.168.130.54.
   * Pulled out every targeted username from the same log lines (handling both "invalid user X" and plain "X" phrasing) — three usernames were tried: it-admin, it-backup, it-support.
   * Cross-checked those usernames against `/etc/passwd` to find which account actually exists on the system — only it-support is real; the log's own "invalid user" tag on the other two already hinted at this before the cross-check confirmed it.
   * Searched for `"Accepted password"` entries to find the exact moment the attacker succeeded — first successful login was 2026-07-28 10:27:29.

What I Learned

* sshd tags failed attempts against nonexistent accounts with "invalid user" — this alone tells you which guessed usernames are real without needing to check /etc/passwd, though checking it gives hard confirmation.
* A brute-force attack is identifiable from volume and pattern: many failed attempts, same source IP, same or multiple usernames, followed by a successful login.
* grep/awk/sed on raw auth logs is enough to fully reconstruct an attack timeline — no special tooling needed for basic SSH log forensics.
* The question being asked tells you which log line and which field to extract — translating "what info is needed" into "what command extracts it" is the core skill, not memorizing commands.
* Password-based SSH logging is far more revealing to defenders than key-based auth, since every guess attempt is recorded.
