**Identify a machine in the target domain where a Domain Admin session is available.** 
![[Pasted image 20260824102144.png]]
![[Pasted image 20260824102150.png]]
![[Pasted image 20260824102207.png]]
ดูเหมือนว่าเราต้อง Compromise MGMT ให้ได้ก่อน

**• Compromise the machine and escalate privileges to Domain Admin by abusing reverse shell on dcorp-ci.**

```powershell
winrs -r:dcorp-mgmt cmd /c "set username"
```
![[Pasted image 20260824104726.png]]
เรามีสิทธิ์ remote ไปที่ mgmt

**• Escalate privilege to DA by abusing derivative local admin through dcorp-adminsrv.On dcorp-adminsrv, tackle application allowlisting using:** 
	**– Gaps in Applocker rules.** 
	**– Disable Applocker by modifying GPO applicable to dcorp-adminsrv**
