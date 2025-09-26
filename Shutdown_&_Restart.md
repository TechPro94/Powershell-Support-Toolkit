# Shutdown & Restart

- `Restart Computer Immediately: Restart-Computer -Force`
- `Restart with Delay: shutdown /r /t 30 /f`
- `Schedule Restart: schtasks /create /sc once /tn "RestartPC" /tr "shutdown /r /f" /st 02:00`
- `Shutdown Computer: Stop-Computer -Force`
