**1. ข้อมูลพื้นฐานโดเมน และ Domain Controller (Domain & DC Enumeration)**

**PowerView**

- `Get-Domain` — แสดงข้อมูลทั่วไปของโดเมนปัจจุบัน
- `Get-Domain -Domain moneycorp.local` — แสดงข้อมูลของโดเมนอื่นที่ระบุ
- `Get-DomainSID` — แสดงค่า Security Identifier (SID) ของโดเมนปัจจุบัน
- `Get-DomainPolicyData` — ดึงข้อมูลนโยบายความปลอดภัย (Domain Policy) ทั้งหมดของโดเมน
- `(Get-DomainPolicyData).systemaccess` — ดึงเฉพาะนโยบายสิทธิ์การเข้าถึงระบบและรหัสผ่าน (System Access)
- `(Get-DomainPolicyData -domain moneycorp.local).systemaccess` — ดึงนโยบาย System Access ของโดเมนอื่น
- `Get-DomainController` — ดึงรายชื่อเครื่อง Domain Controller (DC) ในโดเมนปัจจุบัน
- `Get-DomainController -Domain moneycorp.local` — ดึงรายชื่อ DC ของโดเมนอื่นที่ระบุ

**ActiveDirectory Module**

- `Get-ADDomain` — แสดงข้อมูลทั่วไปของโดเมนปัจจุบัน
- `Get-ADDomain -Identity moneycorp.local` — แสดงข้อมูลของโดเมนอื่นที่ระบุ
- `(Get-ADDomain).DomainSID` — แสดงค่า SID ของโดเมนปัจจุบัน
- `Get-ADDomainController` — ค้นหาและแสดงเครื่อง DC ในโดเมนปัจจุบัน
- `Get-ADDomainController -DomainName moneycorp.local -Discover` — ค้นหาเครื่อง DC ของโดเมนอื่น

---

**2. ข้อมูลผู้ใช้ และคอมพิวเตอร์ (Users & Computers Enumeration)**

**PowerView**

- `Get-DomainUser` — แสดงรายการบัญชีผู้ใช้ทั้งหมดในโดเมน
- `Get-DomainUser -Identity student1` — ดึงข้อมูลเฉพาะของผู้ใช้ที่ระบุ
- `Get-DomainUser -Identity student1 -Properties *` — แสดงคุณลักษณะ (Attributes) ทั้งหมดของผู้ใช้
- `Get-DomainUser -Properties samaccountname,logonCount` — เลือกแสดงเฉพาะ Attribute ที่ต้องการ
- `Get-DomainUser -LDAPFilter "Description=*built*"` — ค้นหาผู้ใช้โดยกรองข้อความใน Attribute ด้วย LDAP Filter
- `Get-DomainComputer | select Name` — แสดงรายชื่อเครื่องคอมพิวเตอร์ทั้งหมดในโดเมน
- `Get-DomainComputer -OperatingSystem "*Server 2022*"` — กรองรายชื่อเครื่องคอมพิวเตอร์ตามระบบปฏิบัติการ
- `Get-DomainComputer -Ping` — ตรวจสอบสถานะการเชื่อมต่อ (Ping) ของเครื่องคอมพิวเตอร์ในโดเมน

**ActiveDirectory Module**

- `Get-ADUser -Filter * -Properties *` — ดึงรายชื่อและ Attributes ทั้งหมดของผู้ใช้ในโดเมน
- `Get-ADUser -Identity student1 -Properties *` — ดึงข้อมูลผู้ใช้เฉพาะรายพร้อมทุก Attribute
- `Get-ADUser -Filter * -Properties * | select -First 1 | Get-Member -MemberType *Property | select Name` — แสดงรายชื่อ Attributes ทั้งหมดที่มีในวัตถุผู้ใช้
- `Get-ADUser -Filter * -Properties * | select name,logoncount,@{expression={[datetime]::fromFileTime($_.pwdlastset)}}` — แสดงข้อมูลผู้ใช้พร้อมแปลงเวลาตั้งรหัสผ่านล่าสุดให้อ่านง่าย
- `Get-ADUser -Filter 'Description -like "*built*"' -Properties Description | select name,Description` — ค้นหาผู้ใช้ที่มีข้อความเฉพาะใน Description
- `Get-ADComputer -Filter * | select Name` — แสดงรายชื่อเครื่องคอมพิวเตอร์ในโดเมน
- `Get-ADComputer -Filter * -Properties *` — แสดงรายละเอียดและ Attributes ทั้งหมดของคอมพิวเตอร์
- `Get-ADComputer -Filter 'OperatingSystem -like "*Server 2022*"' -Properties OperatingSystem | select Name,OperatingSystem` — กรองคอมพิวเตอร์ตามระบบปฏิบัติการ
- `Get-ADComputer -Filter * -Properties DNSHostName | %{Test-Connection -Count 1 -ComputerName $_.DNSHostName}` — ทดสอบการเชื่อมต่อ (Ping) ไปยังคอมพิวเตอร์ทุกเครื่อง

