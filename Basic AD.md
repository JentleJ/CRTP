[[SID]]
[[ACL]]

### 1. การยกระดับสิทธิ์ภายในเครื่องและการใช้ฟีเจอร์ในทางที่ผิด (Local Privilege Escalation & Feature Abuse)

- **AlwaysInstallElevated**: การฉวยโอกาสจากนโยบายที่อนุญาตให้ผู้ใช้ทั่วไปรันไฟล์ MSI ด้วยสิทธิ์ SYSTEM
- **DLL Hijacking**: การแทรกไฟล์ DLL ปลอมเพื่อยกระดับสิทธิ์
- **Misconfigured Services / Unquoted Service Paths**: การโจมตีบริการที่มีการตั้งค่าผิดพลาด หรือพาธของบริการไม่มีการครอบอัญประกาศ
- **Enterprise Feature Abuse**: การใช้ฟีเจอร์ของแอปพลิเคชันองค์กรในทางที่ผิด เช่น การสั่งรันคำสั่งระบบผ่าน **Jenkins**
- **NTLM & Kerberos Relaying**: การส่งต่อข้อมูลการยืนยันตัวตนไปยังบริการอื่น เช่น LDAP หรือ AD CS
- **GPO Abuse / GPOddity**: การโจมตี Group Policy ที่มีการตั้งค่า ACL หลวม ร่วมกับการส่งต่อ NTLM credentials เพื่อแก้ไข Group Policy Container

### 2. การดึงข้อมูลบัญชีผู้ใช้และการเคลื่อนที่ในเครือข่าย (Credential Extraction & Lateral Movement)

- **LSASS Credential Dumping**: การดึงรหัสผ่านหรือ Hash จากหน่วยความจำของกระบวนการ LSASS
- **OverPass-The-Hash (OPTH) / Pass-the-Hash**: การนำ NTLM Hash หรือ AES Key มาใช้สร้าง Token/Ticket เพื่อเข้าถึงเครื่องอื่น
- **DCSync**: การจำลองตัวเองเป็น Domain Controller เพื่อขอข้อมูล Hash ของบัญชีผู้ใช้ (เช่น `krbtgt`)
- **Coercion Attacks (Printer Bug / MS-RPRN, MS-WSP, MS-DFSNM)**: การบังคับให้เครื่องเป้าหมายเชื่อมต่อกลับมาเพื่อดึงหรือขโมย TGT

### 3. การโจมตีระบบ Kerberos (Kerberos Attacks)

- **Kerberoasting**: การขอ TGS Ticket ของบัญชีบริการ (Service Account) เพื่อนำไปถอดรหัสแบบ Offline
- **AS-REP Roasting / Targeted Kerberoasting**: การขอ AS-REP จากบัญชีที่ปิดใช้งาน Kerberos Preauthentication เพื่อนำไปแคร็กรหัสผ่านแบบ Offline
- **Targeted Kerberoasting via Set SPN**: การแอบตั้งค่า SPN ให้กับผู้ใช้เป้าหมาย แล้วทำการ Kerberoast บัญชีนั้น
- **Unconstrained Delegation Abuse**: การฉวยโอกาสจากเครื่องที่เปิดใช้ Unconstrained Delegation เพื่อขโมย TGT ของ Domain Admin
- **Constrained Delegation Abuse (S4U2self / S4U2proxy)**: การใช้ส่วนขยาย S4U ปลอมตัวเป็นผู้ใช้ใดก็ได้เพื่อเข้าถึงบริการที่กำหนด
- **Resource-based Constrained Delegation (RBCD) Abuse**: การแก้ไขค่า `msDS-AllowedToActOnBehalfOfOtherIdentity` บนวัตถุเป้าหมายเพื่อปลอมตัวเป็น Domain Admin เข้าถึงเครื่องนั้น

### 4. การฝังตัวอยู่ในระบบอย่างถาวร (Domain Persistence)

