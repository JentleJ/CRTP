
### 1. [[PowerView]] 
#### 📜 การตรวจสอบ Group Policy Objects (GPOs)

```powershell
# ดึงรายชื่อ GPO ทั้งหมดในโดเมนปัจจุบัน
Get-DomainGPO

# ดึง GPO ที่มีผลบังคับใช้กับคอมพิวเตอร์ที่ระบุ
Get-DomainGPO -ComputerIdentity dcorp-student1

# ดึงข้อมูล GPO เฉพาะตาม GUID (ที่ได้มาจาก attribute gplink ของ OU)
Get-DomainGPO -Identity "{0D1CC23D-1F20-4EEE-AF64-D99597AE2A6E}"
```

_อธิบาย:_
- **`Get-DomainGPO`**: ใช้ตรวจสอบนโยบายกลุ่มทั้งหมดที่ถูกตั้งค่าไว้ในโดเมน
- สามารถตรวจสอบเจาะจงเฉพาะเครื่อง หรือระบุ GUID เพื่อดูการตั้งค่า GPO ที่ผูกไว้กับ OU ได้

#### 🔗 การสแกนสิทธิ์กลุ่มท้องถิ่นจาก GPO (Restricted Groups & Mappings)

```powershell
# ค้นหา GPO ที่มีการกำหนดสิทธิ์ Restricted Groups หรือไฟล์ groups.xml
Get-DomainGPOLocalGroup

# ค้นหารายชื่อผู้ใช้ที่ถูกใส่ไว้ในกลุ่ม Local Group บนเครื่องเป้าหมายผ่าน GPO
Get-DomainGPOComputerLocalGroupMapping -ComputerIdentity dcorp-student1

# ค้นหาเครื่องคอมพิวเตอร์ทั้งหมดที่ผู้ใช้ที่ระบุได้สิทธิ์เป็นสมาชิกกลุ่มท้องถิ่นผ่าน GPO
Get-DomainGPOUserLocalGroupMapping -Identity student1 -Verbose
```
_อธิบาย:_
- **`Get-DomainGPOLocalGroup`**: หา GPO ที่มีการดันสิทธิ์กลุ่ม Local Administrators หรือกลุ่มสำคัญลงเครื่องลูกข่าย
- **`Get-DomainGPOComputerLocalGroupMapping` / `Get-DomainGPOUserLocalGroupMapping`**: ช่วยทำแผนผังว่าผู้ใช้รายใดได้สิทธิ์ Local Admin บนเครื่องใดบ้างผ่านนโยบาย GPO

#### 🏛️ การตรวจสอบ Organizational Units (OUs)

```powershell
# ดึงรายชื่อ OUs ทั้งหมดในโดเมน
Get-DomainOU
```

_อธิบาย:_
- ใช้ดึงโครงสร้างหน่วยงานจัดองค์กร (OU) ทั้งหมด เพื่อนำไปตรวจสอบต่อว่าแต่ละ OU มีเครื่องคอมพิวเตอร์ใดบ้าง และผูกกับ GPO ตัวไหนไว้ผ่าน attribute `gplink`

---

### 2. Active Directory PowerShell Module ([[AD Module]])

การดึงข้อมูล OU โดยใช้ Commandlet มาตรฐานของ Microsoft

```
# ดึงรายชื่อ Organizational Units (OUs) ทั้งหมดพร้อมรายละเอียดพร็อพเพอร์ตี้
Get-ADOrganizationalUnit -Filter * -Properties *
```

_อธิบาย:_ ใช้ค้นหาและแสดงรายละเอียดโครงสร้าง OU ทั้งหมดในระบบผ่าน AD Module

---

💡 พร้อมไปต่อหัวข้อที่ 6 **การตรวจสอบความสัมพันธ์ระหว่างโดเมนและฟอเรสต์ (Trusts & Forest Enumeration)** เลยไหมครับ?