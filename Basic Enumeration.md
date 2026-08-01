#### **PowerView**

- แสดงข้อมูลทั่วไปของโดเมนปัจจุบัน:
    ```
    Get-Domain
    ```
    
- แสดงข้อมูลของโดเมนอื่นที่ระบุ:
    
    ```
    Get-Domain -Domain moneycorp.local
    ```
    
- แสดงค่า Security Identifier (SID) ของโดเมนปัจจุบัน:
    
    ```
    Get-DomainSID
    ```
    
- ดึงข้อมูลนโยบายความปลอดภัย (Domain Policy) ทั้งหมดของโดเมน:
    
    ```
    Get-DomainPolicyData
    ```
    
- ดึงเฉพาะนโยบายสิทธิ์การเข้าถึงระบบและรหัสผ่าน (System Access):
    
    ```
    (Get-DomainPolicyData).systemaccess
    ```
    
- ดึงนโยบาย System Access ของโดเมนอื่น:
    
    ```
    (Get-DomainPolicyData -domain moneycorp.local).systemaccess
    ```
    
- ดึงรายชื่อเครื่อง Domain Controller (DC) ในโดเมนปัจจุบัน:
    
    ```
    Get-DomainController
    ```
    
- ดึงรายชื่อ DC ของโดเมนอื่นที่ระบุ:
    
    ```
    Get-DomainController -Domain moneycorp.local
    ```
    

#### **ActiveDirectory Module**

- แสดงข้อมูลทั่วไปของโดเมนปัจจุบัน:
    
    ```
    Get-ADDomain
    ```
    
- แสดงข้อมูลของโดเมนอื่นที่ระบุ:
    
    ```
    Get-ADDomain -Identity moneycorp.local
    ```
    
- แสดงค่า SID ของโดเมนปัจจุบัน:
    
    ```
    (Get-ADDomain).DomainSID
    ```
    
- ค้นหาและแสดงเครื่อง DC ในโดเมนปัจจุบัน:
    
    ```
    Get-ADDomainController
    ```
    
- ค้นหาเครื่อง DC ของโดเมนอื่น:
    
    ```
    Get-ADDomainController -DomainName moneycorp.local -Discover
    ```
    

---

### **2. ข้อมูลผู้ใช้ และคอมพิวเตอร์ (Users & Computers Enumeration)**

#### **PowerView**

- แสดงรายการบัญชีผู้ใช้ทั้งหมดในโดเมน:
    
    ```
    Get-DomainUser
    ```
    
- ดึงข้อมูลเฉพาะของผู้ใช้ที่ระบุ:
    
    ```
    Get-DomainUser -Identity student1
    ```
    
- แสดงคุณลักษณะ (Attributes) ทั้งหมดของผู้ใช้:
    
    ```
    Get-DomainUser -Identity student1 -Properties *
    ```
    
- เลือกแสดงเฉพาะ Attribute ที่ต้องการ:
    
    ```
    Get-DomainUser -Properties samaccountname,logonCount
    ```
    
- ค้นหาผู้ใช้โดยกรองข้อความใน Attribute ด้วย LDAP Filter:
    
    ```
    Get-DomainUser -LDAPFilter "Description=*built*" | Select name,Description
    ```
    
- แสดงรายชื่อเครื่องคอมพิวเตอร์ทั้งหมดในโดเมน:
    
    ```
    Get-DomainComputer | select Name
    ```
    
- กรองรายชื่อเครื่องคอมพิวเตอร์ตามระบบปฏิบัติการ:
    
    ```
    Get-DomainComputer -OperatingSystem "*Server 2022*"
    ```
    
- ตรวจสอบสถานะการเชื่อมต่อ (Ping) ของเครื่องคอมพิวเตอร์ในโดเมน:
    
    ```
    Get-DomainComputer -Ping
    ```
    

#### **ActiveDirectory Module**

- ดึงรายชื่อและ Attributes ทั้งหมดของผู้ใช้ในโดเมน:
    
    ```
    Get-ADUser -Filter * -Properties *
    ```
    
