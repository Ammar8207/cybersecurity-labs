THM - Advent of Cyber 2026 Day 20: Casing the Joint
Category: Network Fundamentals / Scanning
Difficulty: Easy

Tools Used

* nmap (default scan, -sV version detection, -sU UDP scan with scripts)
* curl (fetch and read a web page)
* nc / netcat (banner grabbing and plain TCP connections)

Steps

1. Ran a default nmap scan: four open ports — 22/tcp, 80/tcp, 3000/tcp, 8080/tcp.
2. Fetched the dashboard on port 80 with curl and read the page source; an HTML comment said the grid relay was still broadcasting on UDP 40311.
3. Ran nmap -sV on port 8080: the guessed "http-proxy" was really GridManager/1.6.1 — an old version worth checking for known bugs.
4. Connected to port 3000 with nc: Techo-Relay v3.1 leaked a flag straight in its banner — THM{b4nd1t_c0mms_l3ak3d}.
5. Scanned the hinted UDP port with sudo nmap -sUVC -p 40311: the Grid Relay Beacon replied with instructions — open the control channel on port 1225 by knocking on 24, 12, 2026 in that order.
6. Knocked with three single-port scans chained by && (order matters, and -Pn -n keeps each knock fast so the sequence doesn't time out): 24, then 12, then 2026.
7. Connected to the now-open port 1225 with nc: the control channel printed the final flag — THM{f0und_th3_w4y_1n}.

What I Learned

* The default nmap scan only checks the top 1000 ports — the port that mattered here (1225) only showed up as "filtered" on the full -p- scan.
* nmap's service column is just a guess from the port number; -sV asks the service itself what it is.
* Not everything lives on TCP: a plain scan never touches UDP, and the clue to the whole second half of the room was one HTML comment pointing at a UDP port.
* Port knocking is a firewall that opens a hidden door only when the right ports are hit in the right order — like an apartment owner who answers only after you knock on three specific doors in sequence.
* Services can leak information (and flags) just by being asked who they are.