---

**3. กลุ่มสิทธิ์ และสมาชิก (Groups & Members Enumeration)**

**PowerView**

- `Get-DomainGroup | select Name` — แสดงรายชื่อกลุ่มสิทธิ์ทั้งหมดในโดเมน
- `Get-DomainGroup -Domain <targetdomain>` — แสดงรายชื่อกลุ่มสิทธิ์ในโดเมนอื่น
- `Get-DomainGroup *admin*` — ค้นหากลุ่มที่มีคำว่า "admin" ในชื่อ
- `Get-DomainGroupMember -Identity "Domain Admins" -Recurse` — แสดงสมาชิกทั้งหมดในกลุ่ม Domain Admins แบบแตกกลุ่มย่อย (Recursive)
- `Get-DomainGroup -UserName "student1"` — ตรวจสอบว่าผู้ใช้ที่ระบุเป็นสมาชิกของกลุ่มใดบ้าง
- `Get-NetLocalGroup -ComputerName dcorp-dc` — แสดงรายการกลุ่ม Local ทั้งหมดบนเครื่องปลายทาง (ต้องใช้สิทธิ์ Admin บนเครื่องที่ไม่ใช่ DC)
- `Get-NetLocalGroupMember -ComputerName dcorp-dc -GroupName Administrators` — แสดงสมาชิกของกลุ่ม Local Administrators บนเครื่องปลายทาง

**ActiveDirectory Module**

- `Get-ADGroup -Filter * | select Name` — แสดงรายการกลุ่มทั้งหมดในโดเมน
- `Get-ADGroup -Filter * -Properties *` — แสดงรายละเอียดและ Attributes ทั้งหมดของกลุ่ม
- `Get-ADGroup -Filter 'Name -like "*admin*"' | select Name` — ค้นหากลุ่มตามคีย์เวิร์ดในชื่อ
- `Get-ADGroupMember -Identity "Domain Admins" -Recursive` — แสดงสมาชิกทั้งหมดในกลุ่ม Domain Admins รวมกลุ่มย่อย
- `Get-ADPrincipalGroupMembership -Identity student1` — แสดงกลุ่มทั้งหมดที่ผู้ใช้สังกัดอยู่

---

**4. ไฟล์แชร์ เซสชัน และ SMB (Shares, Sessions & File Enumeration)**

**PowerView**

- `Get-NetLoggedon -ComputerName dcorp-adminsrv` — ตรวจสอบผู้ใช้ที่มีเซสชันใช้งานอยู่บนเครื่องปลายทาง (ต้องใช้สิทธิ์ Local Admin)
- `Get-LoggedonLocal -ComputerName dcorp-adminsrv` — ตรวจสอบผู้ใช้ที่ Logged on ฝั่ง Local ผ่าน Remote Registry Service
- `Get-LastLoggedOn -ComputerName dcorp-adminsrv` — แสดงผู้ใช้คนล่าสุดที่ใช้งานเครื่อง (ต้องใช้สิทธิ์ Admin และ Remote Registry)
- `Invoke-ShareFinder -Verbose` — ค้นหาโฟลเดอร์แชร์ (SMB Shares) บนเครื่องคอมพิวเตอร์ในโดเมน
- `Invoke-FileFinder -Verbose` — ค้นหาไฟล์ที่มีข้อมูลสำคัญหรือไวต่อความปลอดภัยบนคอมพิวเตอร์ในโดเมน
- `Get-NetFileServer` — ดึงรายชื่อเซิร์ฟเวอร์ที่ทำหน้าที่เป็น File Server

**PowerHuntShares**

