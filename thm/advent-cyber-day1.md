THM - Advent of Cyber 2026 Day 1: Who's Home?
Category: Windows Fundamentals / User Accounts
Difficulty: Easy

Tools Used

* Local Users and Groups (lusrmgr.msc)
* Event Viewer

Steps

1. Logged into the Wareville Workstation (ElfOS, built to mirror Windows) as McSkidy's admin account.
2. Opened Local Users and Groups to list every account on the machine under the Users folder.
3. Opened the Groups folder, then Administrators, to see which accounts actually held admin rights.
4. Opened Event Viewer, filtered the Security log on Event ID 4720 (account creation), and noted every account created along with its creation timestamp.
5. Re-filtered on Event ID 4624 (successful logon) and noted every login that fell inside the overnight window — 18:00 on 30 Nov to 08:00 on 1 Dec — including the logon type.
6. Found `betti_user`: created 29/11/2026 23:47:36, logged in 01/12/2026 03:12:47 with Logon Type 10 (RemoteInteractive), and sitting in the Administrators group.
7. Cross-checked every suspect account against the Notice Board and Mail on the desktop. The legitimate accounts each had a clear reason to exist (an employee logging in remotely over the holidays, a new intern's welcome note). `betti_user` had no explanation anywhere.
8. Went back into Local Users and Groups, opened `betti_user`'s Properties, ticked Account is disabled on the General tab, and applied the change.
9. Retrieved the flag.

What I Learned

* An OS tracks every account that's ever existed on it — accounts don't vanish just because the person using them is gone.
* Group membership (Users vs Administrators), not the account name, is what actually determines privilege.
* Event Viewer's 4720 and 4624 IDs are the fastest way to build a timeline of account creation and logon activity.
* Correlating technical logs (who logged in, when) against human sources (notice boards, mail) is what turns a list of suspects into a confirmed culprit.
* Disabling an account preserves it for investigation instead of destroying evidence, unlike deleting it outright.
