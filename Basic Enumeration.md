[[PowerView]]
#### 🌐 ข้อมูลโดเมนและนโยบาย (Domain & Policy)

```
# ดึงข้อมูลโดเมนปัจจุบัน
Get-Domain

# ดึงข้อมูลของโดเมนอื่นที่ระบุ
Get-Domain -Domain moneycorp.local

# ดึงค่า Domain SID ของโดเมนปัจจุบัน
Get-DomainSID

# ดึงข้อมูล Domain Policy (รวมถึงนโยบายรหัสผ่าน)
Get-DomainPolicyData
(Get-DomainPolicyData).systemaccess
```

_อธิบาย:_ ใช้ในการหาข้อมูลพื้นฐาน ระดับความปลอดภัย รหัส SID และนโยบายรหัสผ่านของระบบ

#### 🖥️ เครื่อง Domain Controller (DC)

```
# ค้นหาเครื่อง Domain Controller ในโดเมนปัจจุบัน
Get-DomainController

# ค้นหา Domain Controller ของโดเมนอื่น
Get-DomainController -Domain moneycorp.local
```

_อธิบาย:_ ระบุไอพีหรือชื่อเครื่องเซิร์ฟเวอร์หลักที่ทำหน้าที่เป็น Domain Controller

#### 👤 ผู้ใช้และคอมพิวเตอร์ (Users & Computers)

```
# ดึงรายชื่อผู้ใช้ทั้งหมดในโดเมน
Get-DomainUser

# ดูรายละเอียดทั้งหมดของผู้ใช้เฉพาะราย
Get-DomainUser -Identity student1 -Properties *

# เลือกดูเฉพาะ Attribute ที่สนใจ (เช่น samaccountname, logonCount)
Get-DomainUser -Properties samaccountname,logonCount

# ค้นหาผู้ใช้จากข้อความใน Attribute (เช่น ค้นหาคำว่า "built" ใน Description)
Get-DomainUser -LDAPFilter "Description=*built*" | Select name,Description

# ดึงรายชื่อเครื่องคอมพิวเตอร์ทั้งหมดในโดเมน
Get-DomainComputer | select Name

# กรองเครื่องคอมพิวเตอร์ตามระบบปฏิบัติการ (Operating System)
Get-DomainComputer -OperatingSystem "*Server 2022*"

# ตรวจสอบการตอบรับ (Ping) ของเครื่องคอมพิวเตอร์ทั้งหมด
Get-DomainComputer -Ping
```

_อธิบาย:_ ใช้รวบรวมรายชื่อ บัญชีผู้ใช้ที่มีอยู่ ระบบปฏิบัติการของเครื่องลูกข่าย และตรวจสอบเครื่องที่เปิดใช้งานอยู่

#### 👥 กลุ่มและสมาชิก (Groups & Members)

```
# ดึงรายชื่อกลุ่มทั้งหมดในโดเมน
Get-DomainGroup | select Name

# ค้นหากลุ่มที่มีคำว่า "admin" อยู่ในชื่อ
Get-DomainGroup *admin*

# ดูรายชื่อสมาชิกในกลุ่ม Domain Admins (รวมถึงสมาชิกแบบซ้อน / Recurse)
Get-DomainGroupMember -Identity "Domain Admins" -Recurse

# ตรวจสอบว่าผู้ใช้ที่ระบุเป็นสมาชิกของกลุ่มใดบ้าง
Get-DomainGroup -UserName "student1"
```

_อธิบาย:_ สำรวจโครงสร้างสิทธิ์ กลุ่มผู้ใช้ และหาผู้ใช้ที่มีสิทธิ์ระดับสูงอย่าง Domain Admin

#### 💻 กลุ่มท้องถิ่นและผู้เข้าใช้งาน (Local Groups & Logged-on Users)

```
# ดูรายชื่อ Local Group บนเครื่องเป้าหมาย (ต้องใช้สิทธิ์ Admin บนเครื่องปลายทาง)
Get-NetLocalGroup -ComputerName dcorp-dc

# ดูสมาชิกในกลุ่ม Local Administrators บนเครื่องเป้าหมาย
Get-NetLocalGroupMember -ComputerName dcorp-dc -GroupName Administrators

# ดูผู้ใช้ที่กำลังล็อกอินและมี Session ค้างอยู่บนเครื่องปลายทาง
Get-NetLoggedon -ComputerName dcorp-adminsrv

# ดูผู้ใช้ที่ล็อกอินแบบ Local บนเครื่องปลายทาง (อาศัยบริการ Remote Registry)
Get-LoggedonLocal -ComputerName dcorp-adminsrv

# ตรวจสอบผู้ใช้ที่เคยล็อกอินเป็นคนล่าสุด
Get-LastLoggedOn -ComputerName dcorp-adminsrv
```

