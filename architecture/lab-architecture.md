# Lab Architecture

## Purpose

The lab is designed to simulate a small SOC environment with one SIEM server and one monitored Windows endpoint. The focus is on understanding how endpoint activity becomes searchable security telemetry.

## Components

| Component | Description |
| --- | --- |
| Wazuh-Server | Ubuntu VM running Wazuh manager, indexer, and dashboard |
| Windows-Endpoint | Windows 11 VM monitored by Wazuh agent and Sysmon |
| Kali | Optional VM for future network/security testing |
| VMware Workstation | Hypervisor used to isolate the lab |

## Log Flow

```mermaid
sequenceDiagram
    participant User as Analyst
    participant Win as Windows-Endpoint
    participant Sysmon as Sysmon
    participant Agent as Wazuh Agent
    participant Wazuh as Wazuh Server

    User->>Win: Run safe test command
    Win->>Sysmon: Generate Windows event
    Sysmon->>Agent: Event available in Windows Event Log
    Agent->>Wazuh: Forward event to Wazuh manager
    Wazuh->>User: Alert visible in Threat Hunting
```

## Network Notes

The lab uses two VMware network types:

- NAT network for internet access.
- Host-only network for private SOC lab communication.

The Wazuh server uses `192.168.217.10` on the private network. The Windows endpoint reports from `192.168.217.129`.

## Why This Design Matters

This design separates lab monitoring traffic from the real home network. It also makes the SIEM address stable, which is important because the Windows Wazuh agent needs a consistent manager IP.

