## 🎯 อยู่ที่ขั้นตอนไหน (Attack Phase)
- **Persistence** — ท่านี้คือหนึ่งในท่า persistence ที่ **ซ่อนเก่งที่สุดใน AD** เพราะมันใช้กลไกที่ Windows สร้างมาเองตั้งแต่แรก ไม่ใช่ของที่แฮกเกอร์สร้างขึ้น
- เปรียบเทียบ: ลองนึกภาพว่าในโรงแรมมี **"แม่แบบกฎของห้อง VIP"** เก็บไว้ที่แผนกส่วนกลาง (AdminSDHolder) — ทุกๆ ชั่วโมง มีพนักงานชื่อ **SDProp** เดินรอบโรงแรม แล้ว**ก็อปกฎจากแม่แบบนี้ไปทับกฎของห้อง VIP ทุกห้อง** ไม่ว่าใครจะแก้กฎห้อง VIP ไปยังไง พนักงาน SDProp ก็จะ reset กลับมาตาม "แม่แบบ" นี้ทุกชั่วโมง

  ถ้าคุณ**แอบแก้ "แม่แบบ"** (AdminSDHolder) ให้ตัวเองมีสิทธิ์เพิ่ม — อีก 60 นาทีต่อมา SDProp จะ**เอาสิทธิ์ที่คุณแอบใส่ไว้แพร่กระจายไปยัง account สำคัญทุกตัวในโดเมนโดยอัตโนมัติ** แล้วยังคงเป็นแบบนั้นทุกชั่วโมงไปเรื่อยๆ ตลอดกาล

> 💡 **AdminSDHolder คืออะไรในชีวิตจริง:** เป็น **container object พิเศษ** ที่อยู่ใน `CN=AdminSDHolder,CN=System,DC=corp,DC=local` — มีหน้าที่เป็น "ต้นแบบ ACL" (สิทธิ์การเข้าถึง) ของ **protected accounts ทั้งหมด** ในโดเมน เช่น Domain Admins, Enterprise Admins, Administrators, krbtgt ฯลฯ

## 🔑 เงื่อนไขที่ต้องมี (Prerequisites)
- [ ] สิทธิ์ที่ต้องมี: **Domain Admin** (เพื่อแก้ไข ACL บน AdminSDHolder object ได้)
- [ ] เครื่องมือที่ต้องมี: PowerView
- [ ] ไม่ต้องรอ: ถ้าอยากให้มีผลทันทีไม่ต้องรอ 60 นาที สามารถบังคับรัน SDProp ได้เองด้วย

> 💡 **SDProp คืออะไร:** ย่อมาจาก **Security Descriptor Propagator** — เป็น background task ที่ Windows รันทุก **60 นาที** อัตโนมัติ มีหน้าที่ copy ACL จาก AdminSDHolder ไปทับ ACL ของ protected accounts ทุกตัว — นี่คือเหตุผลว่าทำไมแม้ admin จะแก้ permission ของ Domain Admin account คนหนึ่งไป พอครบชั่วโมงมันก็ reset กลับมาเองเสมอ

## ⚔️ คำสั่งโจมตี (Attack Command)

**ขั้นที่ 1: เพิ่มสิทธิ์ให้ตัวเองบน AdminSDHolder object**
```powershell
# ให้ user "hacker" มีสิทธิ์ GenericAll บน AdminSDHolder
Add-DomainObjectAcl -TargetIdentity 'CN=AdminSDHolder,CN=System,DC=corp,DC=local' -PrincipalIdentity hacker -Rights All
```
> นี่คือการ**แก้ "แม่แบบ"** ให้ระบุว่า user `hacker` มีสิทธิ์ทำทุกอย่างกับ protected accounts — แต่ยังไม่มีผลทันที ต้องรอ SDProp วิ่งก่อน

**ขั้นที่ 2 (ไม่บังคับ): บังคับให้ SDProp รันทันทีโดยไม่ต้องรอ 60 นาที**
```powershell
# บังคับรัน SDProp ทันที
Invoke-SDPropagator -showProgress -timeoutMinutes 1
```

**ขั้นที่ 3: ตรวจสอบว่าสิทธิ์แพร่ไปยัง Domain Admins group แล้วหรือยัง**
```powershell
Get-DomainObjectAcl -Identity 'Domain Admins' -ResolveGUIDs | Where-Object {$_.SecurityIdentifier -match 'hacker'}
```

**ขั้นที่ 4: ใช้สิทธิ์ที่ได้มา (เช่น เพิ่มตัวเองเข้า Domain Admins)**
```powershell
Add-DomainGroupMember -Identity 'Domain Admins' -Members 'hacker'
```

