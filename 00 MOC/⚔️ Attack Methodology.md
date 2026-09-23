Clicked Start Exam: 9.50 AM

Start Time: 10.00 AM

Priv ESC: 1.53 PM pass in sharefile

1st:: 2.40 PM mgmtsrv.tech.corp

2nd: 4.32 PM srv80

3rd: 4.55 AM adminsrv86hoam

4th: 5.30 PM tech

5th: 9.38 AM finance-dc and finalflag

Finish: 9.38 PM
# [[ย้ายของ]]
## 🔍 Phase 1 — Reconnaissance & Enumeration (สำรวจเป้าหมาย)

- **[[Domain Enumeration]]**
    - PowerView (`Get-DomainUser`, `Get-DomainComputer` ฯลฯ)
    - ActiveDirectory Module (`Get-ADUser`, `Get-ADComputer` ฯลฯ)
    - BloodHound + SharpHound
    - SOAPHound
- **ACL Enumeration**
    - PowerView (`Find-InterestingDomainAcl`)
    - BloodHound CE
- **GPO & OU Enumeration**
    - PowerView (`Get-DomainGPO`, `Get-DomainOU`)
- **Share Enumeration**
    - PowerView (`Invoke-ShareFinder`)
    - PowerHuntShares
- **User Hunting (หาว่า DA อยู่เครื่องไหน)**
    - PowerView (`Find-DomainUserLocation`, `Find-LocalAdminAccess`)
    - Invoke-SessionHunter
- **Trust Mapping**
    - PowerView (`Get-DomainTrust`, `Get-ForestTrust`)
    - AD Module (`Get-ADTrust`, `Get-ADForest`)

---

## 🔺 Phase 2 — Local Privilege Escalation (ยกสิทธิ์บนเครื่องตัวเอง)

- **ตรวจหาช่องโหว่ทั่วไป**
	- [[Local PrivEsc]] 
	    - PowerUp (`Invoke-AllChecks`)
	    - PrivescCheck (`Invoke-PrivEscCheck`)
	    - winPEAS
- **Service Misconfiguration**
    - PowerUp (`Get-ServiceUnquoted`, `Get-ModifiableServiceFile`)
- **[[Feature Abuse — Jenkins]]**
    - Groovy Script Console (built-in Jenkins)
    - PowerShell reverse shell
- **GPO Abuse (GPOddity)**
    - GPOddity (NTLM Relay + GPO Template hijack)
    - Responder / ntlmrelayx

---

## 🔑 Phase 3 — Credential Extraction (ดึง Password / Hash)

- **[[Credential Extraction]]**
- **Dump จาก LSASS**
    - Mimikatz (`sekurlsa::ekeys`)
    - SafetyKatz
```powershell
C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SafetyKatz.exe -args "sekurlsa::evasive-keys" "exit"
```
    - MiniDumpDotNet _(ใช้ตอน MDE เปิดอยู่)_
- **Dump จาก Registry (ไม่แตะ LSASS)**
    - SafetyKatz (`lsadump::sam`, `lsadump::lsa`)
- **[[DCSync]] (ดึง Hash จาก DC โดยตรง)**
    - SafetyKatz (`lsadump::dcsync`)
    - Mimikatz

---

## 🏃 Phase 4 — Lateral Movement (ย้ายไปเครื่องอื่น)

- **[[PowerShell Remoting]]**
    - `Invoke-Command`
    - `Enter-PSSession`
- **[[WinRS]] (Stealthy กว่า PSRemoting)**
    - `winrs` (built-in Windows)
- **[[Pass the Hash N Over Pass the Hash]]**
    - SafetyKatz (`sekurlsa::pth`)
    - Rubeus (`asktgt /rc4` หรือ `/aes256`)

---

## 👑 Phase 5 — Domain Privilege Escalation (ยกสิทธิ์เป็น Domain Admin)

- **[[Kerberoasting]]**
    - Rubeus (`kerberoast`)
    - John the Ripper (crack offline)
- **[[AS-REP Roasting]]**
    - Rubeus (`asreproast`)
    - John the Ripper
- **[[Unconstrained Delegation]] + Coercion**
    - PowerView (`Get-DomainComputer -UnConstrained`)
    - Rubeus (`monitor`)
    - MS-RPRN (SpoolSample) — Printer Bug
- **[[Constrained Delegation]]**
    - PowerView (`Get-DomainUser -TrustedToAuth`)
    - Rubeus (`s4u`)
- **[[Resource-Based Constrained Delegation (RBCD)]]**
    - AD Module (`Set-ADComputer`)
    - Rubeus (`s4u`)
- **[[AD CS Abuse]]**
    - Certify (`find /vulnerable`, `request`)
    - Rubeus (`asktgt /certificate`)
- **[[Targeted Kerberoasting - Set SPN]]** 
	- เครื่องมือ: PowerView (Set-DomainObject) Rubeus (kerberoast)

---

## 🔒 Phase 6 — Domain Persistence (ฝังตัวใน Domain)

- **[[Golden Ticket]]**
    - Rubeus (`golden`)
    - SafetyKatz / Mimikatz
- **[[Silver Ticket]]**
    - Rubeus (`silver`)
- **[[Diamond Ticket]]**
    - Rubeus (`diamond`)
- **[[Skeleton Key]]**
    - SafetyKatz (`misc::skeleton`)
- **[[DSRM Password Abuse]]**
    - SafetyKatz (`lsadump::sam`)
    - Registry edit (`DsrmAdminLogonBehavior`)
- **[[AdminSDHolder]] Backdoor**
    - PowerView (`Add-DomainObjectAcl`)
    - RACE Toolkit
- **[[Custom SSP]]**
    - Mimikatz / mimilib.dll
- **[[Security Descriptor Backdoor (WMI, PSRemoting)]]**
    - RACE Toolkit (`Set-RemoteWMI`, `Set-RemotePSRemoting`)
- **[[Persistence using ACLs]]**
	- 

---

## 🌐 Phase 7 — Cross Trust Attacks (ข้ามไป Domain/Forest อื่น)

- **[[Child → Parent Domain (sIDHistory)]]**
    - Rubeus (`silver /service:krbtgt + asktgs`)
    - SafetyKatz (`kerberos::golden /sids:...`)
- **[[Forest Trust Abuse]]**
    - SafetyKatz (`lsadump::trust`)
    - Rubeus
- **[[MSSQL Database Links]]**
    - PowerUpSQL (`Get-SQLServerLinkCrawl`)
    - Manual OpenQuery chains

---

## 🛡️ Phase 8 — Defense Evasion (เลี่ยงการตรวจจับ)

- **Bypass PowerShell Security**
    - Invisi-Shell
    - Encoded commands
- **Bypass AV Signatures**
    - DefenderCheck (วิเคราะห์)
    - ConfuserEx (obfuscate binary)
    - Codecepticon (obfuscate source code)
- **Bypass MDE/EDR**
    - MiniDumpDotNet
    - WSManWinRM (เลี่ยง ASR rules)
    - NetLoader
- **Bypass MDI**
    - SOAPHound (แทน LDAP queries)
    - Golden/Diamond Ticket ด้วย DC identity + SID History

---
