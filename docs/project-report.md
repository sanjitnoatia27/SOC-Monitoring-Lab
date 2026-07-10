# SOC Monitoring Lab Project Report

## Project Title

SOC Monitoring Lab using Splunk Enterprise

---

# Objective

The objective of this project is to design and implement a beginner-friendly Security Operations Center (SOC) Monitoring Lab capable of collecting, monitoring, and detecting Windows security events using Splunk Enterprise and Sysmon.

This project demonstrates how a Security Information and Event Management (SIEM) platform can be used to monitor endpoint activity and identify suspicious behavior.

---

# Lab Environment

| Component | Description |
|-----------|-------------|
| Attacker Machine | Kali Linux |
| Victim Machine | Windows 11 |
| SIEM | Splunk Enterprise (Free Version) |
| Endpoint Monitoring | Sysmon |
| Virtualization | Oracle VirtualBox |

---

# Architecture

The lab consists of three primary components:

- Kali Linux VM acting as the attacker.
- Windows 11 VM acting as the victim.
- Splunk Enterprise acting as the SIEM platform.

Security events generated on Windows are collected by Sysmon and Windows Security Logs before being analyzed and visualized within Splunk.

---

# Dashboard Modules

## Windows Security

- Total Security Events
- Successful Logins
- Failed Logins
- Authentication Events
- Login Activity Timeline

---

## Sysmon Monitoring

- Top Process Creation
- Top Network Connections
- Top DNS Queries
- Command Execution Monitoring

---

## Threat Detection

- PowerShell Execution Detection
- CMD Execution Detection
- Suspicious Parent-Child Process Detection
- Multiple Failed Login Detection

---

## Alerts & Incidents

- Active Security Alerts
- PowerShell Execution Alert
- CMD Execution Alert
- Recent Security Incidents

---

# Attack Simulation

The following attack simulations were performed from the Kali Linux virtual machine:

- Ping Scan
- Nmap Scan
- PowerShell Execution
- Command Prompt Execution
- DNS Queries
- Failed Login Attempts

These activities generated security events that were successfully captured by Windows Security Logs and Sysmon.

---

# Detection Rules

The project implements several detection rules using Splunk Search Processing Language (SPL):

- Failed Login Detection
- PowerShell Execution Detection
- CMD Execution Detection
- Parent-Child Process Detection
- DNS Monitoring
- Network Connection Monitoring
- Process Creation Monitoring

---

# Technologies Used

- Splunk Enterprise (Free)
- Sysmon
- Windows Security Logs
- Kali Linux
- Oracle VirtualBox
- SPL (Search Processing Language)

---

# Skills Demonstrated

- SIEM Deployment
- Log Collection
- Windows Security Monitoring
- Sysmon Configuration
- SPL Query Development
- Threat Detection
- Dashboard Development
- Security Event Analysis
- Incident Monitoring

---

# Challenges Faced

During the project several technical challenges were encountered, including:

- Sysmon log ingestion issues
- Splunk input configuration
- Dashboard layout customization
- Event filtering
- Noise reduction from Splunk internal processes

Each issue was investigated and resolved through troubleshooting and configuration updates.

---

# Learning Outcomes

Through this project I gained practical experience with:

- Security monitoring using Splunk
- Endpoint logging with Sysmon
- Windows Security Event analysis
- SPL query writing
- Threat detection techniques
- Dashboard creation
- SOC workflow
- Security incident investigation

---

# Conclusion

This project demonstrates the implementation of a beginner-level Security Operations Center (SOC) Monitoring Lab using Splunk Enterprise. By integrating Windows Security Logs, Sysmon, and Kali Linux, the project successfully collects, monitors, and visualizes security events while implementing basic threat detection use cases.

The project provides hands-on experience with SIEM deployment, security monitoring, log analysis, and incident detection, forming a strong foundation for entry-level SOC Analyst roles.