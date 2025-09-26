# User & Session Management

- `Log Off a Session: logoff <SessionID>`
- `Force Sign Out Disconnected Sessions: quser | ForEach-Object { if ($_ -match "Disc") { logoff ($_.Split()[2]) } }`
