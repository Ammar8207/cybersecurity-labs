THM - Advent of Cyber 2026 Day 9: Next Door Neighbour
Category: Web Application Security / Access Control
Difficulty: Easy

Tools Used

* Web browser (URL parameter manipulation)

Steps

1. Signed in to the Gazette subscriber portal with the provided credentials and landed on McSkidy's own account page.
2. Read the address bar: /account.php?user_id=54. The parameter, not the session, decided which account was rendered.
3. Changed the value to 53 and pressed Enter. Another subscriber's page loaded — name, email, address, and private notes — with no error or warning.
4. Continued down to user_id=1, the oldest account: the Gazette's Head of Security. His private notes contained the room's flag.

What I Learned

* An IDOR (insecure direct object reference) is an authorization failure, not an authentication one. The login worked perfectly; the server never checked that the requested account belonged to the logged-in user.
* The flaw was present in the first request too — asking for account 54 was equally unprotected; it only looked safe because 54 happened to be McSkidy's own.
* Authentication answers "who are you?"; authorization answers "are you allowed this specific record?" The portal implemented only the first.
* Disguising the identifier doesn't fix it: Base64 of 54 (NTQ=) is trivially reversible, and long random UUIDs only make guessing harder. The check has to happen server-side on every request.
