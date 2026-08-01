1 - [[Basic Enumeration]]
2 - [[Share & File Enumeration]]
3- [[BloodHound & SOAPHound Enumeration]]



จากเนื้อหาในคู่มือการฝึกอบรม เรื่อง **Domain Enumeration** สามารถแบ่งออกเป็น **7 หัวข้อหลัก** ตามขอบเขตการเก็บข้อมูลและการค้นหาช่องทางในระบบ Active Directory ดังนี้ครับ:

1. **การตรวจสอบข้อมูลพื้นฐานของโดเมน (Basic Domain Enumeration)**
    
    - **Domain & Policy**: การดึงข้อมูลรายละเอียดของโดเมน, Domain SID และ นโยบายโดเมน (Domain Policy)
    - **Domain Controllers**: การระบุเครื่อง Domain Controller (DC) ภายในโดเมน
    - **Users & Computers**: การดึงรายชื่อและคุณลักษณะ (Attributes) ของผู้ใช้และเครื่องคอมพิวเตอร์
    - **Groups & Local Groups**: การตรวจสอบกลุ่มผู้ใช้ (Groups), สมาชิกในกลุ่มสำคัญ เช่น Domain Admins รวมทั้งกลุ่มในระดับ Local
    - **Logged-on Users**: การตรวจสอบผู้ใช้ที่กำลังเข้าใช้งานหรือเคยเข้าใช้งานในระบบ
2. **การตรวจสอบทรัพยากรการแชร์ไฟล์ (Shares Enumeration)**
    
    - การค้นหาโฟลเดอร์แชร์ (Share Folders) และไฟล์สำคัญบนโฮสต์ต่างๆ (ใช้คำสั่ง เช่น `Invoke-ShareFinder`, `Invoke-FileFinder`)
    - การระบุเซิร์ฟเวอร์เก็บไฟล์ (File Servers) และการวิเคราะห์สิทธิ์การเข้าถึงไฟล์แชร์ด้วยเครื่องมืออย่าง `PowerHuntShares`
3. **การวิเคราะห์ความสัมพันธ์ด้วย BloodHound และ SOAPHound**
    
    - การเก็บรวบรวมข้อมูลโครงสร้างความสัมพันธ์ใน AD เพื่อหาเส้นทางที่สั้นที่สุดในการยึดสิทธิ์ Domain Admin ผ่าน **BloodHound** (ทั้งเวอร์ชัน Legacy และ CE)
    - การใช้ **SOAPHound** เพื่อเก็บข้อมูลอย่างแนบเนียน (Stealth) ผ่าน Active Directory Web Services (ADWS)
4. **การตรวจสอบสิทธิ์และการควบคุมการเข้าถึง (ACLs - Access Control Lists)**
    
    - การวิเคราะห์สิทธิ์ **DACL** (กำหนดสิทธิ์การใช้งาน) และ **SACL** (การบันทึก Audit) บนวัตถุต่างๆ ใน Active Directory
    - การค้นหาการตั้งค่าสิทธิ์ที่ผิดพลาดหรือน่าสนใจ (Interesting ACEs) ด้วย `Get-DomainObjectAcl` และ `Find-InterestingDomainAcl`
5. **การตรวจสอบนโยบายกลุ่มและหน่วยงานจัดองค์กร (Group Policy / GPO & OU)**
    
    - การตรวจสอบนโยบาย **Group Policy Objects (GPO)** ที่ถูกบังคับใช้กับคอมพิวเตอร์และผู้ใช้
    - การตรวจสอบ **Organizational Units (OUs)** ซึ่งเป็นโครงสร้างการจัดกลุ่มเพื่อมอบหมายการบริหารจัดการ
    - การค้นหาการเชื่อมโยงสิทธิ์กลุ่มท้องถิ่นผ่าน GPO (Restricted Groups / Local Group Mapping)
6. **การตรวจสอบความสัมพันธ์ระหว่างโดเมนและฟอเรสต์ (Trusts & Forest Enumeration)**
    
    - การตรวจสอบทิศทางความเชื่อใจ (**One-way / Two-way Trust**) และคุณสมบัติการส่งผ่าน (**Transitive / Nontransitive**)
    - การตรวจสอบประเภทความสัมพันธ์ เช่น **Parent-Child, Tree-Root, External** และ **Forest Trusts**
    - การสำรวจโครงสร้างฟอเรสต์ (**Forest Mapping**) และการค้นหา **Global Catalog**
7. **การค้นหาเป้าหมายและสิทธิ์ผู้ใช้ (User Hunting & Local Admin)**
    
    - **Find-LocalAdminAccess**: การค้นหาเครื่องในโดเมนที่ผู้ใช้ปัจจุบันมีสิทธิ์เป็น Local Admin
    - **Find-DomainUserLocation**: การระบุพิกัดเครื่องที่มี Session ของผู้ใช้ระดับสูง (เช่น Domain Admin) ล็อกอินอยู่
    - **Invoke-SessionHunter**: การค้นหา Session บนเครื่องระยะไกลเพื่อเตรียมทำ Lateral Movement

🛠️ ต้องการให้ผมสรุปคำสั่ง PowerShell หรือเครื่องมือหลักๆ ที่ใช้ในหัวข้อไหนเป็นพิเศษไหมครับ?