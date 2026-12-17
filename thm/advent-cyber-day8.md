THM - Advent of Cyber 2026 Day 8: Behind Every Door
Category: Web Enumeration / Information Disclosure
Difficulty: Easy

Tools Used

* Gobuster
* Web browser

Steps

1. Ran a directory brute-force against the Gazette site using the stock common.txt wordlist.
2. Parsed the output by status code: several Apache dotfiles returned 403 (present but locked), index.html returned 200 (the homepage), and /admin returned 301 with a redirect to /admin/.
3. Opened /admin/ and found a staff login page.
4. Re-ran Gobuster with the -x env flag, which appends .env to every wordlist entry.
5. A new result appeared: /config.env, returning 200 with a small file size.
6. Opened the raw file: it contained CMS_USERNAME=admin and CMS_PASSWORD=Gazette2026! in plain text.
7. Logged into the admin panel with those credentials.

What I Learned

* Unlinked is not unprotected. A page "hidden" only by obscurity falls to a stock wordlist in seconds; the real defence is authentication and authorization.
* Scanning for files, not just folders, finds the more damaging artefacts — configuration files left in the web root routinely contain credentials.
* A strong password is no defence against exposure: Gazette2026! was complex, and it was published to anyone with a browser.
* Status codes carry the signal — 200 for a live file, 301 for a redirect worth following, 403 for something that exists but is locked.