- ดึงข้อมูลผู้ใช้เฉพาะรายพร้อมทุก Attribute:
    
    ```
    Get-ADUser -Identity student1 -Properties *
    ```
    
- แสดงรายชื่อ Attributes ทั้งหมดที่มีในวัตถุผู้ใช้:
    
    ```
    Get-ADUser -Filter * -Properties * | select -First 1 | Get-Member -MemberType *Property | select Name
    ```
    
- แสดงข้อมูลผู้ใช้พร้อมแปลงเวลาตั้งรหัสผ่านล่าสุดให้อ่านง่าย:
    
    ```
    Get-ADUser -Filter * -Properties * | select name,logoncount,@{expression={[datetime]::fromFileTime($_.pwdlastset)}}
    ```
    
- ค้นหาผู้ใช้ที่มีข้อความเฉพาะใน Description:
    
    ```
    Get-ADUser -Filter 'Description -like "*built*"' -Properties Description | select name,Description
    ```
    
- แสดงรายชื่อเครื่องคอมพิวเตอร์ในโดเมน:
    
    ```
    Get-ADComputer -Filter * | select Name
    ```
    
- แสดงรายละเอียดและ Attributes ทั้งหมดของคอมพิวเตอร์:
    
    ```
    Get-ADComputer -Filter * -Properties *
    ```
    
- กรองคอมพิวเตอร์ตามระบบปฏิบัติการ:
    
    ```
    Get-ADComputer -Filter 'OperatingSystem -like "*Server 2022*"' -Properties OperatingSystem | select Name,OperatingSystem
    ```
    
- ทดสอบการเชื่อมต่อ (Ping) ไปยังคอมพิวเตอร์ทุกเครื่อง:
    
    ```
    Get-ADComputer -Filter * -Properties DNSHostName | %{Test-Connection -Count 1 -ComputerName $_.DNSHostName}
    ```
    

---

### **3. กลุ่มสิทธิ์ และสมาชิก (Groups & Members Enumeration)**

#### **PowerView**

- แสดงรายชื่อกลุ่มสิทธิ์ทั้งหมดในโดเมน:
    
    ```
    Get-DomainGroup | select Name
    ```
    
- แสดงรายชื่อกลุ่มสิทธิ์ในโดเมนอื่น:
    
    ```
    Get-DomainGroup -Domain <targetdomain>
    ```
    
- ค้นหากลุ่มที่มีคำว่า "admin" ในชื่อ:
    
    ```
    Get-DomainGroup *admin*
    ```
    
- แสดงสมาชิกทั้งหมดในกลุ่ม Domain Admins แบบแตกกลุ่มย่อย (Recursive):
    
    ```
    Get-DomainGroupMember -Identity "Domain Admins" -Recurse
    ```
    
- ตรวจสอบว่าผู้ใช้ที่ระบุเป็นสมาชิกของกลุ่มใดบ้าง:
    
    ```
    Get-DomainGroup -UserName "student1"
    ```
    
- แสดงรายการกลุ่ม Local ทั้งหมดบนเครื่องปลายทาง (ต้องใช้สิทธิ์ Admin บนเครื่องที่ไม่ใช่ DC):
    
    ```
    Get-NetLocalGroup -ComputerName dcorp-dc
    ```
    
- แสดงสมาชิกของกลุ่ม Local Administrators บนเครื่องปลายทาง:
    
    ```
    Get-NetLocalGroupMember -ComputerName dcorp-dc -GroupName Administrators
    ```
    

#### **ActiveDirectory Module**

- แสดงรายการกลุ่มทั้งหมดในโดเมน:
    
    ```
    Get-ADGroup -Filter * | select Name
    ```
    
- แสดงรายละเอียดและ Attributes ทั้งหมดของกลุ่ม:
    
    ```
    Get-ADGroup -Filter * -Properties *
    ```
    
- ค้นหากลุ่มตามคีย์เวิร์ดในชื่อ:
    
    ```
    Get-ADGroup -Filter 'Name -like "*admin*"' | select Name
    ```
    
