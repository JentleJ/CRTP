**ActiveDirectory Rights for RDPUsers group on the users named ControlxUser** : ACL แน่ๆ
```powershell
Get-DomainObjectAcl -SamAccountName Control* -ResolveGUIDs
```

![[Pasted image 20260823140505.png]]

>[!success] GenericALL

หรือลองใช้ BloodHound ดู
```powershell
mkdir C:\AD\Tools\BHOutput #สร้างไว้เก็บไฟล์ BloodHound โดยเฉพาะ

C:\AD\Tools\Loader.exe -Path C:\AD\Tools\sharphound\SharpHound.exe -args --collectionmethods All --outputdirectory C:\AD\Tools\BHoutput
```
 
![[Pasted image 20260823140739.png]]