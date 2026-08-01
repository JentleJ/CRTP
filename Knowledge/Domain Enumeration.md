1 - [[Basic Enumeration]]
2 - [[Share & File Enumeration]]
3 - [[BloodHound & SOAPHound Enumeration]]
4 - [[ACLs Enumeration]]
5 - [[GPO & OU Enumeration]]
6 - [[Trusts & Forest Enumeration]]
7 - [[User Hunting & Local Admin Enumeration]]

1. **การตรวจสอบนโยบายกลุ่มและหน่วยงานจัดองค์กร (Group Policy / GPO & OU)**
    
    - การตรวจสอบนโยบาย **Group Policy Objects (GPO)** ที่ถูกบังคับใช้กับคอมพิวเตอร์และผู้ใช้
    - การตรวจสอบ **Organizational Units (OUs)** ซึ่งเป็นโครงสร้างการจัดกลุ่มเพื่อมอบหมายการบริหารจัดการ
    - การค้นหาการเชื่อมโยงสิทธิ์กลุ่มท้องถิ่นผ่าน GPO (Restricted Groups / Local Group Mapping)
2. **การตรวจสอบความสัมพันธ์ระหว่างโดเมนและฟอเรสต์ (Trusts & Forest Enumeration)**
    
    - การตรวจสอบทิศทางความเชื่อใจ (**One-way / Two-way Trust**) และคุณสมบัติการส่งผ่าน (**Transitive / Nontransitive**)
    - การตรวจสอบประเภทความสัมพันธ์ เช่น **Parent-Child, Tree-Root, External** และ **Forest Trusts**
    - การสำรวจโครงสร้างฟอเรสต์ (**Forest Mapping**) และการค้นหา **Global Catalog**
3. **การค้นหาเป้าหมายและสิทธิ์ผู้ใช้ (User Hunting & Local Admin)**
    
    - **Find-LocalAdminAccess**: การค้นหาเครื่องในโดเมนที่ผู้ใช้ปัจจุบันมีสิทธิ์เป็น Local Admin
    - **Find-DomainUserLocation**: การระบุพิกัดเครื่องที่มี Session ของผู้ใช้ระดับสูง (เช่น Domain Admin) ล็อกอินอยู่
    - **Invoke-SessionHunter**: การค้นหา Session บนเครื่องระยะไกลเพื่อเตรียมทำ Lateral Movement

🛠️ ต้องการให้ผมสรุปคำสั่ง PowerShell หรือเครื่องมือหลักๆ ที่ใช้ในหัวข้อไหนเป็นพิเศษไหมครับ?