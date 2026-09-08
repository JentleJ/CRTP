```powershell
Set-DomainUserPassword -Identity studentx -AccountPassword (ConvertTo-SecureString "Password" -AsPlainText -Force) -Verbose
```
