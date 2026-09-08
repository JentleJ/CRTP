```powershell
Set-DomainUserPassword -Identity student668 -AccountPassword (ConvertTo-SecureString "Password" -AsPlainText -Force) -Verbose
```
