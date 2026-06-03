# SOC Analyst Home Lab: Wazuh SIEM, Sysmon Telemetry, and Incident Response

## Project Overview

This project documents a beginner SOC analyst home lab built with Wazuh, Sysmon, and a monitored Windows endpoint. The goal was to demonstrate the full analyst workflow: collect endpoint telemetry, generate safe suspicious activity, investigate alerts, map findings to MITRE ATT&CK, and document incidents.

## What This Lab Demonstrates

- SIEM/XDR deployment and endpoint enrollment with Wazuh
- Windows endpoint telemetry collection using Sysmon
- Windows authentication monitoring using Event ID 4625
- File Integrity Monitoring for sensitive file changes
- Alert triage using Wazuh Threat Hunting
- MITRE ATT&CK mapping and incident report writing

## Lab Architecture

```mermaid
flowchart LR
    Host["Windows Host / VMware Workstation"]
    Wazuh["Wazuh Server\nUbuntu\n192.168.217.10"]
    Win["Windows-Endpoint\nWindows 11\n192.168.217.129"]
    Kali["Kali Linux\nOptional attacker VM"]

    Host --> Wazuh
    Host --> Win
    Host --> Kali
    Win -->|"Wazuh agent + Sysmon logs"| Wazuh
    Kali -. "future lab traffic" .-> Win
```

## Network Design

| Network | Purpose |
| --- | --- |
| VMnet8 / NAT | Internet access for updates and downloads |
| VMnet1 / Host-only | Private SOC lab network |

| System | Role | Lab IP |
| --- | --- | --- |
| Wazuh-Server | SIEM/XDR server | 192.168.217.10 |
| Windows-Endpoint | Monitored Windows host | 192.168.217.129 |
| Kali | Optional test system | Not used in these incidents |

## Tools Used

| Tool | Purpose |
| --- | --- |
| VMware Workstation | Virtual lab environment |
| Ubuntu | Wazuh server operating system |
| Wazuh 4.14.5 | SIEM/XDR, alerting, threat hunting, FIM |
| Windows 11 | Monitored endpoint |
| Wazuh Agent | Endpoint log forwarding |
| Sysmon | Windows process and event telemetry |
| PowerShell | Safe simulation and validation commands |

## Detection Scenarios

| Incident | Scenario | Main Evidence | MITRE ATT&CK |
| --- | --- | --- | --- |
| 01 | Suspicious PowerShell execution | Sysmon Event ID 1, Wazuh PowerShell alerts | T1059.001, T1082, T1016 |
| 02 | Failed Windows login attempts | Windows Security Event ID 4625 | T1110 |
| 03 | File integrity change detection | Wazuh syscheck/FIM alerts | T1070.004, T1485 |

## Screenshot Evidence

Store screenshots in the `screenshots/` folder using these filenames:

| File | Evidence |
| --- | --- |
| `01-wazuh-dashboard-running.png` | Wazuh dashboard reachable at `https://192.168.217.10` |
| `02-wazuh-agent-active.png` | Windows endpoint enrolled and active |
| `03-windows-agent-sysmon-services.png` | `WazuhSvc` and `Sysmon64` running on Windows |
| `04a-local-sysmon-event-log.png` | Local Sysmon events on Windows |
| `04-sysmon-events-in-wazuh.png` | Sysmon events visible in Wazuh |
| `05-suspicious-powershell-alerts.png` | Wazuh PowerShell alert list |
| `06-powershell-alert-detail.png` | Raw PowerShell alert fields |
| `07-failed-windows-login-alerts.png` | Failed login alerts |
| `08-failed-login-alert-detail.png` | Event ID 4625 details |
| `09-fim-folder-configured.png` | FIM folder configuration |
| `10-fim-file-change-commands.png` | File create/modify/delete test commands |
| `11-fim-alerts-in-wazuh.png` | FIM alert list |
| `12-fim-alert-detail.png` | FIM deleted-file alert details |

## Incident Reports

- [Incident 01 - Suspicious PowerShell Execution](incident-reports/incident-01-suspicious-powershell-execution.md)
- [Incident 02 - Failed Windows Login Attempts](incident-reports/incident-02-failed-windows-login-attempts.md)
- [Incident 03 - File Integrity Change Detected](incident-reports/incident-03-file-integrity-change-detected.md)

## Analyst Notes

- [Incident 01 Notes](notes/incident-01-notes.txt)
- [Incident 02 Notes](notes/incident-02-notes.txt)
- [Incident 03 Notes](notes/incident-03-notes.txt)

## Key Lessons Learned

- Sysmon provides useful Windows process telemetry, but Wazuh must be configured to collect the `Microsoft-Windows-Sysmon/Operational` event channel.
- A SIEM alert is only the starting point. Useful investigation requires opening the event details and reviewing fields such as command line, process path, parent process, user, event ID, and timestamp.
- Windows Event ID 4625 is important for authentication monitoring and can show failed login attempts, target account, source address, logon type, and failure reason.
- File Integrity Monitoring helps detect file creation, modification, and deletion in monitored paths.
- Mapping alerts to MITRE ATT&CK makes the investigation easier to communicate in resume projects and interviews.

## Resume Summary

Built a SOC analyst home lab using Wazuh, Sysmon, and Windows 11 to collect endpoint telemetry, detect suspicious PowerShell activity, failed login attempts, and file integrity changes; mapped alerts to MITRE ATT&CK and documented investigations with incident reports.

## Safety Scope

All activity in this project was performed inside a private virtual lab. No public systems were scanned or attacked, and no real malware was used.
