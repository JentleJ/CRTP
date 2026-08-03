## 1. Basic Enumeration

สิ่งที่เจอแล้วน่าสนใจ:

- **Null session / Anonymous bind ใช้ได้** → ดึงข้อมูล user, group, policy ได้โดยไม่ต้อง auth
- **Password Policy อ่อน** (min length สั้น, ไม่มี lockout threshold) → เปิดทางให้ password spray ได้สบายๆ
- **Kerberos Pre-Auth ปิด (AS-REP Roastable users)** → ดึง hash ไป crack แบบไม่ต้องมี credential
- **Domain/Forest Functional Level เก่า** (เช่น 2003/2008) → มักขาด patch/feature ป้องกันสมัยใหม่
- **User description field มี password/hint** → credential leak ตรงๆ
- **SPN ผูกกับ user account (Kerberoastable)** → ดึง TGS ไป crack offline

---
## 2. Share & File Enumeration

- **Share ที่ Everyone/Authenticated Users เขียนได้** → วาง payload, backdoor script ได้
- **SYSVOL/NETLOGON มี GPP (Group Policy Preferences) เก่า** → มี `Groups.xml`/`cpassword` ที่ decrypt ได้ทันที (MS14-025)
- **ไฟล์ config, script, .kdbx, .xlsx ที่มี credential ฝังอยู่** → cleartext creds
- **Unattend.xml / sysprep.inf หลงเหลือ** → มี local admin password
- **Share ที่เปิดกว้างเกินสิทธิ์จริง (over-permissioned)** → ใช้เป็นจุด lateral movement / data exfiltration

---
## 3. BloodHound & SOAPHound Enumeration

- **Path จาก Owned user → Domain Admins ผ่าน edge สั้นๆ** (เช่น `MemberOf`, `AdminTo`, `CanRDP`, `GenericAll`) → attack path ตรงเป้า
- **Kerberoastable/AS-REP Roastable ที่มี high privilege** → ผล crack แล้วได้สิทธิ์สูงเลย
- **Unconstrained Delegation บนเครื่องที่ไม่ใช่ DC** → ดัก TGT ของ user/DC ที่ล็อกอินเข้ามา
- **DCSync rights (GetChanges/GetChangesAll) ที่ user ทั่วไปถืออยู่** → ดึง NTDS hash ได้โดยไม่ต้องแตะ DC โดยตรง
- **Shortest Path to High Value Targets มีน้อย hop** → ยิ่งสั้นยิ่งเสี่ยง

---
## 4. ACLs Enumeration

- **GenericAll / GenericWrite / WriteDACL / WriteOwner บน user, group, computer object** → เปลี่ยน password, เพิ่มตัวเองเข้า group, หรือ take ownership ได้
- **ForceChangePassword** → รีเซ็ต password user คนอื่นได้ตรงๆ
- **AddMember บน privileged group** → เพิ่มตัวเองเข้า Domain Admins/Enterprise Admins
- **WriteDACL/WriteOwner บน GPO หรือ OU** → แก้ GPO เพื่อ push malicious script/task ทั้ง OU
- **ACL อ่อนบน AdminSDHolder** → กระทบ protected group ระยะยาว (persistence)

---
## 5. GPO & OU Enumeration

- **สิทธิ์แก้ไข GPO ที่ link กับ OU ที่มี privileged user/computer** → inject scheduled task / immediate task เพื่อรันโค้ดบนเครื่อง target
- **GPO ที่ apply local admin ผ่าน Restricted Groups อย่างกว้าง** → เพิ่มช่องทาง lateral movement
- **Delegation สิทธิ์ผิดที่ระดับ OU** (เช่น help desk group แก้ GPO ได้) → privilege escalation ผ่าน misconfigured delegation
- **Login script ที่แก้ไขได้และรันจากเครื่อง privileged user** → credential theft/backdoor

---
## 6. Trusts & Forest Enumeration

- **SID History injection เป็นไปได้ข้าม trust (โดยเฉพาะ external/legacy trust)** → privilege escalation ข้าม forest/domain
- **Trust แบบ bidirectional ที่ไม่ selective auth** → เปิดทาง escalate จาก domain ที่ compromise ไปยัง domain อื่นในความสัมพันธ์
- **Domain/Forest trust ที่ config ไม่ selective authentication + ไม่ SID filtering** → เดินทางข้าม trust ได้ง่าย
- **MSSQL/child domain มี trust relationship กับ parent** → ใช้เป็น pivot point escalate ไป parent domain
- **Krbtgt ของ trust เก่า/ไม่ rotate** → golden ticket ใช้ข้าม trust ได้

---
## 7. User Hunting & Local Admin Enumeration

- **Privileged user (Domain Admin/Server Admin) ล็อกอินอยู่บนเครื่องที่เรามีสิทธิ์เข้าถึง** → dump credential ผ่าน Mimikatz/LSASS ได้ทันที
- **Local Admin ของเราครอบคลุมเครื่องที่มี session privileged user** → lateral movement + credential harvesting
- **RDP/WinRM/PSRemoting เปิดกว้างให้ user ทั่วไปเข้าเครื่องที่มี cached credential ของ admin** → session hijacking
- **Cached credentials ของ Domain Admin บนเครื่อง workstation ทั่วไป** → pass-the-hash/pass-the-ticket ทันที

---
