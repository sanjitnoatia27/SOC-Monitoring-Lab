# Sysmon Monitoring SPL Queries

## Top Process Creation
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search NOT Image="*splunk*" NOT Image="*splunkd*" NOT Image="*postgres*"
| stats count by Image
| sort -count
| head 10



## Top Network Connections
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| search NOT Image="*splunk*" NOT Image="*postgres*" NOT Image="*splunkd*"
| stats count by Image
| sort -count
| head 10



## Top DNS Queries
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=22
| search NOT Image="*splunk*" NOT Image="*postgres*" NOT Image="*splunkd*"
| stats count by QueryName
| sort -count
| head 10



## Command Execution Monitoring
source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
| search (Image="*powershell.exe" OR Image="*cmd.exe")
| search NOT User="NT SERVICE\\Splunkd"
| stats count by Image
| sort -count