- แสดงสมาชิกทั้งหมดในกลุ่ม Domain Admins รวมกลุ่มย่อย:
    
    ```
    Get-ADGroupMember -Identity "Domain Admins" -Recursive
    ```
    
- แสดงกลุ่มทั้งหมดที่ผู้ใช้สังกัดอยู่:
    
    ```
    Get-ADPrincipalGroupMembership -Identity student1
    ```
    

---

### **4. ไฟล์แชร์ เซสชัน และ SMB (Shares, Sessions & File Enumeration)**

#### **PowerView**

- ตรวจสอบผู้ใช้ที่มีเซสชันใช้งานอยู่บนเครื่องปลายทาง (ต้องใช้สิทธิ์ Local Admin):
    
    ```
    Get-NetLoggedon -ComputerName dcorp-adminsrv
    ```
    
- ตรวจสอบผู้ใช้ที่ Logged on ฝั่ง Local ผ่าน Remote Registry Service:
    
    ```
    Get-LoggedonLocal -ComputerName dcorp-adminsrv
    ```
    
- แสดงผู้ใช้คนล่าสุดที่ใช้งานเครื่อง (ต้องใช้สิทธิ์ Admin และ Remote Registry):
    
    ```
    Get-LastLoggedOn -ComputerName dcorp-adminsrv
    ```
    
- ค้นหาโฟลเดอร์แชร์ (SMB Shares) บนเครื่องคอมพิวเตอร์ในโดเมน:
    
    ```
    Invoke-ShareFinder -Verbose
    ```
    
- ค้นหาไฟล์ที่มีข้อมูลสำคัญหรือไวต่อความปลอดภัยบนคอมพิวเตอร์ในโดเมน:
    
    ```
    Invoke-FileFinder -Verbose
    ```
    
- ดึงรายชื่อเซิร์ฟเวอร์ที่ทำหน้าที่เป็น File Server:
    
    ```
    Get-NetFileServer
    ```
    

#### **PowerHuntShares**

- สแกนหา SMB Shares, ตรวจสอบ ACLs และประเมินความเสี่ยงพร้อมสร้างรายงาน HTML:
    
    ```
    Invoke-HuntSMBShares -NoPing -OutputDirectory C:\AD\Tools -HostList C:\AD\Tools\servers.txt
    ```
    

---

### **5. สิทธิ์การเข้าถึง (ACLs & ACEs Enumeration)**

#### **PowerView**

- แสดงรายการ ACLs/ACEs ที่ผูกอยู่กับวัตถุ พร้อมแปลง GUID เป็นชื่อที่อ่านเข้าใจได้:
    
    ```
    Get-DomainObjectAcl -SamAccountName student1 -ResolveGUIDs
    ```
    
- ค้นหา ACLs โดยกำหนดตำแหน่ง Distinguished Name (DN):
    
    ```
    Get-DomainObjectAcl -SearchBase "LDAP://CN=Domain Admins,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local" -ResolveGUIDs -Verbose
    ```
    
- ค้นหา ACEs ที่น่าสนใจหรือสิทธิ์ที่ผิดปกติ/สูงเกินจำเป็นในโดเมน:
    
    ```
    Find-InterestingDomainAcl -ResolveGUIDs
    ```
    
- ตรวจสอบสิทธิ์ ACLs ของไฟล์หรือโฟลเดอร์แชร์ตาม Path:
    
    ```
    Get-PathAcl -Path "\\dcorp-dc.dollarcorp.moneycorp.local\sysvol"
    ```
    

#### **ActiveDirectory Module**

- แสดงสิทธิ์การเข้าถึง (Access Control) ของวัตถุใน AD:
    
    ```
    (Get-Acl 'AD:\CN=Administrator,CN=Users,DC=dollarcorp,DC=moneycorp,DC=local').Access
    ```
    

---

### **6. นโยบายกลุ่ม และหน่วยจัดโครงสร้าง (GPO & OU Enumeration)**

#### **PowerView**

- แสดงรายการ Group Policy Objects (GPO) ทั้งหมดในโดเมน:
    
    ```
    Get-DomainGPO
    ```
    
