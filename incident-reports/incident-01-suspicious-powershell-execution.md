# Incident 01 - Suspicious PowerShell Execution

## Summary

A controlled PowerShell command was executed on `Windows-Endpoint` using `-NoProfile` and `-ExecutionPolicy Bypass`. Wazuh received Sysmon Event ID 1 process creation telemetry and generated PowerShell-related alerts.

## Environment

| Field | Value |
| --- | --- |
| SIEM | Wazuh 4.14.5 |
| Endpoint | Windows-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.217.129 |
| Data source | Microsoft-Windows-Sysmon/Operational |

## Test Command

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "whoami; hostname; ipconfig"
```

## Alerts Observed

| Rule ID | Rule Description | Level |
| --- | --- | --- |
| 92027 | PowerShell process spawned PowerShell instance | 4 |
| 92205 | PowerShell process created an executable file in Windows root folder | 9 |
| 92213 | Executable file dropped in folder commonly used by malware | 15 |

## Evidence

Screenshots:

- `screenshots/05-suspicious-powershell-alerts.png`
- `screenshots/06-powershell-alert-detail.png`

![Suspicious PowerShell alerts](../screenshots/05-suspicious-powershell-alerts.png)

![PowerShell alert detail](../screenshots/06-powershell-alert-detail.png)

Important fields observed:

- `agent.name`: Windows-Endpoint
- `data.win.eventdata.commandLine`: PowerShell command with `-NoProfile` and `-ExecutionPolicy Bypass`
- `data.win.eventdata.image`: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- `data.win.system.channel`: `Microsoft-Windows-Sysmon/Operational`
- `data.win.system.eventID`: 1

## MITRE ATT&CK Mapping

| Technique | ID | Reason |
| --- | --- | --- |
| PowerShell | T1059.001 | PowerShell was used to execute commands. |
| System Information Discovery | T1082 | The command included `whoami` and `hostname`. |
| System Network Configuration Discovery | T1016 | The command included `ipconfig`. |

## Analyst Conclusion

True positive lab simulation. The command was intentionally executed for testing, but the behavior is suspicious and would require investigation in a real environment.

## Recommended Response

- Review command line, parent process, user, process path, and timestamp.
- Check whether the activity was authorized.
- If unauthorized, isolate the host, preserve evidence, and investigate related process/file activity.
