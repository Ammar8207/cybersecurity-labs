# THM - Advent of Cyber 2026 Side Quest 3: Doctors Orders
Category: OSINT / Medical Device Exploitation (DICOM)
Difficulty: Medium

Tools Used

* nmap
* curl
* tesseract (OCR)
* dcmtk (echoscu)
* pynetdicom / pydicom

Steps

1. Scanned the target: SSH (22) and a Flask app on 8080 (an in-universe "cyberspace" portal with a retro forum, social network, etc.).
2. OSINT across the portal's forum found a user bragging about password reuse and mocking password managers; cross-referenced his other posts (a sentimental personal detail) to recover his credentials.
3. Logged into the portal's social network with the recovered credentials — found a private message thread confirming he was blackmailing the clinic's doctor over patient records, with a screenshot of the X-ray console's DICOM configuration attached.
4. OCR'd the screenshot (`tesseract`) to recover the leaked AE title and other DICOM configuration details.
5. Verified the association against the real target with `echoscu` (dcmtk) — confirmed valid AE title/credentials via a successful C-ECHO.
6. Identified the actual vulnerability: the PACS server's `InstitutionName` DICOM field gets passed unsanitized into a shell command on receipt (`storescp --exec-on-reception`).
7. Used `pynetdicom`/`pydicom` directly (since `storescu` sanitizes fields and would strip the payload) to craft a malicious DICOM object with a command-injection payload in `InstitutionName`, triggering a reverse shell callback.
8. Got a shell as the `orthanc` service account; found user flag outside the expected `/home` path, under the service's own data directory.
9. Found a root-owned cron job performing a `tar` operation on a directory writable by the service account — classic tar wildcard injection to get root execution.

What I Learned

* OSINT against in-character "social media" built for a CTF works exactly like real OSINT: cross-reference someone's own public posts for crackable passwords instead of brute-forcing.
* Medical imaging protocols (DICOM) carry free-text metadata fields that can end up in shell commands on naive server-side implementations — treat any field reaching a subprocess call as untrusted input, protocol or not.
* Client-side sanitizing tools (like `storescu`) aren't a substitute for testing with a raw protocol library that won't "clean" your payload for you.
* `tar`'s wildcard/checkpoint-action behavior is a well-known privesc vector whenever a root cron job tars a directory writable by a lower-privileged user.
