## สิ่งแรกที่ควรทำคือ Situational Awareness ครับ

ก่อนรันเครื่องมืออะไรเลย ต้องรู้ก่อนว่าตัวเองอยู่ที่ไหน และสภาพแวดล้อมเป็นยังไง

---

### Step 1 — รู้จักตัวเอง (Built-in commands ไม่ trigger AV)

```powershell
# ฉันเป็นใคร
whoami
whoami /all        # ดู privileges + group membership ทั้งหมด

# เครื่องนี้คืออะไร
hostname
ipconfig /all      # IP, DNS, domain ที่ join อยู่

# OS version
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```

---

### Step 2 — เช็ค Defense ก่อนทำอะไร

```powershell
# Defender ทำงานอยู่มั้ย
Get-MpComputerStatus | select RealTimeProtectionEnabled, AMSIEnabled

# AppLocker / CLM ทำงานอยู่มั้ย
$ExecutionContext.SessionState.LanguageMode
# ถ้าได้ ConstrainedLanguage → ต้องแก้ก่อน

# Firewall
netsh advfirewall show allprofiles state
```

---

### Step 3 — เปิด Invisi-Shell แล้ว Load เครื่องมือ

```powershell
# Bypass logging ก่อน
RunWithRegistryNonAdmin.bat

# Load เครื่องมือ
. C:\AD\Tools\PowerView.ps1
Import-Module C:\AD\Tools\ADModule-master\ActiveDirectory\ActiveDirectory.psd1
```

---

### Step 4 — [[Domain Enumeration]] เริ่มจาก Core

```powershell
# อยู่ใน domain อะไร
Get-Domain

# DC อยู่ที่ไหน
Get-DomainController

# ตัวเองอยู่ใน group อะไรบ้าง
Get-DomainGroup -UserName $env:USERNAME
```

---

## ลำดับความสำคัญ

```
1. รู้ว่าตัวเองคือใคร และอยู่ที่ไหน
        ↓
2. รู้ว่า defense มีอะไรบ้าง
        ↓
3. Bypass แล้ว load tools
        ↓
4. Enumerate domain (LO-01 → LO-04)
        ↓
5. หา attack path (BloodHound)
        ↓
6. ลง attack ตาม path ที่เจอ
```

เหตุผลที่ต้องทำ Step 1-2 ก่อนคือถ้า Defender เปิดอยู่แล้วรัน PowerView ทันที → โดน flag ได้ครับ