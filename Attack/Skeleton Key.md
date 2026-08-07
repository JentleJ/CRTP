## 🎯 อยู่ที่ขั้นตอนไหน (Attack Phase)

- **Persistence** — ใช้หลังจากยึด Domain Controller ได้แล้ว เพื่อ**ฝังประตูลับเอาไว้** กลับเข้ามาได้ตลอด
- เปรียบเทียบ: ลองนึกภาพว่าคุณเป็น**ช่างกุญแจที่แอบเข้าไปในโรงแรม** แล้วทำการ**ดัดแปลงกลอนประตูทุกห้องในโรงแรม** โดยไม่ให้เจ้าของห้องรู้ตัว — กลอนที่ดัดแปลงแล้วจะมีคุณสมบัติพิเศษคือ **"กุญแจห้องเดิมก็ยังใช้ได้อยู่ แต่มีกุญแจผีดอกพิเศษที่เปิดได้ทุกห้องเพิ่มขึ้นมาอีกดอก"** — เจ้าของห้องเปิดประตูด้วยกุญแจตัวเองได้ตามปกติ ไม่รู้สึกว่ามีอะไรผิดปกติเลย แต่คุณก็แอบเปิดเข้าได้ทุกห้องด้วยกุญแจผีดอกเดียวกัน

## 🔑 เงื่อนไขที่ต้องมี (Prerequisites)

- [ ] สิทธิ์ที่ต้องมี: **Domain Admin** และต้องเข้าถึง **Domain Controller โดยตรง** (เพราะต้อง inject เข้า memory ของ DC)
- [ ] เครื่องมือที่ต้องมี: Mimikatz (รันบน DC โดยตรง)
- [ ] ข้อจำกัดสำคัญ: inject ได้แค่ใน **memory ของ DC เท่านั้น** — ถ้า DC reboot ทุกอย่างหายหมด ต้อง inject ใหม่

> 💡 **กลไกเบื้องหลัง:** Skeleton Key ทำงานโดยการ**แทรกตัวเข้าไปใน process `lsass.exe`** ของ DC (lsass คือ process ที่ดูแลการยืนยันตัวตนทั้งหมด เปรียบเหมือน "แผนกตรวจบัตรผ่าน" ของโรงแรม) — พอ inject สำเร็จ Mimikatz จะ**แก้ logic การตรวจรหัสผ่านใน memory** ให้ยอมรับ **รหัสผ่านพิเศษ `mimikatz`** เพิ่มเข้ามา โดยที่รหัสผ่านจริงของทุก user ก็ยังใช้ได้ตามปกติ

## ⚔️ คำสั่งโจมตี (Attack Command)

**ขั้นที่ 1: inject Skeleton Key เข้า DC (รันบน DC)**

```powershell
mimikatz # privilege::debug
mimikatz # misc::skeleton
```

> แค่นี้เลยครับ 2 คำสั่ง — พอรันสำเร็จ DC จะแสดงข้อความ `Skeleton Key injected`

**ขั้นที่ 2: ใช้ "กุญแจผี" เข้าระบบในฐานะ user คนไหนก็ได้**

```powershell
# เข้าเครื่อง DC ในฐานะ Domain Admin ด้วยรหัสผ่าน "mimikatz"
Enter-PSSession -ComputerName DC01 -Credential dcorp\Administrator
# ใส่รหัสผ่าน: mimikatz
```

```powershell
# หรือ map network drive ก็ได้
net use * \\DC01\C$ /user:dcorp\Administrator mimikatz
```

> เปรียบเทียบ: user จริงๆ login ด้วยรหัสผ่านตัวเองได้ตามปกติ แต่คุณก็ login ในชื่อของ user คนนั้นด้วยรหัส `mimikatz` ได้เช่นกัน — DC ยอมรับทั้งคู่

## ✅ ผลลัพธ์ที่ได้ (What You Get)

- **"Master password"** ที่ใช้แทนรหัสผ่านของ **user คนไหนก็ได้ในโดเมน** ตลอดเวลาที่ DC ยังไม่ถูก reboot
- เข้าถึงทรัพยากรทั้งโดเมนในชื่อของ user ใดก็ตามได้ทันที
- user จริงๆ ไม่รู้ตัวเลยว่ามีคนอื่นใช้ชื่อเขาเข้าระบบอยู่

## ➡️ ขั้นต่อไป (Next Step / Attack Path)

- ใช้เป็น **Persistence** ระยะสั้น (แค่ชั่วคราวก่อน DC reboot)
- ถ้าต้องการ persistence ถาวรกว่านี้ → ต้องทำ **[[Golden Ticket]]** แทน เพราะ Golden Ticket ไม่หายแม้ DC จะ reboot

## 🛡️ ร่องรอยที่ทิ้งไว้ (Detection Notes)

- **Event ID 4673** (Sensitive Privilege Use) และ **Event ID 7045** (New service installed) — เกิดตอน inject เข้า lsass
- Antivirus/EDR ที่ monitor การแก้ไข memory ของ `lsass.exe` จับได้ไม่ยาก เพราะ inject เข้า process ระดับ system โดยตรง
- **DC ที่ถูก inject จะมี lsass.exe ใช้ RAM สูงกว่าปกติเล็กน้อย** (สัญญาณที่ดูยากแต่ตรวจจับได้)

## 💡 จุดที่ต้องระวัง / คำถามที่ชอบออกสอบ

- **ข้อจำกัดใหญ่ที่สุด — DC reboot = จบ:** Skeleton Key อยู่ใน **memory ล้วนๆ** ไม่ได้เขียนลงดิสก์ ดังนั้นถ้า DC ถูก reboot (ซึ่งเกิดขึ้นได้จาก Windows Update ทั่วไป) กุญแจผีก็หายทันที ต้อง inject ใหม่ทุกครั้ง — นี่คือเหตุผลที่มันเป็น **"Persistence ระดับชั่วคราว"** ไม่ใช่ถาวร
- คำถามฮิต: "Skeleton Key ต่างจาก Golden Ticket ยังไงในแง่ของ Persistence?" → ตอบได้เลยว่า

|                 | Skeleton Key                          | Golden Ticket                      |
| --------------- | ------------------------------------- | ---------------------------------- |
| **อยู่ที่ไหน**  | Memory ของ DC                         | ไฟล์/Memory ของผู้โจมตี            |
| **หายตอนไหน**   | DC reboot                             | ไม่หาย (10 ปีถ้าไม่เปลี่ยน krbtgt) |
| **ต้องการอะไร** | เข้าถึง DC โดยตรง                     | krbtgt hash                        |
| **วิธีใช้**     | login ด้วยรหัส `mimikatz` แทนรหัสจริง | inject ticket เข้า session         |

- **จุดที่คนพลาดบ่อย:** Skeleton Key **ใช้ได้กับ NTLM authentication เท่านั้น** — ถ้า environment บังคับใช้ Kerberos อย่างเดียว (เช่น Protected Users group) Skeleton Key จะ**ใช้ไม่ได้เลย** เพราะ Kerberos ไม่ส่ง plaintext password ผ่านไปให้ DC ตรวจ ต่างจาก NTLM ที่ DC ต้องตรวจรหัสผ่านเองทำให้ inject logic แก้ได้

---
