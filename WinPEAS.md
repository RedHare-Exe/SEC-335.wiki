# Task 1
![[{E1508D77-A1CA-48C7-8633-E2E870E25268}.png]]
*Screenshot of WinPEAS banner and initial execution.*

*Screenshot of the color-coded output summary.*

*Output file saved as winpeas_output_\[yourname].txt.*

*The commands I used.*

##### What hash algorithm does WinPEAS use for verification? What is the file hash?
In their GitHub Releases tab, WinPEAS uses the SHA256 algorithm for verification of most  files. However, the `.ps1` script that we used is not listed in the releases page. I used `Get-FileHash -A SHA256` to get the SHA256 hash of the file anyway.

```
WinPEAS SHA-256 Hash: 20122BF2BB2EC53BF6D5B83D55BC8AAD23EEDA3C78C8223BE3805566AEA5CB42
```
##### What does the RED/YELLOW/GREEN color coding indicate?
![[{4F94E439-4222-4BFE-AB86-2925903BEA60}.png]]
Red "indicates special privilege over an object or misconfiguration." Green "indicates protection is enabled or something is well configured." Yellow "indicates links."
##### How long did the full scan take? What factors affect scan duration?
The full scan never finished. I'm not sure what factors affect scan duration, but I assume that one of them is performance and hardware allocation.