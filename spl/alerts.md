# Alerts & Incident Monitoring SPL Queries

## Active Security Alerts
index=* source="WinEventLog:Security" EventCode=4625
| stats count AS Failed_Attempts by Account_Name
| where Failed_Attempts >= 3
| sort - Failed_Attempts


## PowerShell Execution Alert
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*powershell.exe"
| search NOT User="NT SERVICE\\Splunkd"
| table _time User Image CommandLine
| sort -_time


## CMD Execution Alert
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search Image="*cmd.exe"
| search NOT User="NT SERVICE\\Splunkd"
| table _time User Image CommandLine
| sort -_time

## Recent Security Incidents
index=* (
source="WinEventLog:Security" EventCode=4625
OR
(source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*powershell.exe")
OR
(source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*cmd.exe")
)
| eval Event=case(
EventCode=4625,"Failed Login",
like(Image,"%powershell.exe"),"PowerShell Execution",
like(Image,"%cmd.exe"),"CMD Execution"
)
| table _time Event User Account_Name Image CommandLine
| sort -_time
