THM - Advent of Cyber 2026 Day 12: Last Cookie Standing
Category: Web Application Security / Concurrency
Difficulty: Easy

Tools Used

* Browser
* Python (concurrent.futures, requests)

Steps

1. Opened the Wareville Incident Review Portal and reviewed a suspicious report: high risk, with an advisory recommendation to issue an investigation token.
2. Clicked "Issue Investigation Token" once. The report flipped from "Token issued: No" to "Yes" and a token was generated.
3. Clicked again. The backend rejected the request — "token already issued" — confirming the rule held for sequential requests.
4. Reset the report to a clean state.
5. Ran a Python script that sent ten POST requests to /api/reports/12/issue-token concurrently via a thread pool.
6. All ten responses returned success with distinct tokens, and the report's token count rose far above one.
7. Reloaded the portal, which showed duplicate tokens detected and revealed the flag.

What I Learned

* A race condition arises when concurrent requests reach the same resource before the backend updates its state.
* The one-token rule was enforced in three separate steps — check for an existing token, generate one, mark the report processed — with no atomicity between them.
* Ten requests could all pass the "does a token already exist?" check before any of them wrote the result back. Each then generated a token.
* This is the classic TOCTOU (time-of-check to time-of-use) pattern: the resource changes between the check and the use, and the check's conclusion goes stale.
* Sequential testing can't find it — the app behaves correctly one request at a time; the flaw appears only under concurrency.
* Remedies centre on making the operation indivisible: transactions, locking, uniqueness constraints, or idempotency controls.
