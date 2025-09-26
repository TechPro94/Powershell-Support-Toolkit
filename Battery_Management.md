# Battery Management

- `Generate Battery Report: powercfg /batteryreport /output "$env:USERPROFILE\Desktop\battery_report.html"`
- `Quick Battery Info: Get-CimInstance -ClassName Win32_Battery | Select-Object Name,BatteryStatus,EstimatedChargeRemaining`
- `Battery Capacity: Get-CimInstance -Namespace root\wmi -ClassName BatteryFullChargedCapacity; Get-CimInstance -Namespace root\wmi -ClassName BatteryStaticData`
