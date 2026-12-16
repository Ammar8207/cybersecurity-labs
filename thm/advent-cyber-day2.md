THM - Advent of Cyber 2026 Day 2: Key Under the Mat
Category: Password Security
Difficulty: Easy

Tools Used

* Browser (PassSec interactive game)

Steps

1. Worked through the room content on why passwords get cracked — dictionary attacks, keyboard-walk patterns, credential stuffing, and the word+year habit (e.g. "Sunset2019" survives a famous-password list but gets caught by rules that append years to dictionary words).
2. Confirmed that simple character substitution (leetspeak: a→@, o→0, e→3) doesn't meaningfully strengthen a password, since cracking tools already include those substitutions as standard rules.
3. Reviewed the core defense: length and true randomness beat "complexity" rules. Short passwords with symbols still fail fast; long random strings or multi-word passphrases survive regardless of character variety.
4. Learned the one rule for password managers — you only need to remember the master password, everything else is generated and stored.
5. Opened PassSec and played through three mini-scenarios:
   * The Break-In — demonstrated how weak/reused passwords get brute-forced.
   * The Stalker's Notebook — mined a public social media profile (pet names, ages, locations, teams) to see how attackers build a personalized guess list from innocent posts, then used the same logic to guess passwords for three more profiles from scratch.
   * The Spare Key — ran a credential-stuffing simulation using one stolen email/password pair across four sites (MailBox, NorthBank, ShopMart, Snapgram). The password worked on sites where it had been reused and failed where a different password was used, showing how a single leak compromises every account sharing that password.
6. Collected the flag from each PassSec scenario and the final room flag after the pass threshold.

What I Learned

* Attackers don't need to guess randomly — predictable patterns (word+year, leetspeak, keyboard walks) are built into cracking tools as rules, not edge cases.
* Length and randomness are the strongest defense; complexity requirements alone give a false sense of security.
* Public social media posts are a free OSINT source for attackers building targeted password guesses (pets, birthdays, teams, locations, meaningful years).
* Password reuse turns one breach into many — credential stuffing only works because people reuse the same password across unrelated sites.
* A password manager removes the need to balance memorability against strength for every account.