- `Invoke-HuntSMBShares -NoPing -OutputDirectory C:\AD\Tools -HostList C:\AD\Tools\servers.txt` — สแกนหา SMB Shares, ตรวจสอบ ACLs และประเมินความเสี่ยงพร้อมสร้างรายงาน HTML

---

**5. สิทธิ์การเข้าถึง (ACLs & ACEs Enumeration)**

**PowerView**

- `Get-DomainObjectAcl -SamAccountName student1 -ResolveGUIDs` — แสดงรายการ ACLs/ACEs ที่ผูกอยู่กับวัตถุ พร้อมแปลง GUID เป็นชื่อที่อ่านเข้าใจได้
- `Get-DomainObjectAcl -SearchBase "LDAP://CN=Domain Admins,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local" -ResolveGUIDs -Verbose` — ค้นหา ACLs โดยกำหนดตำแหน่ง Distinguished Name (DN)
- `Find-InterestingDomainAcl -ResolveGUIDs` — ค้นหา ACEs ที่น่าสนใจหรือสิทธิ์ที่ผิดปกติ/สูงเกินจำเป็นในโดเมน
- `Get-PathAcl -Path "\\dcorp-dc.dollarcorp.moneycorp.local\sysvol"` — ตรวจสอบสิทธิ์ ACLs ของไฟล์หรือโฟลเดอร์แชร์ตาม Path

**ActiveDirectory Module**

- `(Get-Acl 'AD:\CN=Administrator,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local').Access` — แสดงสิทธิ์การเข้าถึง (Access Control) ของวัตถุใน AD

---

**6. นโยบายกลุ่ม และหน่วยจัดโครงสร้าง (GPO & OU Enumeration)**

**PowerView**

- `Get-DomainGPO` — แสดงรายการ Group Policy Objects (GPO) ทั้งหมดในโดเมน
- `Get-DomainGPO -ComputerIdentity dcorp-student1` — แสดง GPO ที่ถูกบังคับใช้กับคอมพิวเตอร์ที่ระบุ
- `Get-DomainGPOLocalGroup` — ค้นหา GPO ที่มีการตั้งค่ากลุ่ม Local เช่น Restricted Groups หรือ groups.xml
- `Get-DomainGPOComputerLocalGroupMapping -ComputerIdentity dcorp-student1` — แมปสิทธิ์ผู้ใช้ในกลุ่ม Local บนเครื่องเป้าหมายที่ได้จาก GPO
- `Get-DomainGPOUserLocalGroupMapping -Identity student1 -Verbose` — ค้นหาเครื่องคอมพิวเตอร์ที่ผู้ใช้ได้รับสิทธิ์ Local Admin/Group ผ่าน GPO
- `Get-DomainOU` — แสดงรายชื่อ Organizational Units (OUs) ทั้งหมดในโดเมน
- `Get-DomainGPO -Identity "{0D1CC23D-1F20-4EEE-AF64-D99597AE2A6E}"` — แสดงรายละเอียด GPO เฉพาะตัวตามค่า GUID

**ActiveDirectory Module**

- `Get-ADOrganizationalUnit -Filter * -Properties *` — แสดงรายชื่อและรายละเอียดของ OUs ทั้งหมด

---

**7. ความสัมพันธ์ Trust และ Forest (Trusts & Forest Mapping)**

**PowerView**

- `Get-DomainTrust` — แสดงรายการ Domain Trusts ทั้งหมดของโดเมนปัจจุบัน
- `Get-DomainTrust -Domain us.dollarcorp.moneycorp.local` — ตรวจสอบ Domain Trust ของโดเมนเป้าหมาย
- `Get-Forest` — แสดงรายละเอียดโครงสร้างของ Forest ปัจจุบัน
- `Get-Forest -Forest eurocorp.local` — แสดงรายละเอียดของ Forest อื่น
- `Get-ForestDomain` — แสดงรายชื่อโดเมนทั้งหมดภายใน Forest ปัจจุบัน
- `Get-ForestDomain -Forest eurocorp.local` — แสดงรายชื่อโดเมนทั้งหมดใน Forest อื่น
- `Get-ForestGlobalCatalog` — แสดงรายชื่อเซิร์ฟเวอร์ที่เป็น Global Catalog ของ Forest ปัจจุบัน
- `Get-ForestGlobalCatalog -Forest eurocorp.local` — แสดง Global Catalog ของ Forest อื่น
- `Get-ForestTrust` — แสดงรายการ Forest Trusts
- `Get-ForestTrust -Forest eurocorp.local` — แสดง Forest Trusts ของ Forest อื่น

