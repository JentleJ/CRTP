**Display name of the GPO applied on StudentMachines OU**

```powershell
Get-DomainOU -Identity "StudentMachines" | select gplink                           

Get-DomainGPO -Identity "{7478F170-6A0C-490C-B355-9E4618BC785D}"  
```
![[Pasted image 20260823165423.png]]

**Bloodhound**
![[Pasted image 20260823141913.png]]

>[!success] STUDENTS