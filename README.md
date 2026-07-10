# 🛡️SOC Monitoring Lab using Splunk Enterprise

A simple beginner-friendly Security Operations Center (SOC) Monitoring Lab built using **Splunk Enterprise(Free version)**, **Sysmon**, **Windows Security Logs** and **Kali Linux**. This project demonstrates how security events are collected, analyzed, detected and visualized through custom SPL queries and interactive dashboards.


# Project Overview

This project simulates a real-world SOC environment where:

- Kali Linux acts as the attacker.
- Windows 11 acts as the victim machine.
- Sysmon collects detailed system activity.
- Windows Security Logs capture authentication events.
- Splunk Enterprise ingests and analyzes logs.
- Custom SPL queries detect suspicious activities.
- Interactive dashboards provide security monitoring and incident visibility.


## ⭐ Key Features
- Interactive SOC Monitoring Dashboard
- Windows Security Event Monitoring
- Sysmon Log Analysis
- Threat Detection using SPL
- Security Incident Monitoring
- Attack Simulation using Kali Linux
- Custom Splunk Dashboards
- Log Analysis and Visualization




# Architecture

Kali Linux (Attacker)
            Ping
            Nmap Scan
            PowerShell Execution
            Command Prompt Execution

Windows 11 (Victim)
            Windows Security Logs
            Sysmon Logs

Splunk Enterprise (SIEM)
            Windows Security Dashboard
            Sysmon Monitoring
            Threat Detection
            Alerts & Incidents


The following diagram illustrates the complete SOC Monitoring Lab architecture.
![SOC Monitoring Lab Architecture](diagrams/system-architecture.png)



# Technologies Used

| Technology | Purpose |
|------------|---------|
| Splunk Enterprise (Free) | SIEM Platform |
| Sysmon | Endpoint Log Collection |
| Windows Security Logs | Authentication Monitoring |
| Kali Linux | Attack Simulation |
| VirtualBox | Virtualization |
| SPL (Search Processing Language) | Log Analysis |



# Dashboard Features:

# 📸 Project Screenshots

## Windows Security Dashboard
![Windows Security](images/01-windows-security.png)

## Sysmon Monitoring
![Sysmon Monitoring](images/02-sysmon-overview.png)

## Threat Detection
![Threat Detection](images/03-threat-detection.png)

## Alerts & Incidents
![Alerts](images/04-alert-incidents.png)

## Kali Linux Attack Simulation
![Kali](images/05-kali-reconnaissance.png)



## Windows Security
            Total Security Events
            Successful Logins
            Failed Logins
            Authentication Events
            Login Activity Timeline

## Sysmon Monitoring
            Top Process Creation
            Top Network Connections
            Top DNS Queries
            Command Execution Monitoring

## Threat Detection
            PowerShell Execution Detection
            CMD Execution Detection
            Suspicious Parent-Child Processes
            Multiple Failed Login Detection

## Alerts & Incidents
            Active Security Alerts 
            PowerShell Execution Alert
            CMD Execution Alert
            Recent Security Incidents




#  Detection Use Cases
- Failed Login Detection
- PowerShell Execution Monitoring
- Command Prompt Execution Monitoring
- Suspicious Parent-Child Process Detection
- DNS Query Monitoring
- Network Connection Monitoring
- Process Creation Monitoring




# Attack Simulation
The following activities were generated from the Kali Linux VM to produce security logs:
- Ping
- Nmap Scan
- PowerShell Execution
- Command Prompt Execution
- DNS Requests
- Failed Login Attempts
These events were captured by Sysmon and Windows Security Logs before being ingested into Splunk for monitoring and detection.



# Future Improvements
- Configure Email Alerting
- Integrate Splunk Enterprise Security (ES)
- Add MITRE ATT&CK Mapping
- Implement Sigma Detection Rules
- Deploy Splunk Universal Forwarder
- Monitor Multiple Windows Endpoints



# Learning Outcomes
Through this project I learned:
- Splunk Enterprise Administration
- SPL Query Development
- Windows Security Event Analysis
- Sysmon Configuration
- Security Monitoring
- Threat Detection
- SOC Dashboard Development
- Incident Investigation
- Log Collection and Analysis




# Author

**Sanjit Noatia**

Final Year B.Tech Computer Science & Engineering Student

Aspiring SOC Analyst | Cybersecurity Enthusiast | Learning 

GitHub: https://github.com/sanjitnoatia27

LinkedIn: https://www.linkedin.com/in/sanjitnoatia/

If you found this project useful, consider giving it a star⭐.
