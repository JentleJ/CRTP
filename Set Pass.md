```powershell
Set-DomainUserPassword -Identity studentx -AccountPassword (ConvertTo-SecureString "Password@123" -AsPlainText -Force) -Verbose
```