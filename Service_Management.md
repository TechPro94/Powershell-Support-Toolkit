# Service Management

- `Restart Print Spooler: Restart-Service -Name spooler -Force`
- `Restart Windows Update: Restart-Service -Name wuauserv -Force`
- `Restart DNS Client: Restart-Service -Name dnscache -Force`
- `Restart Explorer Shell: Stop-Process -Name explorer -Force; Start-Process explorer.exe`
