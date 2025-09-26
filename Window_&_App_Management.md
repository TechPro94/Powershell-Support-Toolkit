# Window & App Management

- `Close All Explorer Windows: Stop-Process -Name explorer -Force; Start-Process explorer.exe`
- `Close All Apps: Get-Process | Where-Object { $_.MainWindowHandle -ne 0 -and $_.ProcessName -notin 'explorer','powershell','System','Idle'} | ForEach-Object { Stop-Process -Id $_.Id -Force }`
- `Close Specific App (Example: Chrome): Stop-Process -Name chrome -Force`
- `Log Off Immediately (close everything): shutdown /l`
