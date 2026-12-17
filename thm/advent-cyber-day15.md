THM - Advent of Cyber 2026 Day 15: Who Turned Out the Lights?
Category: Network Traffic Analysis / Wireshark
Difficulty: Easy

Tools Used

* Wireshark

Steps

1. Booted the lab desktop and opened training.pcapng from the artefacts folder.
2. Applied the http display filter to isolate web traffic from the full capture.
3. Used Follow → HTTP Stream on the first request; the page title contained the word "welcome."
4. Filtered on http.request.uri == "/login" and compared the two requests: the first was rejected, the second succeeded.
5. Expanded the Authorization header on the accepted request; Wireshark decoded the Basic-auth line as townhall:gingerbread.
6. Opened blackout.pcapng and applied the same http filter.
7. Read the request sequence: a GET /admin returning 401, followed by a POST /admin/blackout.
8. Noted the attacker's User-Agent header: GET-Bandits/1.0, repeated on every malicious request.
9. Decoded the Authorization header on the authenticated request: gridops:black0ut.
10. Followed the stream of a check-in request (GET /checkin?id=6) to the bandits' command host; the response contained the flag.

What I Learned

* A packet capture is the closest thing to CCTV for a network: every request, header, and response, in order. Filtering turns a wall of packets into a short, readable story.
* HTTP Basic authentication sends credentials as Base64 on every request. Base64 is encoding, not encryption — expanding the header in Wireshark or running one base64 -d recovers the password instantly.
* A distinctive User-Agent is a gift to an analyst. The attackers' tooling announced itself on every request, and that single repeated string was enough to separate their traffic from background noise.
* The capture shows the whole kill chain — failed authentication, the destructive POST, and the exfiltration check-in — without any special tooling beyond a filter and a right-click.
