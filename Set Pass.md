```
Import-Module ActiveDirectory
```
```powershell
Set-DomainUserPassword -Identity student668 -AccountPassword (ConvertTo-SecureString "Password" -AsPlainText -Force) -Verbose
```

```powershell
$user = [ADSI]"WinNT://dollarcorp/student668,user"

$user.ChangePassword("nFmUfD8tp6U6VGyU","Password")
```
