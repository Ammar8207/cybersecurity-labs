THM - Advent of Cyber 2026 Day 7: Home (Page) Alone
Category: Web Fundamentals / HTTP
Difficulty: Easy

Tools Used

* Browser page source and developer tools

Steps

1. Opened the saved copy of the phishing page and read the form: full name, department, systems used, security tools, and an "account verification" field asking for the current system password.
2. Switched to the page source and identified the three web technologies at work: HTML for structure and content, CSS for presentation, JavaScript for behaviour.
3. Noted that the page used no JavaScript at all — a static form was sufficient for credential harvesting.
4. Found the form's method="POST" and action="/submit": every field, including the password, would be sent to the attacker's server on submission.
5. Opened the request view and read the first exchange: the browser resolved the domain to an IP address, sent a GET request, and received HTTP 200 OK with an HTML body.
6. Noted the User-Agent header, which identifies the client software sending the request.

What I Learned

* A page asking for credentials is only as trustworthy as its domain — an HTTPS padlock proves the connection is encrypted, not that the destination is honest.
* HTML, CSS, and JavaScript are separable concerns; a malicious page needs none of them beyond a form.
* A 200 OK response means "the server answered," not "the site is safe."
* The form's action URL and method reveal where data goes before anything is submitted — viewing source is the fastest triage step on a suspicious page.
