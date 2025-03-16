creating an OU via Powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=suat,DC=local"

Deleting an OU 
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=suat,DC=local" -Recursive

Moving items to a new Ou 

Move-ADObject -Identity "CN=WKS01,OU=Computers,DC=suat,DC=local" -TargetPath "OU=Software Deploy,DC=suat,DC=local"
Move-ADObject -Identity "CN=suat gungor,OU=Users,DC=suat,DC=local" -TargetPath "OU=Software Deploy,DC=suat,DC=local"

Searching the Event Log Using PowerShell
Get-WinEvent -LogName System |
Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -like "*PuTTY*" } |
Format-List TimeCreated, Message
