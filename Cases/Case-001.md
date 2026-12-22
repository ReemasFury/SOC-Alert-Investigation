# Case 001: SOC335, CVE-2024-49138 Exploitation (Medium, True Positive)
## Summary
External IP 185.107.56.141 brute-forced RDP, logged in as Victor (172.16.17.207),
and ran a malicious svohost.exe from C:\temp. Endpoint contained.
## Timeline
Add exact times from the logs: first RDP failures, successful login, PowerShell launch, C2 download.
## IOCs
IP 185.107.56.141 | C2 URL (add) | hash b432dcf4... (30/72 on VT) | svohost.exe
## ATT&CK
T1110, T1021.001, T1078, T1059.001, T1036.005
## Actions
Contain host, block IP and C2, quarantine the file (it was not quarantined), reset Victor's credentials, hunt other hosts for the hash, restrict RDP exposure, patch the CVE.
## Lessons
Check logs for the C2 request before answering. Verify the file's path against the legitimate one.