- **Golden Ticket**: การปลอมแปลง TGT โดยใช้ Hash/AES Key ของบัญชี `krbtgt`
- **Silver Ticket**: การปลอมแปลง Service Ticket (TGS) สำหรับบริการเฉพาะเจาะจงโดยใช้ Hash ของบัญชีบริการนั้นๆ
- **Diamond Ticket**: การดึง TGT ที่ถูกต้องจาก DC แล้วนำมาแก้ไขสิทธิ์ก่อนเข้ารหัสกลับด้วย Key ของ `krbtgt`
- **Skeleton Key**: การ Patch กระบวนการ LSASS บน Domain Controller เพื่อสร้าง Master Password สำหรับล็อกอินเป็นผู้ใช้ใดก็ได้
- **DSRM Abuse**: การนำ NTLM Hash ของบัญชี Administrator โหมด DSRM มาใช้ผ่าน Pass-the-Hash เพื่อเข้าถึง DC
- **Custom SSP Injection**: การฉีด DLL ปลอม (`mimilib.dll` / `memssp`) เข้าไปใน LSASS เพื่อบันทึกรหัสผ่านตัวจริงลงดิสก์
- **AdminSDHolder & ACL Rights Abuse**: การแก้ไข ACL ของวัตถุ AdminSDHolder หรือ Root Domain (เช่น สิทธิ์ `FullControl`, `ResetPassword`, `DCSync`) เพื่อสร้าง Backdoor
- **Security Descriptor Backdoors**: การแก้ไขค่า Security Descriptor ของ WMI, PSRemoting หรือ Remote Registry เพื่อเปิดช่องทางเข้าถึงสำหรับผู้ใช้ทั่วไป

### 5. การโจมตีข้าม Domain และ Forest (Cross Trust Attacks)

- **Child to Parent Escalation via Trust Tickets**: การใช้ Trust Key เพื่อสร้าง Inter-realm TGT ข้ามจาก Child Domain ไปยัง Parent Domain
- **Child to Parent via krbtgt / SID History Abuse**: การสร้าง Golden Ticket โดยแนบ SID History ของกลุ่ม Enterprise Admins ข้ามไปยัง Parent Domain

### 6. การโจมตี Active Directory Certificate Services (AD CS)

- **Certificate Theft (THEFT1 – THEFT5)**: การขโมยใบรับรองและ Private Key
- **Certificate Persistence (PERSIST / DPERSIST)**: การใช้ใบรับรองในการฝังตัวถาวร
- **Certificate Template Abuse (ESC1 ถึง ESC16 / EKUwu)**: การฉวยโอกาสจาก Certificate Template ที่ตั้งค่าผิดพลาด เช่น **ESC1** (ระบุ SAN เองได้) และ **ESC3** (ใช้ Certificate Request Agent ขอใบรับรองแทนผู้อื่น) เพื่อยกระดับสิทธิ์เป็น Domain Admin / Enterprise Admin

### 7. การโจมตีผ่าน MSSQL Database Links

- **MSSQL Database Links Abuse**: การค้นหาและสแกนเชนของเซิร์ฟเวอร์ SQL ที่เชื่อมต่อกันเพื่อรันคำสั่ง OS ผ่าน `xp_cmdshell` หรือ `openquery` ข้าม Forest

### 8. การหลบเลี่ยงระบบป้องกัน (Bypassing Defenses & EDR Evasion)

- **PowerShell Execution Policy / Logging / AMSI Bypass**: การหลบเลี่ยงนโยบายการรันสคริปต์ และการข้ามระบบบันทึก Log/AMSI (เช่น การใช้ Invisi-Shell)
- **AV Signature Bypass / Code Obfuscation**: การแก้ไขสคริปต์ หรือใช้เครื่องมืออย่าง DefenderCheck, Codecepticon และ ConfuserEx เพื่อหลบเลี่ยง Windows Defender
- **EDR / MDE Bypass**: การดึงหน่วยความจำ LSASS ด้วยเทคนิคเฉพาะ (เช่น MiniDumpDotNet) การสลับประเภท Query เพื่อทำลาย Detection Chain และการหลบเลี่ยง ASR Rules

💡 สนใจให้เจาะลึกรายละเอียด ขั้นตอน หรือคำสั่งที่ใช้ในท่าโจมตีตัวไหนเป็นพิเศษไหมครับ?