_อธิบาย:_ สำรวจการบริหารจัดการสิทธิ์ระดับเครื่อง (Local Admin) และติดตามตำแหน่งการใช้งานของผู้ใช้เป้าหมาย

---

### 2. Active Directory PowerShell Module (AD Module)

โมดูลทางการจาก Microsoft ซึ่งได้รับการลงนามดิจิทัล (MS Signed) สามารถใช้งานได้แม้ระบบจะเปิด Constrained Language Mode (CLM)

**การโหลดใช้งาน:**

```
Import-Module C:\AD\Tools\ADModule-master\Microsoft.ActiveDirectory.Management.dll
Import-Module C:\AD\Tools\ADModule-master\ActiveDirectory\ActiveDirectory.psd1
```

_(นำเข้า DLL และไฟล์ PSD1 ของ AD Module)_

#### 🌐 ข้อมูลโดเมนและ Domain Controller

```
# ดึงข้อมูลโดเมนปัจจุบัน
Get-ADDomain

# ดึงข้อมูลโดเมนอื่นที่ระบุ
Get-ADDomain -Identity moneycorp.local

# ดึงค่า Domain SID
(Get-ADDomain).DomainSID

# ค้นหา Domain Controller ของโดเมนปัจจุบัน
Get-ADDomainController

# ค้นหา Domain Controller ของโดเมนอื่น
Get-ADDomainController -DomainName moneycorp.local -Discover
```

_อธิบาย:_ คำสั่งมาตรฐานของระบบ Windows สำหรับดึงข้อมูลโดเมนและเซิร์ฟเวอร์ควบคุม

#### 👤 ผู้ใช้และคอมพิวเตอร์ (Users & Computers)

```
# ดึงรายชื่อผู้ใช้ทั้งหมดพร้อม Attribute ทั้งหมด
Get-ADUser -Filter * -Properties *

# ดูรายละเอียดของผู้ใช้เฉพาะราย
Get-ADUser -Identity student1 -Properties *

# ค้นหาผู้ใช้จากคำอธิบาย (Description)
Get-ADUser -Filter 'Description -like "*built*"' -Properties Description | select name,Description

# ดึงรายชื่อคอมพิวเตอร์ทั้งหมด
Get-ADComputer -Filter * | select Name

# กรองคอมพิวเตอร์ตามระบบปฏิบัติการ
Get-ADComputer -Filter 'OperatingSystem -like "*Server 2022*"' -Properties OperatingSystem | select Name,OperatingSystem

# ตรวจสอบการเชื่อมต่อเครือข่ายไปยังคอมพิวเตอร์ในโดเมน
Get-ADComputer -Filter * -Properties DNSHostName | %{Test-Connection -Count 1 -ComputerName $_.DNSHostName}
```

_อธิบาย:_ การสอบถามข้อมูลวัตถุผู้ใช้และคอมพิวเตอร์ผ่าน Commandlet มาตรฐานของ Microsoft

#### 👥 กลุ่มและสมาชิก (Groups & Members)

```
# ดึงรายชื่อกลุ่มทั้งหมด
Get-ADGroup -Filter * | select Name

# ค้นหากลุ่มที่มีคำว่า "admin"
Get-ADGroup -Filter 'Name -like "*admin*"' | select Name

# ดูสมาชิกในกลุ่ม Domain Admins (แบบ Recursive)
Get-ADGroupMember -Identity "Domain Admins" -Recursive

# ตรวจสอบสิทธิ์กลุ่มของผู้ใช้ที่ระบุ
Get-ADPrincipalGroupMembership -Identity student1
```

_อธิบาย:_ ใช้ตรวจสอบโครงสร้างสิทธิ์กลุ่มบัญชีผู้ใช้ด้วย AD Module

---

💡 สนใจให้ผมสกัดชุดคำสั่งในหัวข้อถัดไป เช่น **Shares Enumeration** หรือ **ACLs Analysis** ต่อเติมเลยไหมครับ?