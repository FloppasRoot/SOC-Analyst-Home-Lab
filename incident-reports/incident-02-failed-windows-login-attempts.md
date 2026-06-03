# Incident 02 - Failed Windows Login Attempts

## Summary

Three failed login attempts were generated on `Windows-Endpoint`. Wazuh detected the authentication failures and created alerts for `Logon Failure - Unknown user or bad password`.

## Environment

| Field | Value |
| --- | --- |
| SIEM | Wazuh 4.14.5 |
| Endpoint | Windows-Endpoint |
| Agent ID | 001 |
| Endpoint IP | 192.168.217.129 |
| Data source | Windows Security log |

## Alerts Observed

| Field | Value |
| --- | --- |
| Rule description | Logon Failure - Unknown user or bad password |
| Rule ID | 60122 |
| Rule level | 5 |
| Windows Event ID | 4625 |
| Target username | analystt |
| Source IP | 127.0.0.1 |
| Workstation | ANALYST |
| Logon type | 2 |
| Status | 0xc000006d |
| SubStatus | 0xc000006a |

## Evidence

Screenshots:

- `screenshots/07-failed-windows-login-alerts.png`
- `screenshots/08-failed-login-alert-detail.png`

![Failed Windows login alerts](../screenshots/07-failed-windows-login-alerts.png)

![Failed login alert detail](../screenshots/08-failed-login-alert-detail.png)

## Field Interpretation

- Event ID `4625` means a failed Windows logon.
- Logon type `2` means an interactive local logon attempt.
- Status `0xc000006d` with SubStatus `0xc000006a` indicates an unknown user or bad password.
- Source IP `127.0.0.1` indicates the failed attempts were generated locally inside the VM.

## MITRE ATT&CK Mapping

| Technique | ID | Reason |
| --- | --- | --- |
| Brute Force | T1110 | Repeated failed login attempts can indicate password guessing or brute force activity. |

## Analyst Conclusion

True positive lab simulation. The failed logins were intentionally generated to validate authentication monitoring. In a real environment, repeated 4625 events may indicate password guessing, brute force activity, or user error.

## Recommended Response

- Review failed login frequency and target account.
- Check the source system, logon type, and whether a successful login followed the failures.
- If unauthorized, reset affected credentials, disable the account if necessary, and investigate the source host.
