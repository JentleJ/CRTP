Comtro1 - [[Basic Enumeration]]
2 - [[Share & File Enumeration]]
3 - [[BloodHound & SOAPHound Enumeration]]
4 - [[ACLs Enumeration]]
5 - [[GPO & OU Enumeration]]
6 - [[Trusts & Forest Enumeration]]
7 - [[User Hunting & Local Admin Enumeration]]

## เจออะไรแล้วน้ำแตก --> [[Potential From Enumeration]]

Checklist ตอนสอบ
```powershell
# 1. ดู Domain ปัจจุบัน
Get-Domain

# 2. ดู Domain Controller
Get-DomainController

# 3. ดู Users ทั้งหมด
Get-DomainUser | select samaccountname, description

# 4. ดู Groups สำคัญ
Get-DomainGroup "Domain Admins" | select member

# 5. หา Computer ทั้งหมด
Get-DomainComputer | select name, operatingsystem

# 6. ดู Trusts (สำคัญมากสำหรับ cross-domain)
Get-DomainTrust
```