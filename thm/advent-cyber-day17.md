THM - Advent of Cyber 2026 Day 17: Unwrap the Evidence
Category: Digital Forensics
Difficulty: Easy

Tools Used

* file, xxd
* hexedit / ghex (hex editor)
* exiftool
* strings
* binwalk
* unzip

Steps

1. Found a file named `grid_dump` on the Desktop with no extension that wouldn't open. Ran `file grid_dump` — system reported it as `data`, meaning the file's signature (magic bytes) was unrecognized.
2. Inspected the raw bytes with `xxd grid_dump | head -2` — the signature at offset 0 was wiped to zeros, but the readable text column still showed `JFIF` and `Exif`, identifying it as a JPEG despite the missing header.
3. Opened the file in a hex editor and restored the correct JPEG signature (`FF D8 FF`) at offset 0, overwriting the zeroed bytes, then saved.
4. Confirmed the repair with `file grid_dump` — now correctly reported as JPEG image data with GPS metadata. Opened the image: a power substation with a caption burned in reading **OPERATION-BLACKOUT**.
5. Pulled EXIF metadata with `exiftool -DateTimeOriginal -c "%.6f" -GPSPosition grid_dump` — got the original timestamp (`2026:12:15 03:47:22`) and GPS position in decimal degrees (`51.507400 N, 0.127800 W`).
6. Converted the GPS position to map-ready format (`latitude, longitude`, minus sign for West) — `51.507400, -0.127800` — pasted into Google Maps, pointing to **London**.
7. Searched the file's raw strings for hidden text (`strings grid_dump | tail -30`) — found a plaintext note left by the bandits: `vault key is bl4ck0ut`, plus the filename `orders.txt` embedded in the data.
8. Ran `binwalk grid_dump` to confirm what type of hidden file was present — found an **encrypted Zip archive** buried at offset `0x92A0B`, containing `orders.txt`.
9. Extracted the archive directly from the image using the recovered password: `unzip -P bl4ck0ut grid_dump`, then read the note with `cat orders.txt` — revealed the attacker's C2 IP (`10.10.13.37`) and the final instruction: disable the **grid lockout** to restore power.

What I Learned

* A file's extension or missing header doesn't define its real type — `file` and raw byte inspection (`xxd`) reveal the truth regardless of what's been tampered with.
* Only a few bytes of a signature are often enough to identify a file type, since surviving readable markers (like JFIF/Exif) point to the format even when the magic bytes themselves are gone.
* EXIF metadata (timestamp, GPS) embedded in an image can place an attacker at a specific time and location — but since EXIF fields are user-writable, they're leads, not proof.
* Files can hide other files entirely — a Zip archive can be appended directly after a JPEG's image data, invisible to a normal image viewer but detectable with `binwalk`.
* `strings` is a fast way to catch careless attacker mistakes, like a plaintext password note left in a file's raw byte stream.
* `unzip` can pull a password-protected archive straight out of a larger file, extra bytes and all, as long as the password and file boundaries are known.