- แสดง GPO ที่ถูกบังคับใช้กับคอมพิวเตอร์ที่ระบุ:
    
    ```
    Get-DomainGPO -ComputerIdentity dcorp-student1
    ```
    
- ค้นหา GPO ที่มีการตั้งค่ากลุ่ม Local เช่น Restricted Groups หรือ groups.xml:
    
    ```
    Get-DomainGPOLocalGroup
    ```
    
- แมปสิทธิ์ผู้ใช้ในกลุ่ม Local บนเครื่องเป้าหมายที่ได้จาก GPO:
    
    ```
    Get-DomainGPOComputerLocalGroupMapping -ComputerIdentity dcorp-student1
    ```
    
- ค้นหาเครื่องคอมพิวเตอร์ที่ผู้ใช้ได้รับสิทธิ์ Local Admin/Group ผ่าน GPO:
    
    ```
    Get-DomainGPOUserLocalGroupMapping -Identity student1 -Verbose
    ```
    
- แสดงรายชื่อ Organizational Units (OUs) ทั้งหมดในโดเมน:
    
    ```
    Get-DomainOU
    ```
    
- แสดงรายละเอียด GPO เฉพาะตัวตามค่า GUID:
    
    ```
    Get-DomainGPO -Identity "{0D1CC23D-1F20-4EEE-AF64-D99597AE2A6E}"
    ```
    

#### **ActiveDirectory Module**

- แสดงรายชื่อและรายละเอียดของ OUs ทั้งหมด:
    
    ```
    Get-ADOrganizationalUnit -Filter * -Properties *
    ```
    

---

### **7. ความสัมพันธ์ Trust และ Forest (Trusts & Forest Mapping)**

#### **PowerView**

- แสดงรายการ Domain Trusts ทั้งหมดของโดเมนปัจจุบัน:
    
    ```
    Get-DomainTrust
    ```
    
- ตรวจสอบ Domain Trust ของโดเมนเป้าหมาย:
    
    ```
    Get-DomainTrust -Domain us.dollarcorp.moneycorp.local
    ```
    
- แสดงรายละเอียดโครงสร้างของ Forest ปัจจุบัน:
    
    ```
    Get-Forest
    ```
    
- แสดงรายละเอียดของ Forest อื่น:
    
    ```
    Get-Forest -Forest eurocorp.local
    ```
    
- แสดงรายชื่อโดเมนทั้งหมดภายใน Forest ปัจจุบัน:
    
    ```
    Get-ForestDomain
    ```
    
- แสดงรายชื่อโดเมนทั้งหมดใน Forest อื่น:
    
    ```
    Get-ForestDomain -Forest eurocorp.local
    ```
    
- แสดงรายชื่อเซิร์ฟเวอร์ที่เป็น Global Catalog ของ Forest ปัจจุบัน:
    
    ```
    Get-ForestGlobalCatalog
    ```
    
- แสดง Global Catalog ของ Forest อื่น:
    
    ```
    Get-ForestGlobalCatalog -Forest eurocorp.local
    ```
    
- แสดงรายการ Forest Trusts:
    
    ```
    Get-ForestTrust
    ```
    
- แสดง Forest Trusts ของ Forest อื่น:
    
    ```
    Get-ForestTrust -Forest eurocorp.local
    ```
    

#### **ActiveDirectory Module**

- แสดงรายการ Domain Trusts ของโดเมนปัจจุบัน:
    
    ```
    Get-ADTrust
    ```
    
- แสดง Domain Trust ของโดเมนเป้าหมาย:
    
    ```
    Get-ADTrust -Identity us.dollarcorp.moneycorp.local
    ```
    
- แสดงรายละเอียดของ Forest ปัจจุบัน:
    
    ```
    Get-ADForest
    ```
    
- แสดงรายละเอียดของ Forest อื่น:
    
    ```
    Get-ADForest -Identity eurocorp.local
    ```
    
- ดึงรายชื่อโดเมนทั้งหมดใน Forest:
    
    ```
    (Get-ADForest).Domains
    ```
    
