# THM - Advent of Cyber 2026 Side Quest 2: Box Office
Category: File Forensics / Binary Carving
Difficulty: Medium

Tools Used

* file
* ffprobe
* Python (struct, re)
* tmux

Steps

1. Downloaded the challenge MP4 from a presigned S3 URL (time-limited — had to re-fetch once after it expired).
2. Walked the MP4's box structure with a small Python script parsing the ISO-BMFF headers (ftyp/moov/free/mdat) — found a second, unexpected `free` box appended after `mdat`.
3. Extracted that box's contents: a riddle in plaintext plus a 64-byte hex-encoded ELF header.
4. Overwrote the first 64 bytes of a copy of the MP4 with the decoded ELF header — `file` then correctly identified it as a 64-bit ELF executable.
5. Made it executable and ran it — launched a terminal Sokoban-style crate-pushing puzzle.
6. Captured the puzzle board precisely with `tmux capture-pane` to get exact text/positions instead of relying on a screenshot.
7. Solved the logic: push crates onto tiles so the crates' own labels read in ascending order left-to-right; the final code is read off by taking each tile's own letter where empty, or the crate's letter where one sits on it.
8. Submitted the derived code as the flag.

What I Learned

* Container file formats (MP4's box structure) are just TLV-style and will tolerate junk appended boxes — worth walking the structure programmatically rather than trusting `file`/`ffprobe` alone when something's off.
* Terminal-rendered puzzles need exact-text capture (`tmux capture-pane`), not a screenshot, for reliable parsing.