## ✅ ผลลัพธ์ที่ได้ (What You Get)
- user `hacker` มีสิทธิ์ **GenericAll** (ทำได้ทุกอย่าง) บน **protected accounts ทุกตัวในโดเมน** โดยอัตโนมัติ
- สิทธิ์นี้ **ต่ออายุตัวเองทุก 60 นาที** ผ่าน SDProp — แม้ admin จะลบออกไป อีก 60 นาทีก็กลับมาใหม่ ตราบใดที่ AdminSDHolder ยังไม่ถูกแก้กลับ
- เปรียบเทียบ: เหมือนคุณ**แก้แม่พิมพ์** ไม่ใช่แก้ตัวสินค้า — ต่อให้คนอื่นทำลายสินค้าไป แม่พิมพ์ก็ผลิตชิ้นใหม่ออกมาแบบเดิมอยู่ดี

## ➡️ ขั้นต่อไป (Next Step / Attack Path)
- มีสิทธิ์ GenericAll บน Domain Admins แล้ว → เพิ่มตัวเองเข้า group ได้ทันที
- ใช้เป็น **Persistence ระยะยาว** ควบคู่กับ **[[Golden Ticket]]** — เพราะถึงแม้ admin จะเปลี่ยน krbtgt hash ทำให้ Golden Ticket เสีย แต่สิทธิ์จาก AdminSDHolder ก็ยังอยู่ให้คุณสร้าง Golden Ticket ใหม่ได้อีก

## 🛡️ ร่องรอยที่ทิ้งไว้ (Detection Notes)
- การแก้ไข ACL บน `CN=AdminSDHolder` object เป็น event ที่เกิดน้อยมากในสภาพแวดล้อมปกติ — **Event ID 5136** (Directory Service object was modified) จับได้ถ้า SIEM monitor อยู่
- การตรวจสอบ AdminSDHolder ACL เป็นประจำเป็นสิ่งที่ Blue Team ควรทำ แต่ในทางปฏิบัติ **มักถูกมองข้ามเพราะอยู่ใน System container ที่ไม่ค่อยมีคนสนใจ**

## 💡 จุดที่ต้องระวัง / คำถามที่ชอบออกสอบ

- **คำถามฮิตที่สุด:** "protected accounts คือ account อะไรบ้างที่ AdminSDHolder ดูแล?" → ตอบได้เลยว่า:
  - Domain Admins
  - Enterprise Admins
  - Schema Admins
  - Administrators
  - Account Operators
  - Backup Operators
  - Print Operators
  - Server Operators
  - Domain Controllers
  - krbtgt

- **จุดที่คนพลาดบ่อยในข้อสอบ:** SDProp รันทุก **60 นาที** ไม่ใช่ทันที — ถ้าข้อสอบถามว่า "ทำ AdminSDHolder abuse แล้ว สิทธิ์มีผลทันทีไหม?" → **ไม่ทันที ต้องรอ 60 นาที หรือบังคับรัน SDProp เอง**

- **ทำไม AdminSDHolder ถึงเป็น Persistence ที่ดีกว่าเพียงแค่ "เพิ่มตัวเองเข้า Domain Admins"?**

| วิธี | ถ้า admin ลบออก |
|---|---|
| เพิ่มตัวเองเข้า Domain Admins ตรงๆ | หายทันที ต้องทำใหม่ |
| AdminSDHolder abuse | อีก 60 นาที SDProp คืนสิทธิ์ให้อัตโนมัติ ไม่รู้จบ |

---

**ภาพรวม Persistence ครบทั้งหมดที่เรียนมา:**

```
ยึด Domain Admin ได้แล้ว
        │
        ├──> Skeleton Key     → ชั่วคราว (หายตอน reboot)
        │
        ├──> Golden Ticket    → ถาวร 10 ปี (แต่หายถ้าเปลี่ยน krbtgt 2 ครั้ง)
        │
        └──> AdminSDHolder    → ถาวร + ต่ออายุตัวเองทุก 60 นาที
                                 (ยากลบที่สุด เพราะ SDProp คอยเอาคืนให้)
```

อยากเรียนต่อเรื่องไหนครับ? แนะนำ **ACL Abuse** (GenericWrite, WriteDACL, ForceChangePassword) เพราะสิทธิ์พวกนี้คือสิ่งที่คุณได้มาจาก AdminSDHolder และเอาไปใช้โจมตีต่อได้อีกเพียบ หรือจะข้ามไป **Kerberoasting** ก็ได้ครับ