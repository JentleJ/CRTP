### 1. [[PowerView]] (ACL Enumeration)

#### 🛡️ การตรวจสอบ ACL บนวัตถุและพาธ

```powershell
# ดึงข้อมูล ACLs ที่เชื่อมโยงกับวัตถุผู้ใช้ที่ระบุ พร้อมแปลงค่า GUID (-ResolveGUIDs)
Get-DomainObjectAcl -SamAccountName student1 -ResolveGUIDs

# ดึงข้อมูล ACLs ของวัตถุแบบค้นหาตามตำแหน่ง LDAP SearchBase ที่กำหนด
Get-DomainObjectAcl -SearchBase "LDAP://CN=Domain Admins,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local" -ResolveGUIDs -Verbose

# ค้นหา ACEs ที่น่าสนใจหรือสิทธิ์ที่ผิดปกติบนโดเมน (Interesting ACEs)
Find-InterestingDomainAcl -ResolveGUIDs

# ดึงข้อมูล ACLs ของไฟล์หรือโฟลเดอร์แชร์ตามพาธที่กำหนด
Get-PathAcl -Path "\\dcorp-dc.dollarcorp.moneycorp.local\sysvol"
```

_อธิบาย:_
- **`Get-DomainObjectAcl`**: ใช้ดึงสิทธิ์การเข้าถึงของวัตถุเฉพาะตัว เช่น บัญชีผู้ใช้ หรือกลุ่ม
- **`-ResolveGUIDs`**: ช่วยแปลงรหัส GUID ของสิทธิ์/วัตถุให้แสดงเป็นชื่อสิทธิ์หรือชื่อกลุ่มผู้ใช้ที่ชัดเจน
- **`Find-InterestingDomainAcl`**: ช่วยสแกนหาเฉพาะสิทธิ์ที่มีนัยสำคัญต่อความปลอดภัย เช่น สิทธิ์ในการเขียนหรือแก้ไขวัตถุ
- **`Get-PathAcl`**: ใช้ตรวจสอบสิทธิ์การเข้าถึงระดับไฟล์ระบบหรือโฟลเดอร์แชร์ เช่น SYSVOL

---

### 2. Active Directory PowerShell Module ([[AD Module]])

การใช้ Provider `AD:` ร่วมกับคำสั่งมาตรฐาน `Get-Acl` ของ PowerShell เพื่อตรวจสอบสิทธิ์การเข้าถึง

```powershell
# ดึงข้อมูลรายการสิทธิ์การเข้าถึง (Access Control Entries) ของวัตถุที่ระบุ
(Get-Acl 'AD:\CN=Administrator,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local').Access
```

_อธิบาย:_ ดึงพร็อพเพอร์ตี้ `.Access` ของวัตถุใน Active Directory เพื่อดูรายการสิทธิ์ แต่คำสั่งมาตรฐานนี้จะไม่ทำการแปลงค่า GUID เป็นชื่อสิทธิ์ให้อัตโนมัติเหมือน PowerView

---
