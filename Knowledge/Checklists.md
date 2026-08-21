# 🗺️ Active Directory Security Checklist

_แผนที่กันหลงทาง — ใช้เช็คทีละข้อ ถามทีละหัวข้อได้เลย_

---

## Phase 0: รู้จักบ้านหลังนี้ก่อน (Recon พื้นฐาน)

- [ ] รู้ชื่อ Domain / Forest / Domain Controller อยู่ที่ไหน
- [ ] มี Domain กี่อัน มี Trust เชื่อมกับ Domain อื่นไหม
- [ ] เก็บรายชื่อ Users, Groups, Computers ทั้งหมด
- [ ] เครื่องไหนเป็น OS เก่า (Windows Server 2008/2012 legacy) บ้าง

## Phase 1: ประตูบ้านล็อกแน่นแค่ไหน (Authentication Weakness)

- [ ] Kerberoasting — มี Service Account ตั้งพาสเวิร์ดอ่อนไหม
- [ ] AS-REP Roasting — มี User ที่ปิด "Pre-Authentication" ไหม
- [ ] Password Spraying — Password Policy หลวมไหม
- [ ] LLMNR / NBT-NS ยังเปิดอยู่ไหม (แอบดักฟังในเครือข่ายได้)

## Phase 2: ใครถือกุญแจสำรองบ้าง (ACL & Delegation)

- [ ] ACL ผิดพลาด — มีใครมีสิทธิ์แก้ไข Object คนอื่นโดยไม่ควร (GenericAll, WriteDACL ฯลฯ)
- [ ] Unconstrained Delegation ตั้งไว้ที่เครื่องไหนบ้าง
- [ ] Constrained Delegation ตั้งค่าถูกไหม
- [ ] Resource-Based Constrained Delegation (RBCD)

## Phase 3: กฎบ้านและแม่บ้านทุกเครื่อง (GPO & Local Admin)

- [ ] GPO ที่แก้ไขได้โดยคนที่ไม่ควรแก้
- [ ] Local Admin password ซ้ำกันหลายเครื่องไหม (password reuse)
- [ ] ติดตั้ง LAPS หรือยัง

## Phase 4: บัตรประจำตัวปลอม (AD Certificate Services)

- [ ] มี AD CS (Certificate Authority) ติดตั้งอยู่ไหม
- [ ] เช็ค Certificate Template ที่ตั้งค่าผิดพลาด (ESC1–ESC8)

## Phase 5: เส้นทางสู่ห้องเก็บกุญแจใหญ่ (Privilege Escalation Path)

- [ ] ใช้ BloodHound หาเส้นทางสู่ Domain Admin
- [ ] ใครอยู่ใน Domain Admins / Enterprise Admins บ้าง
- [ ] เช็ค Nested Group Membership (กลุ่มซ้อนกลุ่ม)

## Phase 6: ยึดบ้านแล้วจะอยู่ยาวไงไม่ให้โดนไล่ (Domain Dominance)

- [ ] DCSync
- [ ] Golden Ticket / Silver Ticket
- [ ] Skeleton Key
- [ ] AdminSDHolder abuse

## Phase 7: เสริมเกราะให้บ้าน (Defense / Hardening)

- [ ] Tiering Model (Tier 0 / 1 / 2)
- [ ] Protected Users Group
- [ ] LAPS เปิดใช้งานครบทุกเครื่อง
- [ ] Logging & Monitoring — Event ID สำคัญที่ต้องดู
- [ ] ปิด Protocol เก่าที่ไม่ปลอดภัย (NTLM, LLMNR)

---

💡 **วิธีใช้:** ถามผมทีละข้อ เช่น "อธิบาย Kerberoasting แบบง่ายๆ" แล้วผมจะเปรียบเทียบกับชีวิตจริงให้เข้าใจ จากนั้นค่อยติ๊กเช็คลิสต์ไปเรื่อยๆ ครับ'