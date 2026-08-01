**[[PowerView]]**
```powershell
# Domain
Get-Domain
Get-Domain -Domain moneycorp.local

# Domain SID
Get-DomainSID

# Domain Policy
Get-DomainPolicyData
(Get-DomainPolicyData).systemaccess
(Get-DomainPolicyData -Domain moneycorp.local).systemaccess

# Domain Controllers
Get-DomainController
Get-DomainController -Domain moneycorp.local
```

**[[AD Module]]**
```powershell
Get-ADDomain
Get-ADDomain -Identity moneycorp.local
(Get-ADDomain).DomainSID
Get-ADDomainController
Get-ADDomainController -DomainName moneycorp.local -Discover
```

---

**Users**
```powershell
# PowerView
Get-DomainUser
Get-DomainUser -Identity student1
Get-DomainUser -Identity student1 -Properties *
Get-DomainUser -Properties samaccountname,logonCount
Get-DomainUser -LDAPFilter "Description=*built*" | Select name,Description

# AD Module
Get-ADUser -Filter * -Properties *
Get-ADUser -Identity student1 -Properties *
Get-ADUser -Filter 'Description -like "*built*"' -Properties Description | select name,Description
Get-ADUser -Filter * -Properties * | select name,logoncount,@{expression={[datetime]::fromFileTime($_.pwdlastset)}}
```

---

**Computers**
```powershell
# PowerView
Get-DomainComputer | select Name
Get-DomainComputer -OperatingSystem "*Server 2022*"
Get-DomainComputer -Ping

# AD Module
Get-ADComputer -Filter * | select Name
Get-ADComputer -Filter * -Properties *
Get-ADComputer -Filter 'OperatingSystem -like "*Server 2022*"' -Properties OperatingSystem | select Name,OperatingSystem
Get-ADComputer -Filter * -Properties DNSHostName | %{Test-Connection -Count 1 -ComputerName $_.DNSHostName}
```

**Groups**

powershell

```powershell
# PowerView
Get-DomainGroup | select Name
Get-DomainGroup -Domain <targetdomain>
Get-DomainGroup *admin*
Get-DomainGroupMember -Identity "Domain Admins" -Recurse
Get-DomainGroup -UserName "student1"

# Local groups (ต้องการ local admin บน non-DC)
Get-NetLocalGroup -ComputerName dcorp-dc
Get-NetLocalGroupMember -ComputerName dcorp-dc -GroupName Administrators

# AD Module
Get-ADGroup -Filter * | select Name
Get-ADGroup -Filter 'Name -like "*admin*"' | select Name
Get-ADGroupMember -Identity "Domain Admins" -Recursive
Get-ADPrincipalGroupMembership -Identity student1
```

**Sessions บน remote machine**

```powershell
Get-NetLoggedon -ComputerName dcorp-adminsrv     # ต้องการ local admin
Get-LoggedonLocal -ComputerName dcorp-adminsrv   # ต้องการ Remote Registry
Get-LastLoggedOn -ComputerName dcorp-adminsrv    # ต้องการ admin + Remote Registry
```