- แสดงรายชื่อ Global Catalog ทั้งหมด:
    
    ```
    Get-ADForest | select -ExpandProperty GlobalCatalogs
    ```
    
- กรองแสดงเฉพาะรายการ Forest Trusts:
    
    ```
    Get-ADTrust -Filter 'msDS-TrustForestTrustInfo -ne "$null"'
    ```
    

---

### **8. การค้นหาสิทธิ์ Local Admin และเซสชันระดับสูง (Local Admin & User Hunting)**

#### **PowerView**

- ค้นหาเครื่องคอมพิวเตอร์ทั้งหมดในโดเมนที่บัญชีปัจจุบันมีสิทธิ์ Local Admin:
    
    ```
    Find-LocalAdminAccess -Verbose
    ```
    
- ค้นหาเครื่องคอมพิวเตอร์ที่มีเซสชันของผู้ใช้กลุ่ม Domain Admins เกาะอยู่:
    
    ```
    Find-DomainUserLocation -Verbose
    ```
    
- ค้นหาเซสชันของผู้ใช้ในกลุ่มเฉพาะที่กำหนด:
    
    ```
    Find-DomainUserLocation -UserGroupIdentity "RDPUsers"
    ```
    
- ค้นหาเครื่องที่มีเซสชัน Domain Admin และบัญชีปัจจุบันมีสิทธิ์ Admin บนเครื่องนั้น:
    
    ```
    Find-DomainUserLocation -CheckAccess
    ```
    
- ค้นหาเซสชัน Domain Admin โดยเจาะจงสแกนเฉพาะ File Servers เพื่อหลบหลีกการตรวจจับ:
    
    ```
    Find-DomainUserLocation -Stealth
    ```
    

#### **Invoke-SessionHunter**

- ค้นหาเซสชันผู้ใช้บนเครื่อง Remote ผ่าน Remote Registry (HKEY_USERS) โดยไม่ต้องใช้สิทธิ์ Admin:
    
    ```
    Invoke-SessionHunter -FailSafe
    ```
    
- ค้นหาเซสชันแบบเน้น OPSEC โดยระบุเครื่องเป้าหมายเพื่อเลี่ยงการสแกนพอร์ต:
    
    ```
    Invoke-SessionHunter -NoPortScan -Targets C:\AD\Tools\servers.txt
    ```
    

---

### **9. เครื่องมือเก็บรวบรวมข้อมูลพิเศษ (BloodHound & SOAPHound Collectors)**

#### **SharpHound / Loader.exe**

- เก็บรวบรวมข้อมูล AD ทั้งหมดเพื่อนำไปวิเคราะห์เส้นทางสิทธิ์ใน BloodHound:
    
    ```
    C:\AD\Tools\Loader.exe -Path C:\AD\Tools\Sharphound\SharpHound.exe -args --collectionmethods All
    ```
    
- เก็บรวบรวมข้อมูลแบบหลบหลีก (Stealth) โดยละเว้นการสแกนเสียงดัง และไม่ดึงข้อมูลจาก DC:
    
    ```
    C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SharpHound\SharpHound.exe -args --collectionmethods Group,GPOLocalGroup,Session,Trusts,ACL,Container,ObjectProps,SPNTargets,CertServices --excludedcs
    ```
    

#### **SOAPHound**

- สร้างไฟล์ Cache ข้อมูลวัตถุพื้นฐานผ่าน Active Directory Web Services (ADWS Port 9389):
    
    ```
    SOAPHound.exe --buildcache -c C:\AD\Tools\cache.txt
    ```
    
- สกัดข้อมูลวัตถุในฟอร์แมตที่รองรับ BloodHound โดยใช้สืบค้น LDAP น้อยลงเพื่อหลบหลีกการตรวจจับ:
    
    ```
    SOAPHound.exe -c C:\AD\Tools\cache.txt --bhdump -o C:\AD\Tools\bloodhound-output --nolaps
    ```
    

---

💡 หากต้องการให้ทดลองใช้คำสั่งผสมหรือตัวอย่างสคริปต์ในสถานการณ์ใด แจ้งเพิ่มเติมได้เลยครับ!