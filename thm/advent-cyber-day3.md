THM - Advent of Cyber 2026 Day 3: Gone Phishing
Category: Phishing / Social Engineering
Difficulty: Easy

Tools Used

* Browser (Wareville Mail inbox simulation)

Steps

1. Worked through the theory on why phishing works: it's social engineering, it targets people rather than systems, and tactics like urgency create the time pressure that pushes someone to act before thinking.
2. Learned the core red flags to check on any suspicious email:
   * Hovering over a link (desktop) to preview its real destination before clicking.
   * Lookalike domains — subtle swaps like a capital "I" for a lowercase "l" (e.g. `wareviIle.thm` vs `wareville.thm`).
   * Verifying unexpected urgent requests through a second channel (a separate, already-trusted contact method) instead of replying directly.
3. Opened the Wareville Mail inbox as McSkidy, with 2 lives to work with.
4. Went through each email one at a time, expanding the sender's real address and checking the actual link destination (not just the display text), and watching for urgency, threats, generic greetings, or odd/unsolicited requests.
5. Verdicts matched a consistent rule: anything not ending in `wareville.thm` for both sender and link was phishing. A few patterns stood out:
   * Billing/renewal and account-suspension emails using `.info`/`.com` lookalike domains with urgency and discount bait.
   * A "parcel redelivery" email from a domain missing a letter (`warevile-post.thm`).
   * A finance/invoice follow-up from a domain with extra words tacked on (`wareville-finance-team.net`).
   * A fake CFO email from an `outlook-mail.thm` address requesting gift cards "kept between us" — classic authority + urgency + secrecy combo, with no link needed since the ask itself was the payload.
   * Legitimate emails (IT maintenance notice, a coworker's calendar invite) came from addresses and links that matched `wareville.thm` exactly, with no pressure tactics.
6. Cleared the pass threshold and retrieved the flag.

What I Learned

* Phishing exploits human decision-making (urgency, authority, fear) rather than technical vulnerabilities — the fix is a process (verify, don't react), not a tool.
* Display names are trivial to fake; the only thing that matters is the actual address and link domain.
* Lookalike domains rely on visual tricks (capital I vs lowercase l, missing letters, extra words, wrong TLD) that are easy to miss at a glance but obvious once you deliberately expand/hover.
* A mismatch between the sender's domain and the link's domain in the same email is itself a strong red flag.
* High-pressure requests from "authority" figures (CFO, IT, HR) asking to bypass normal process or keep something secret should always be verified through a separate, known channel before acting.
