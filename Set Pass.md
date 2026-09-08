```
Import-Module ActiveDirectory
```
```powershell
Set-DomainUserPassword -Identity student668 -AccountPassword (ConvertTo-SecureString "Password" -AsPlainText -Force) -Verbose
```

```powershell
$old = Read-Host "nFmUfD8tp6U6VGyU" -AsSecureString
$new = Read-Host "Password" -AsSecureString

Set-ADAccountPassword -Identity student668 -OldPassword $old -NewPassword $new
```