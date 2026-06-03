# Detection Summary

## Detection Coverage

| Area | Detection | Data Source |
| --- | --- | --- |
| Process activity | PowerShell execution and process creation | Sysmon Event ID 1 |
| Authentication | Failed Windows logon attempts | Windows Security Event ID 4625 |
| File integrity | File creation, modification, and deletion | Wazuh syscheck/FIM |

## Useful Wazuh Searches

```text
Microsoft-Windows-Sysmon
```

```text
data.win.eventdata.image: *powershell*
```

```text
4625
```

```text
FIM-Test
```

## Notes

The exact field names can vary by Wazuh version and view. If a narrow field search returns no results, start with a broad search term such as `Microsoft-Windows-Sysmon`, `powershell`, `4625`, or the monitored file path.

