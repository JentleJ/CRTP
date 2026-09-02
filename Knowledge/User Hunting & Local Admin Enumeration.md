### 1. [[PowerView]]

#### 🔑 การค้นหาสิทธิ์ Local Admin (Local Admin Access Hunting)

Find-PSRemotingLocalAdminAccess.ps1
```powershell
# ค้นหาเครื่องคอมพิวเตอร์ทั้งหมดในโดเมนที่ผู้ใช้ปัจจุบันมีสิทธิ์ Local Admin
Find-LocalAdminAccess -Verbose
```

_อธิบาย:_
- **`Find-LocalAdminAccess`**: คำสั่งจะดึงรายชื่อเครื่องจาก DC (`Get-NetComputer`) แล้วใช้ `Invoke-CheckLocalAdminAccess` แบบ Multi-threaded ตรวจสอบสิทธิ์ Local Admin บนแต่ละเครื่อง
- _ทางเลือกอื่นกรณี พอร์ต RPC/SMB ถูกบล็อก:_ สามารถใช้สคริปต์สแกนผ่านโปรโตคอลอื่นได้ เช่น `Find-WMILocalAdminAccess.ps1` (WMI) หรือ `Find-PSRemotingLocalAdminAccess.ps1` (PSRemoting)

#### 🎯 การค้นหาตำแหน่งล็อกอินของผู้ใช้เป้าหมาย (User Location Hunting)

```powershell
# ค้นหาเครื่องที่มี Session ล็อกอินของผู้ใช้กลุ่ม Domain Admin (ค่าเริ่มต้น)
Find-DomainUserLocation -Verbose

# ค้นหาเครื่องที่มี Session ล็อกอินของผู้ใช้หรือกลุ่มเฉพาะ (เช่น กลุ่ม RDPUsers)
Find-DomainUserLocation -UserGroupIdentity "RDPUsers"

# ค้นหาเครื่องที่มี Session ของ Domain Admin และผู้ใช้ปัจจุบันมีสิทธิ์เป็น Local Admin บนเครื่องนั้นด้วย
Find-DomainUserLocation -CheckAccess

# ค้นหา Session บนเครื่องที่เป็น File Servers หรือ Distributed File Servers (Stealth Mode)
Find-DomainUserLocation -Stealth
```

_อธิบาย:_
- **`Find-DomainUserLocation`**: สอบถามสมาชิกในกลุ่มเป้าหมาย ดึงรายชื่อคอมพิวเตอร์ แล้วตรวจสอบ Session หรือ Logged-on users บนแต่ละเครื่องผ่าน `Get-NetSession` / `Get-NetLoggedon`
- **`-CheckAccess`**: กรองเฉพาะเครื่องเป้าหมายที่พร้อมทำ Lateral Movement ต่อได้ทันที (มีทั้ง Session ของ Admin และเรามีสิทธิ์ Local Admin)
- **`-Stealth`**: เน้นสแกนเฉพาะเครื่องเซิร์ฟเวอร์เก็บไฟล์เพื่อลดจำนวน Traffic สแกน
- _(หมายเหตุ: บน Windows Server 2019 ขึ้นไป การใช้ `Get-NetSession` จะต้องอาศัยสิทธิ์ Local Admin บนเครื่องปลายทาง)_

---

### 2. [[Invoke-SessionHunter]]

สคริปต์สำหรับค้นหา Session บนเครื่องระยะไกลอย่างแนบเนียน โดยไม่ต้องอาศัยสิทธิ์ Administrative Access บนเครื่องปลายทาง

```powershell
# ดึงข้อมูล Session บนเครื่องระยะไกลโดยไม่อาศัยสิทธิ์ Local Admin (อ่านจาก HKEY_USERS hive ผ่าน Remote Registry)
Invoke-SessionHunter -FailSafe

# รันแบบ OPSEC Friendly โดยระบุไฟล์รายชื่อเครื่องเป้าหมาย และข้ามการทำ Port Scan
Invoke-SessionHunter -NoPortScan -Targets C:\AD\Tools\servers.txt
```

_อธิบาย:_
- **`Invoke-SessionHunter`**: ตรวจสอบ Session โดยอาศัยบริการ Remote Registry เพื่ออ่าน Registry Hive (`HKEY_USERS`) ทำให้ไม่ต้องใช้สิทธิ์ Admin บนเครื่องปลายทาง
- **`-NoPortScan -Targets`**: ช่วยลดการเชื่อมต่อแบบหว่านไปยังทุกเครื่องในระบบ เพื่อหลีกเลี่ยงการถูกตรวจจับจากระบบเฝ้าระวัง

---
