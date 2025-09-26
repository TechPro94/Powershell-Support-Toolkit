# CPU & Performance

- `CPU Snapshot: Get-Counter '\Processor(_Total)\% Processor Time'`
- `Live CPU Monitoring: Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 1 -MaxSamples 10`
- `Top Processes by CPU Time: Get-Process | Sort-Object CPU -Descending | Select-Object -First 10 Name,CPU`
- `System Health Overview: Get-Counter '\Processor(_Total)\% Processor Time','\Memory\Available MBytes','\LogicalDisk(_Total)\% Free Space'`
