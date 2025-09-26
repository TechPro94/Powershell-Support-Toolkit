# File & Disk Management

- `Check Free Space: Get-PSDrive -PSProvider FileSystem`
- `Largest Files in Downloads: Get-ChildItem "$env:USERPROFILE\Downloads" -Recurse | Sort-Object Length -Descending | Select-Object FullName,Length -First 10`
- `Clear Temp Files: Remove-Item "$env:TEMP\*" -Recurse -Force -ErrorAction SilentlyContinue`
