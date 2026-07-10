# Windows Security SPL Queries

## Total Security Events
index=* source="WinEventLog:Security"
| stats count AS "Total Security Events"


## Successful Logins
index=* source="WinEventLog:Security" EventCode=4624 
|  stats count AS "Successful Logins"


## Failed Logins
index=* source="WinEventLog:Security" EventCode=4625 
|  stats count AS "Failed Logins"

## Authentication Events
index=* source="WinEventLog:Security" (EventCode=4624 OR EventCode=4625 OR EventCode=4634 OR EventCode=4647) 
| stats count AS "Authentication Events"


## Login Activity Timeline
index=* source="WinEventLog:Security" EventCode=4624 
| timechart span=1h count AS "Successful Logins"
