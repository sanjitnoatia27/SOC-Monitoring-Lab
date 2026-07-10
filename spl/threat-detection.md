# Threat Detection SPL Queries

## PowerShell Detection
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*powershell.exe"
| stats count by User
| sort -count


## CMD Detection
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*cmd.exe"
| stats count by User
| sort -count


## Suspicious Parent-Child Processes
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*powershell.exe" OR Image="*cmd.exe"
| stats count by ParentImage Image
| sort -count


## Multiple Failed Logins
index=* source="WinEventLog:Security" EventCode=4625
| stats count AS Failed_Attempts by Account_Name
| where Failed_Attempts >= 3
| sort -Failed_Attempts
