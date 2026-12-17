THM - Advent of Cyber 2026 Day 13: Neighbourhood Watch
Category: SOC Operations / SIEM Triage
Difficulty: Easy

Tools Used

* Wareville Watch (in-room SIEM console)

Steps

1. Read the first record — a laptop connecting to the school domain — and identified its source and destination fields.
2. Reviewed the console's vocabulary: a SIEM collects logs from many devices, applies detection rules, and raises anomalies as alerts.
3. Triaged the 08:05 generator alert. The raw access was an event; a rule had promoted it to an alert. The maintenance schedule listed a daily generator status check at exactly 08:05, so it was expected activity — closed with that evidence.
4. Investigated the blackout alert. The timeline showed GRID-TRAIN-01 connecting to 10.10.24.19 three times at 08:13 — a destination absent from its approved list — followed at 08:14 by the heartbeat to soc.wareville.local stopping.
5. Pinned those two events as the explanation and escalated the alert for investigation.
6. Built the hand-off note from the affected asset, the observed behaviour, and the next action.

What I Learned

* An alert is a question, not a verdict. The same record can be benign or serious; context decides.
* Closing an alert with a documented reason is a legitimate outcome — not a failure to find something.
* Not every suspicious-looking event is evidence. The test-account sign-in was plausible context, but proved neither unauthorised access nor who was responsible; the unapproved destination plus the heartbeat loss was the load-bearing evidence.
* Escalation is not confirmation. The grid activity was a lead to investigate, not a proven incident.
* Attribution discipline matters: naming a culprit the evidence can't identify would misdirect the investigation.
