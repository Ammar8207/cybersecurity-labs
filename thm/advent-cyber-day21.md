THM - Advent of Cyber 2026 Day 21: Top of the Stairs
Category: Linux Privilege Escalation
Difficulty: Easy

Tools Used

* ssh (log in to the low-privilege account)
* id (see exactly which user and groups we are)
* sudo --version and sudo -l (check what sudo allows and which version is installed)
* exploit.sh (pre-staged by Echo — abuses CVE-2025-32463 in sudo)

Steps

1. SSH'd in as bandit-hunter (password CatchMeIfYouCan). Ran id: uid=1001, no extra groups, no sudo rights — a foothold, not ownership.
2. Ran sudo --version: 1.9.15p5, which sits inside the vulnerable range for CVE-2025-32463 (sudo 1.9.14 to 1.9.17). Ran sudo -l: "may not run sudo" — normally a dead end, but the bug is in sudo itself, not in the sudoers rules.
3. Found exploit.sh already in the home directory (Echo's pre-staged toolkit) and read it to see what it does.
4. Ran ./exploit.sh. It builds a fake chroot containing a malicious nsswitch.conf, then fires the trigger: sudo -R woot woot.
5. The prompt changed to root@techo-relay:/#. Verified with id: uid=0(root) — confirmed, not just a changed prompt.
6. Read /root/flag.txt: THM{Priv_escing_to_the_grid}.

What I Learned

* A foothold (working login as a normal user) and owning the machine are very different things — the first question after any break-in is "who am I right now?" (id).
* CVE-2025-32463 abuses sudo's --chroot (-R) option: vulnerable versions resolve paths inside a user-controlled fake root *before* checking the sudoers policy, so a planted nsswitch.conf makes sudo load an attacker's library as root.
* Even when sudo -l says you may run nothing, sudo is itself a SUID-root binary — a flaw in its own logic still hands out root.
* Never trust a changed prompt alone: the $ turning into # is a hint, id proving uid=0 is the evidence.
* The fix is a version number: 1.9.17p1 reverts the chroot logic and deprecates --chroot. Knowing your sudo version is knowing your exposure.
