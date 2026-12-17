THM - Advent of Cyber 2026 Day 14: The Pickpocket
Category: Malware Awareness / Credential Security
Difficulty: Easy

Tools Used

* Isolated lab VM
* peek-passwords.sh (safe stand-in for an info stealer)

Steps

1. Read the room's explanation of the malware: an info stealer is a covert form of spyware that collects credentials rather than disrupting systems, and typically arrives disguised as legitimate software — a Trojan.
2. Ran the provided stand-in against a simulated browser profile.
3. It printed every saved login in plain text within seconds — no cracking, no guessing.
4. Ran the same tool against the password manager vault: it found the vault file but reported it locked, because the master password was not stored on the machine.
5. Noted that one of the exposed entries carried the room's flag in place of a password.

What I Learned

* Browser-saved passwords are only as strong as the local protections around them; a program running as the user can request the key the browser uses and decrypt the store.
* A dedicated password manager changes the shape of the problem: the vault file can be copied, but without the master password it remains a locked box.
* The lab's caveat is fair — malware running as you can also keylog the master password as it is typed, which is why the defence is layered.
* MFA adds a second layer: a stolen password alone no longer grants access.
