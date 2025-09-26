# Network & Connectivity

- `Ping Test: Test-Connection 8.8.8.8 -Count 4`
- `Port/DNS Test: Test-NetConnection www.google.com -Port 443`
- `List Network Adapters: Get-NetAdapter | Select-Object Name,Status,LinkSpeed`
- `Adapter Statistics: Get-NetAdapterStatistics -Name "Ethernet"`
- `Bandwidth Usage (Live): Get-Counter '\Network Interface(*)\Bytes Total/sec' -SampleInterval 2 -MaxSamples 5`
- `Install Speedtest Module: Install-Module -Name Speedtest`
- `Run Internet Speed Test: Speedtest`
