### ดูโครงสร้าง Forest

**1. เช็คก่อนว่าเราอยู่ที่ไหน**
![[Pasted image 20260823134853.png]]
dollarcorp.moneycorp.local

**2. พยายามดูโครงสร้างคร่าวๆ**
```powershell
# run invishell and import powerview.ps1
Get-ForestDomain | select Name, Parent
Geyt-DomainTrust | select SourceName, TargetName, TrustDirection, TrustAttributes
```
![[Pasted image 20260823134537.png]]
เราจะเห็นอีก Forest นึงคือ eurocorp.local และได้ flag 4 ด้วย เลยหาต่อ

**[[Flag 4]]**
**Trust Direction for the trust between dollarcorp.moneycorp.local and eurocorp.local**
```
Bidirectional
```

```powershell
Get-Forest -Forest eurocorp.local
```
![[Pasted image 20260823134437.png]]

**ทีนี้เราก็จะวาดโครงสร้างออกมาได้คร่าวๆ**
![[Pasted image 20260823134558.png]]

---
### Enum Domain ที่เราอยู่

**[[Flag 1]]**
**SID of the member of the Enterprise Admins group** = แปลว่า enum group
```powershell
Get-DomainGroupMember -Identity "Administrators" -Recurse
```
![[Pasted image 20260823135826.png]]
**SID of the member of the Enterprise Admins group**
S-1-5-21-335606122-960912869-3279953914-500

**[[Flag 2]]**
**ActiveDirectory Rights for RDPUsers group on the users named ControlxUser** : ACL แน่ๆ
```powershell
Get-DomainObjectAcl -SamAccountName Control* -ResolveGUIDs
```

![[Pasted image 20260823140505.png]]
GenericALL

หรือลองใช้ BloodHound ดู
```powershell
mkdir C:\AD\Tools\BHOutput #สร้างไว้เก็บไฟล์ BloodHound โดยเฉพาะ

C:\AD\Tools\Loader.exe -Path C:\AD\Tools\sharphound\SharpHound.exe -args --collectionmethods All --outputdirectory C:\AD\Tools\BHoutput
```
 
![[Pasted image 20260823140739.png]]

**Flag 3**
**Display name of the GPO applied on StudentMachines OU**
![[Pasted image 20260823141913.png]]
STUDENTS

---
## Learning Objective 1
Enumerate following for the dollarcorp domain:
Use BloodHound to identify the shortest path to Domain Admins in the dollarcorp domain
Find a file share where studentx has Write permissions