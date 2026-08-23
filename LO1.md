**1. เช็คก่อนว่าเราอยู่ที่ไหน**
![[Pasted image 20260823134853.png]]
dollarcorp.moneycorp.local

---

**2. พยายามดูโครงสร้างคร่าวๆ**
```powershell
# run invishell and import powerview.ps1
Get-ForestDomain | select Name, Parent
Geyt-DomainTrust | select SourceName, TargetName, TrustDirection, TrustAttributes
```
![[Pasted image 20260823134537.png]]
เราจะเห็นอีก Forest นึงคือ eurocorp.local เลยหาต่อ

```powershell
Get-Forest -Forest eurocorp.local
```
![[Pasted image 20260823134437.png]]

**ทีนี้เราก็จะวาดโครงสร้างออกมาได้คร่าวๆ**
![[Pasted image 20260823134558.png]]

---
### Enum Domain ที่เราอยู่

**1. Flag 1**
```powershell
Get-DomainGroupMember -Identity "Administrators" -Recurse
```
