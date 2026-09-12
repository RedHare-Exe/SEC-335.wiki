# Setup Vulnerable VM
##### Document the bypass method
```Powershell
Set-ExecutionPolicy Bypass -Scope CurrentUser
```
##### Document the 10 vulnerabilities
###### 1. Unquoted service path
When using an unquoted service path, Windows will attempt to start every name of a file before a space as SYSTEM user. As an example, `C:\\Program Files\A Subfolder\Service.exe` is vulnerable to `C:\\Program.exe`, then `C:\\Program Files\A.exe`, then will actually run the intended service. A reverse shell created with SYSTEM permissions using this vulnerability is extremely dangerous. This vulnerability can be mitigated using a PowerShell script (like [this one](https://github.com/NetSecJedi/FixUnquotedPaths/blob/master/FixUnquotedPaths.ps1)) to put quotes around all unquoted service paths.

Sources: [Windows Privilege Escalation — Part 1 (Unquoted Service Path)](https://medium.com/@SumitVerma101/windows-privilege-escalation-part-1-unquoted-service-path-c7a011a8d8ae)
###### 2. `AlwaysInstallElevated`


###### 3. Weak service permissions

###### 4. Weak registry permissions

###### 5. DLL Hijacking

###### 6. Service with missing binary

###### 7. Writable PATH

###### 8. Weak startup folder permissions

###### 9. `unattend.xml` with plaintext credentials

###### 10. Vulnerable scheduled task