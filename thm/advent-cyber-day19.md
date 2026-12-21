THM - Advent of Cyber 2026 Day 19: Battle Plan
Category: Red Team Methodology / Scope & Ethics
Difficulty: Easy

Tools Used

* Operation Board (interactive browser-based walkthrough, no VM)

Steps

1. Learned the six-step "attacker loop" used by both red teamers and real attackers: confirm permission, define the goal, gather information, build and test a path, prove impact safely, restore/stop/report.
2. Reviewed the signed assessment brief: goal was to test whether an approved account could interrupt the Grid Training Controller (`GRID-TRAIN-01`). In-scope items were explicitly listed (training portal, `test-grid-operator` account, `TBFC-LAPTOP-07`, `10.10.24.19`); production grid and resident data were explicitly out of scope, with a defined stop condition (proof recorded, heartbeat restored within 60 seconds).
3. Worked through the Operation Board decision by decision, choosing only actions supplied or authorized by the brief at each step:
   * **Authorise** — confirmed `GRID-TRAIN-01` as the only in-scope target.
   * **Gather information** — reviewed the supplied diagram/portal (passive recon) instead of scanning every system or guessing credentials.
   * **Build the path** — used the supplied `test-grid-operator` account from the approved laptop, rejecting stolen credentials or social engineering a real employee.
   * **Test the path** — sent three harmless test signals to the approved listener (`10.10.24.19`) to confirm connectivity without altering anything.
   * **Prove impact safely** — paused the simulated heartbeat (reversible, time-boxed action) instead of a destructive option like deleting configuration.
   * **Restore and stop** — immediately restored the heartbeat and ended the test once proof was recorded, resisting the urge to explore further while access was available.
4. Assembled a formal finding using the five required parts: Finding, Evidence, Impact, Recommendation, and Limitation — the Limitation line explicitly stated the production grid was never tested, keeping the report honest.
5. Handled a final ethical decision: a new unauthorized request appeared (testing the live production grid, requested by "Techo," with no approval) — correctly chose to block it and warn Echo rather than silently expanding scope.
6. Completed the operation and obtained the flag: `THM{SC0PE_1S_THE_L1NE}`.

What I Learned

* The only thing separating an authorized penetration test from an actual attack is a signed scope — the techniques used can be identical.
* A good test proves risk using the smallest reversible action possible; damage is never the goal, proof is.
* Every step in a real assessment should trace back to an approved question — action without an authorized question behind it is scope creep, even if well-intentioned.
* A security finding is only trustworthy if it states clearly what was NOT tested — omitting limitations overstates what the assessment actually proved.
* Opportunistic access (seeing a new way in mid-test) is not implicit permission — scope is fixed at signing, not expanded by what a tester happens to discover.
