## 🎯 อยู่ที่ขั้นตอนไหน (Attack Phase)

- **Credential Access** — ท่านี้พิเศษกว่า Kerberoasting อีก เพราะ **ไม่ต้องมี account ในโดเมนเลยก็ทำได้** ทำได้ตั้งแต่ยังไม่ได้ login เข้าระบบเลยแม้แต่ครั้งเดียว
    
- เปรียบเทียบ: ปกติก่อนที่ Kerberos จะออกตั๋วให้ใคร มันจะ**ทดสอบว่าคนนั้นรู้รหัสผ่านจริงก่อน** (เรียกว่า Pre-Authentication) เหมือนยืนหน้าประตูแล้ว**ต้องพูดรหัสให้ยามฟังก่อน** ยามถึงจะไปเอาตั๋วมาให้
    
    แต่บาง account ถูกตั้งค่าให้ **"ข้ามขั้นตอนพิสูจน์ตัวตนนี้ไป"** (ปิด Pre-Authentication) — เหมือนยามที่บอกว่า **"ไม่ต้องพูดรหัสก็ได้ บอกชื่อมาเลย ฉันเอาตั๋วมาให้เลย"** ทีนี้ใครก็ตามที่รู้แค่ชื่อ account (ไม่ต้องรู้รหัสผ่านเลย!) ก็ขอตั๋วได้ทันที — ตั๋วนั้นเข้ารหัสด้วยรหัสผ่านของ account นั้น เอาไปนั่ง crack ที่บ้านได้เลย
    

> 💡 **Pre-Authentication คืออะไร:** คือการที่ Kerberos บังคับให้ client **ส่งหลักฐานว่ารู้รหัสผ่านจริง** (timestamp ที่เข้ารหัสด้วยรหัสผ่านตัวเอง) ก่อนที่ DC จะออก TGT ให้ — ถ้าปิด flag นี้ไป DC จะออก TGT ให้ทันทีโดยไม่เช็คอะไรเลย

## 🔑 เงื่อนไขที่ต้องมี (Prerequisites)

- [ ] สิทธิ์ที่ต้องมี: **ไม่ต้องมีเลย!** (ถ้ารู้แค่ชื่อ account ก็พอ)
- [ ] ถ้ามี Domain User อยู่แล้ว → หา account ที่ปิด Pre-Auth ได้เองด้วย PowerView
- [ ] เครื่องมือที่ต้องมี: Rubeus, ASREPRoast.ps1 หรือ Impacket (ถ้าไม่มี account เลย)
- [ ] เงื่อนไขใน environment: ต้องมี account ที่ตั้งค่า **"Do not require Kerberos preauthentication"** ไว้

> 💡 **ทำไมถึงมี account ที่ปิด Pre-Auth?** → ส่วนใหญ่เกิดจาก **admin ตั้งค่าผิดพลาด** หรือ application เก่าๆ บางตัวที่ไม่รองรับ Pre-Authentication จึงต้องปิดทิ้งไว้เพื่อให้ application ทำงานได้ — เหมือน**ติดตั้งประตูใหม่แต่ยังใช้กุญแจแบบเก่า** เพราะเปลี่ยนไม่ได้

## ⚔️ คำสั่งโจมตี (Attack Command)

**กรณีที่ 1: มี Domain User อยู่แล้ว (หา account ที่ปิด Pre-Auth ได้เอง)**

```powershell
# หา account ที่ปิด Pre-Authentication ด้วย PowerView
Get-DomainUser -PreauthNotRequired | Select SamAccountName
```

```powershell
# ดึง AS-REP hash ทุก account ที่เจอ
Rubeus.exe asreproast /outfile:asrep_hashes.txt
```

**กรณีที่ 2: ไม่มี Domain User เลย (รู้แค่ชื่อ account)**

```powershell
# ใช้ Rubeus ระบุชื่อ account ที่สงสัยตรงๆ
Rubeus.exe asreproast /user:TargetUser /domain:corp.local /dc:DC01.corp.local /outfile:asrep_hashes.txt
```

```powershell
# หรือใช้ Impacket (จากเครื่อง Linux/ถ้าไม่มี Windows)
python GetNPUsers.py corp.local/ -usersfile users.txt -no-pass -dc-ip 192.168.1.1
```

**ขั้นสุดท้าย: Crack hash offline**

```powershell
# Hashcat (mode 18200 = AS-REP etype 23)
hashcat -a 0 -m 18200 asrep_hashes.txt wordlist.txt
```

> 💡 **สังเกตตัวเลข mode:** Kerberoasting ใช้ `13100` แต่ AS-REP Roasting ใช้ `18200` — ข้อสอบชอบถามสลับกัน จำไว้เลยครับ

## ✅ ผลลัพธ์ที่ได้ (What You Get)

- **รหัสผ่านจริงๆ ของ account ที่ปิด Pre-Auth** (ถ้า crack สำเร็จ)
- ได้ตั้งแต่ก้าวแรกที่แตะ network เลย ก่อนมีสิทธิ์อะไรในโดเมนด้วยซ้ำ
- account ที่ปิด Pre-Auth มักเป็น service account หรือ account เก่าที่ถูกลืม → มักรหัสผ่านอ่อน

## ➡️ ขั้นต่อไป (Next Step / Attack Path)

