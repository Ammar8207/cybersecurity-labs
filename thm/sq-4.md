# THM - Advent of Cyber 2026 Side Quest 4: Hand-Me-Down
Category: Windows Reverse Engineering / Privilege Escalation
Difficulty: Medium

Tools Used

* RDP (xfreerdp)
* PowerShell
* Sysinternals Strings
* System Informer
* C# via PowerShell Add-Type (P/Invoke)

Steps

1. Connected via RDP with recovered standard-user credentials.
2. Found a leftover crash dump from a monitoring agent's service process under its ProgramData crashdumps folder.
3. Extracted the process's environment block from the dump using a Unicode-aware string search (`strings -el`) — recovered the agent's license key (user flag) directly from an environment variable in the dump.
4. Checked the service configuration (`sc.exe qc`, registry `ServiceDll` lookup) — found the actual service DLL was locked down on disk with strict ACLs, unreadable by the standard user.
5. Found the service checks for the existence of a specific log file to flip into a "support/debug mode" — and that the logs directory permitted standard users to create files in it.
6. Created the debug-switch file; the service relaunched its tray helper process in support mode.
7. Opened System Informer, inspected the tray process's Handles tab, unticked "Hide unnamed handles" — found the tray held an inherited, full-control Process handle to the SYSTEM-level service process (a handle-inheritance bug).
8. Wrote a small C# helper (loaded via PowerShell `Add-Type`) to open the tray with `PROCESS_DUP_HANDLE`, duplicate its leaked handle, and spawn a new process with `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` set to that handle — classic parent-process spoofing to inherit SYSTEM's token.
9. Confirmed `nt authority\system` in the spawned shell, then read the root flag from the Administrator's desktop.

What I Learned

* Crash dumps capture a process's full environment block — treat them as sensitive data, not just debugging artifacts.
* A "debug mode" trigger based solely on a file's existence (not any authentication) is a privilege-boundary bug if a lower-privileged account can create that file.
* Passing `bInheritHandles = TRUE` (or failing to mark a sensitive handle non-inheritable) when a SYSTEM-level process spawns a user-session helper is a direct SYSTEM-handle leak.
* Parent-process spoofing via `PROC_THREAD_ATTRIBUTE_PARENT_PROCESS` doesn't require stealing a token at all — a leaked handle with `PROCESS_CREATE_PROCESS`/full-control rights is enough on its own.
