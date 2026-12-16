THM - Advent of Cyber 2026 Day 4: /home Alone
Category: Linux Fundamentals / Command Line
Difficulty: Easy

Tools Used

* Linux shell (pwd, ls, cat, systemctl, df)

Steps

1. Got my bearings on the unfamiliar machine: pwd, ls, whoami, hostname, uptime.
2. The hostname was ECTO1-WEB, and it had been running for about 397 days — over a year without anyone touching it.
3. Read notes.txt, a developer's log showing this was McSkidy's own chatbot project, left running before the holidays.
4. Checked the basics: lsb_release -a showed Ubuntu 24.04, and df -h showed the root disk 88% full.
5. Checked services: systemctl status reported one failed unit, and systemctl status apache2 showed Apache active since the same boot date as the project's first commit.
6. Followed the running web server to its files: cd /var/www/ecto1 showed call-ecto1.sh, index.html, and quotes.txt.
7. Opened the script with cat call-ecto1.sh | less and found the "Prio 1. Flag trigger" section: it watched for a few keywords and, when one appeared, printed a secret written directly into the code.

What I Learned

* A script in a web folder is part of the website, not just code sitting on disk.
* A secret written straight into a script is only as safe as the file's permissions.
* A service nobody has touched in over a year is itself a problem: no updates, no monitoring, no owner.
* Reading a file in pages (less) keeps a long script manageable without dumping it all at once.
