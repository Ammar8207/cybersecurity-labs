THM - Advent of Cyber 2026 Day 5: Open House
Category: OSINT / Reconnaissance
Difficulty: Easy

Tools Used

* Web browser
* exiftool

Steps

1. Opened the Gazette's public site and visited the Our Team page, which listed staff names, roles, and email addresses in a consistent firstname.lastname@gazette.thm pattern.
2. Read robots.txt; it contained Disallow: /archive/.
3. Typed /archive/ onto the site's address bar. The page loaded — no login, no link required.
4. The Contributor Archive listed four byline handles with real names, short bios, and a "Filed documents" section holding an annual report PDF.
5. Downloaded the PDF and ran exiftool on it.
6. The Author field contained jfrostwood — a username, not a person's name.
7. Matched jfrostwood against the archive's contributor list: Jamie Frostwood, Features Editor. The Our Team page confirmed the role and email address.

What I Learned

* robots.txt is a request to crawlers, not an access control. A disallowed path is still reachable by anyone who types it.
* PDFs carry invisible metadata; an author field often holds the writer's account name.
* Usernames are reused across systems — one handle found in metadata can pivot to a full identity.
* Correlation beats inference: the report's subject pointed toward the business editor, but the metadata was authoritative.
* The compounding is the risk — a staff page, an unlinked archive, and one PDF together were enough to build a convincing spear-phishing email.