- crack ได้รหัสผ่านของ account ที่เป็น Domain Admin → **[[DCSync]]** → **[[Golden Ticket]]**
- crack ได้รหัสผ่านของ account ธรรมดา → ใช้ login เข้าโดเมน → เริ่ม **[[Kerberoasting]]** หรือ **[[ACL Abuse]]** ต่อ
- ถ้ามี GenericWrite บน user ธรรมดา → **ปิด Pre-Auth ให้ user นั้นก่อน** แล้วค่อย AS-REP Roast (Targeted)

**Targeted AS-REP Roasting (ถ้ามี GenericWrite):**

```powershell
# ปิด Pre-Auth ให้ user เป้าหมาย (ต้องมี GenericWrite บน account นั้น)
Set-DomainObject -Identity TargetUser -XOR @{UserAccountControl=4194304}

# แล้วค่อย AS-REP Roast
Rubeus.exe asreproast /user:TargetUser /outfile:targeted_asrep.txt

# อย่าลืม reset กลับหลังใช้งาน (ลด noise)
Set-DomainObject -Identity TargetUser -XOR @{UserAccountControl=4194304}
```

## 🛡️ ร่องรอยที่ทิ้งไว้ (Detection Notes)

- **Event ID 4768** (Kerberos Authentication Ticket Request) ที่ไม่มี Pre-Authentication — สังเกตได้จาก field `Pre-Authentication Type = 0` ในขณะที่ปกติจะเป็น `2`
- user ที่ปิด Pre-Auth อยู่แล้วจะมี event นี้เกิดขึ้นทุกครั้งที่ login เป็นเรื่องปกติ แต่ถ้า **account ที่ไม่เคย login มาก่อน** มี event นี้ขึ้นมา → น่าสงสัยทันที
- การตั้งค่า **UserAccountControl flag 4194304** บน account ที่ไม่ควรมี (Targeted AS-REP Roasting) จับได้จาก Event ID 4738

## 💡 จุดที่ต้องระวัง / คำถามที่ชอบออกสอบ

- **ตารางเปรียบเทียบ Kerberoasting vs AS-REP Roasting (ข้อสอบชอบถามมาก):**

||Kerberoasting|AS-REP Roasting|
|---|---|---|
|**เงื่อนไข account**|มี **SPN**|ปิด **Pre-Authentication**|
|**สิทธิ์ที่ต้องมี**|Domain User|**ไม่ต้องมีเลย**|
|**ตั๋วที่ได้**|**TGS** (Service Ticket)|**AS-REP** (ส่วนหนึ่งของ TGT)|
|**เข้ารหัสด้วย**|รหัสผ่าน **service account**|รหัสผ่าน **user นั้นเอง**|
|**Hashcat mode**|**13100**|**18200**|
|**พบบ่อยไหม**|บ่อยมาก|น้อยกว่า แต่อันตรายกว่า|

- **จุดที่คนพลาดบ่อยที่สุด:** AS-REP Roasting **ทำได้โดยไม่ต้อง authenticate เข้าโดเมนก่อน** — ถ้าข้อสอบถามว่า "เพิ่ง connect เข้า network ยังไม่มี credential เลย จะเริ่มโจมตียังไง?" → AS-REP Roasting คือคำตอบแรกที่นึกถึงได้เลยครับ
    
- **วิธีป้องกัน AS-REP Roasting ที่ถูกต้อง:** เปิด Pre-Authentication ให้ทุก account (ไม่มีเหตุผลที่จะปิด ยกเว้น legacy application เก่าๆ) — ถ้าต้องการหา account ที่ปิดอยู่ทั้งหมดในโดเมน:
    

```powershell
Get-DomainUser -PreauthNotRequired | Select SamAccountName, UserAccountControl
```

---

**ภาพรวม attack chain ตั้งแต่ต้นจนจบ (ครบทุกเทคนิคที่เรียนมา):**

```
ยังไม่มี account เลย
        │
        ▼
AS-REP Roasting (ไม่ต้องมีสิทธิ์อะไร)
        │
        ▼
ได้ Domain User แล้ว
        │
        ├──> Kerberoasting → crack รหัส service account
        │
        ├──> ACL Abuse → ปีนสิทธิ์ขึ้นไปเรื่อยๆ
        │
        └──> หาเครื่องที่มี Delegation
                │
                ├──> Unconstrained → รอดัก TGT
                ├──> Constrained   → S4U2Self/Proxy
                └──> RBCD          → สร้าง fake computer account
                        │
                        ▼
                   Domain Admin
                        │
                        ├──> DCSync → krbtgt hash
                        │
                        ├──> Golden Ticket → Persistence ถาวร
                        │
                        ├──> Skeleton Key → Persistence ชั่วคราว
                        │
                        └──> AdminSDHolder → Persistence ต่ออายุตัวเองทุกชั่วโมง
```

ตอนนี้เราเรียนครบ **attack chain ตั้งแต่ต้นจนจบ** แล้วครับ ตั้งแต่ไม่มีอะไรเลย ไปจนถึง Persistence ระยะยาว

อยากเรียนต่อเรื่องไหนครับ? แนะนำ **BloodHound** (วิธีใช้ map attack path ทั้งหมดที่เรียนมาให้เห็นภาพ) หรือ **Pass-the-Hash / Pass-the-Ticket** (ท่าที่ใช้ hash/ticket ที่ดึงมาเพื่อเคลื่อนที่ในโดเมน) ก็ได้ครับ