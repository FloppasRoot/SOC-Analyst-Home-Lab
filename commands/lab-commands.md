# Lab Commands

## Windows Endpoint Service Check

```powershell
Get-Service WazuhSvc,Sysmon64
ipconfig
```

## Local Sysmon Event Check

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
  Select TimeCreated,Id,ProviderName
```

## Generate Notepad Process Event

```powershell
Start-Process notepad
```

## Suspicious PowerShell Simulation

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "whoami; hostname; ipconfig"
```

## FIM Test Folder Configuration

```powershell
New-Item -ItemType Directory -Path "C:\SOC-Lab\FIM-Test" -Force
```

## FIM File Change Simulation

```powershell
"Initial test content" | Out-File "C:\SOC-Lab\FIM-Test\important-file.txt"
Start-Sleep -Seconds 5

"Modified content at $(Get-Date)" | Out-File "C:\SOC-Lab\FIM-Test\important-file.txt" -Append
Start-Sleep -Seconds 5

Remove-Item "C:\SOC-Lab\FIM-Test\important-file.txt"
```

