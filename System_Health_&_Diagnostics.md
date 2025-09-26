# System Health & Diagnostics

- `System File Checker (SFC): sfc /scannow`
- `SFC Log Export: sfc /scannow | Out-File -FilePath "$env:USERPROFILE\Desktop\sfc_log.txt" -Encoding utf8`
- `DISM Check Health: DISM /Online /Cleanup-Image /CheckHealth`
- `DISM Scan Health: DISM /Online /Cleanup-Image /ScanHealth`
- `DISM Restore Health: DISM /Online /Cleanup-Image /RestoreHealth`
- `Check Disk (CHKDSK): chkdsk C: /f /r`
