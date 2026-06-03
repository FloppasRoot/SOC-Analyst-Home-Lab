# Incident 03 - File Integrity Change Detected

## Summary

A test file was created, modified, and deleted inside `C:\SOC-Lab\FIM-Test` on `Windows-Endpoint`. Wazuh File Integrity Monitoring detected the file activity in real time and generated alerts.

## Environment

| Field | Value |
| --- | --- |
| SIEM | Wazuh 4.14.5 |
| Endpoint | Windows-Endpoint |
| Agent ID | 001 |
| Monitored folder | `C:\SOC-Lab\FIM-Test` |
| Monitoring mode | Realtime |

## Test Commands

```powershell
"Initial test content" | Out-File "C:\SOC-Lab\FIM-Test\important-file.txt"
Start-Sleep -Seconds 5

"Modified content at $(Get-Date)" | Out-File "C:\SOC-Lab\FIM-Test\important-file.txt" -Append
Start-Sleep -Seconds 5

Remove-Item "C:\SOC-Lab\FIM-Test\important-file.txt"
```

## Alert Details

| Field | Value |
| --- | --- |
| Decoder | syscheck_deleted |
| Rule description | File deleted. |
| Rule ID | 553 |
| Rule level | 7 |
| File path | `c:\soc-lab\fim-test\important-file.txt` |
| Event | deleted |
| Mode | realtime |

## Evidence

Screenshots:

- `screenshots/09-fim-folder-configured.png`
- `screenshots/10-fim-file-change-commands.png`
- `screenshots/11-fim-alerts-in-wazuh.png`
- `screenshots/12-fim-alert-detail.png`

![FIM folder configured](../screenshots/09-fim-folder-configured.png)

![FIM file change commands](../screenshots/10-fim-file-change-commands.png)

![FIM alerts in Wazuh](../screenshots/11-fim-alerts-in-wazuh.png)

![FIM alert detail](../screenshots/12-fim-alert-detail.png)

## MITRE ATT&CK Mapping

| Technique | ID | Reason |
| --- | --- | --- |
| File Deletion | T1070.004 | A monitored file was deleted. |
| Data Destruction | T1485 | File deletion can represent destructive activity if unauthorized. |

## Analyst Conclusion

True positive lab simulation. The file deletion was intentional, but in a real environment a deleted or modified monitored file may indicate defense evasion, tampering, or destructive activity.

## Recommended Response

- Review the changed file path, timestamp, hashes, and user context.
- Identify the process responsible for the file change.
- If unauthorized, preserve evidence, restore the file from backup if needed, and search for additional file changes.
