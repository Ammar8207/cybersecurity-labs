THM - Advent of Cyber 2026 Day 10: Let Myself In
Category: Web Application Security / SQL Injection
Difficulty: Easy

Tools Used

* Browser (live query preview panel)

Steps

1. Opened the Bank of Wareville admin portal and read the login form alongside its query preview.
2. Typed ordinary values into both fields and read the preview: input was inserted directly into the SQL string inside single quotes, with no separation between data and query syntax.
3. Entered ' OR 1=1 --  in the username field and submitted the form.
4. Read the rewritten query: the leading quote closed the username literal, OR 1=1 made the condition always true, and the -- comment discarded the rest of the statement — including the password check.
5. The database returned a row, the application treated that as successful authentication, and the admin dashboard loaded.

What I Learned

* SQL injection happens when untrusted input is treated as part of a query rather than as data. The database cannot distinguish the two, so it executes whatever the input constructs.
* The three-part payload does one job each: break out of the string, make the condition trivially true, comment out the rest of the line.
* The trailing space after -- matters in MySQL — the comment marker needs whitespace to be recognised.
* Blocklisting quotes or "bad words" is a losing game. Parameterised queries (prepared statements) fix it properly: the query structure is compiled first and input is bound as literal values, so it can never be parsed as SQL.
