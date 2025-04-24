To enroll a device into Autopilot that has not been enrolled by the vendor or has not been previously enrolled, or if you need to completely clear a device and start from scratch, you should follow the following process.


**At the OOBE Screen**

1. Shift F10....
2. PowerShell.exe -ExecutionPolicy Bypass
3. `Invoke-WebRequest "Https://raw.githubusercontent.com/Auburn-OIT-Cloud/Intune-Microsoft-Graph/main/Get-WindowsAutoPilotInfo.ps1" -OutFile 'C:\Program Files\WindowsPowerShell\Get-WindowsAutoPilotInfo.ps1'`
4. `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`
5. cd `‘C:\Program Files’`
6. cd `.\WindowsPowerShell`
7. `.\Get-WindowsAutoPilotInfo.ps1 -online -appsecret Mvu8Q~r.9K5T7xm08pVXrd6mAWsAZ0oOpcYVJaRz`
