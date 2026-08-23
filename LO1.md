**Enumerate following for the dollarcorp domain:**
	– Users
	– Computers
	– Domain Administrators
	– Enterprise Administrator
[[Lab Structure]] ได้ [[Flag 1]], [[Flag 2]], [[Flag 3]] and [[Flag 4]]

**Use BloodHound to identify the shortest path to Domain Admins in the dollarcorp domain**:
![[Pasted image 20260823143410.png]]

**Find a file share where studentx has Write permissions:**
ตรวจสอบ share ที่เราเข้าได้
```powershell
Invoke-ShareFinder -CheckShareAccess
```
![[Pasted image 20260823145028.png]]
AI ชื่อเเปลกลองเขียนเลย

```powershell
echo "test" > \\dcorp-ci.dollarcorp.moneycorp.local\AI\test.txt
```
![[Pasted image 20260823145232.png]]
ไม่มี error = เขียนได้!!!