**ActiveDirectory Module**

- `Get-ADTrust` — แสดงรายการ Domain Trusts ของโดเมนปัจจุบัน
- `Get-ADTrust -Identity us.dollarcorp.moneycorp.local` — แสดง Domain Trust ของโดเมนเป้าหมาย
- `Get-ADForest` — แสดงรายละเอียดของ Forest ปัจจุบัน
- `Get-ADForest -Identity eurocorp.local` — แสดงรายละเอียดของ Forest อื่น
- `(Get-ADForest).Domains` — ดึงรายชื่อโดเมนทั้งหมดใน Forest
- `Get-ADForest | select -ExpandProperty GlobalCatalogs` — แสดงรายชื่อ Global Catalog ทั้งหมด
- `Get-ADTrust -Filter 'msDS-TrustForestTrustInfo -ne "$null"'` — กรองแสดงเฉพาะรายการ Forest Trusts

---

**8. การค้นหาสิทธิ์ Local Admin และเซสชันระดับสูง (Local Admin & User Hunting)**

**PowerView**

- `Find-LocalAdminAccess -Verbose` — ค้นหาเครื่องคอมพิวเตอร์ทั้งหมดในโดเมนที่บัญชีปัจจุบันมีสิทธิ์ Local Admin
- `Find-DomainUserLocation -Verbose` — ค้นหาเครื่องคอมพิวเตอร์ที่มีเซสชันของผู้ใช้กลุ่ม Domain Admins เกาะอยู่
- `Find-DomainUserLocation -UserGroupIdentity "RDPUsers"` — ค้นหาเซสชันของผู้ใช้ในกลุ่มเฉพาะที่กำหนด
- `Find-DomainUserLocation -CheckAccess` — ค้นหาเครื่องที่มีเซสชัน Domain Admin และบัญชีปัจจุบันมีสิทธิ์ Admin บนเครื่องนั้น
- `Find-DomainUserLocation -Stealth` — ค้นหาเซสชัน Domain Admin โดยเจาะจงสแกนเฉพาะ File Servers เพื่อหลบหลีกการตรวจจับ

**Invoke-SessionHunter**

- `Invoke-SessionHunter -FailSafe` — ค้นหาเซสชันผู้ใช้บนเครื่อง Remote ผ่าน Remote Registry (HKEY_USERS) โดยไม่ต้องใช้สิทธิ์ Admin
- `Invoke-SessionHunter -NoPortScan -Targets C:\AD\Tools\servers.txt` — ค้นหาเซสชันแบบเน้น OPSEC โดยระบุเครื่องเป้าหมายเพื่อเลี่ยงการสแกนพอร์ต

---

**9. เครื่องมือเก็บรวบรวมข้อมูลพิเศษ (BloodHound & SOAPHound Collectors)**

**SharpHound / Loader.exe**

- `C:\AD\Tools\Loader.exe -Path C:\AD\Tools\Sharphound\SharpHound.exe -args --collectionmethods All` — เก็บรวบรวมข้อมูล AD ทั้งหมดเพื่อนำไปวิเคราะห์เส้นทางสิทธิ์ใน BloodHound
- `C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SharpHound\SharpHound.exe -args --collectionmethods Group,GPOLocalGroup,Session,Trusts,ACL,Container,ObjectProps,SPNTargets,CertServices --excludedcs` — เก็บรวบรวมข้อมูลแบบหลบหลีก (Stealth) โดยละเว้นการสแกนเสียงดัง และไม่ดึงข้อมูลจาก DC

**SOAPHound**

- `SOAPHound.exe --buildcache -c C:\AD\Tools\cache.txt` — สร้างไฟล์ Cache ข้อมูลวัตถุพื้นฐานผ่าน Active Directory Web Services (ADWS Port 9389)
- `SOAPHound.exe -c C:\AD\Tools\cache.txt --bhdump -o C:\AD\Tools\bloodhound-output --nolaps` — สกัดข้อมูลวัตถุในฟอร์แมตที่รองรับ BloodHound โดยใช้สืบค้น LDAP น้อยลงเพื่อหลบหลีกการตรวจจับ