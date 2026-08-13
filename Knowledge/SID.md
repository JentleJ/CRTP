**SID = Security Identifier** คือ "เลขประจำตัวประชาชน" ของทุก user และ group ใน AD

```
สมชาย  → S-1-5-21-111111-500
สมหญิง → S-1-5-21-111111-501
Domain Admins → S-1-5-21-111111-512
```

Windows ไม่ได้สนชื่อ "สมชาย" ครับ มันสนแค่ **SID** — เวลาจะเช็คสิทธิ์ มันเอา SID ไปเทียบกับ Access Control List ของไฟล์หรือ resource นั้น

เปรียบเหมือน: รปภ.ไม่ได้จำหน้าคน แต่จำ **เลขบัตรพนักงาน** แทน

---

### โครงสร้าง SID แกะได้เลย

```
S-1-5-21-[Domain Identifier]-[RID]
          └─ เฉพาะแต่ละ Domain    └─ ตรงนี้แหละ สำคัญ
```

**RID (Relative Identifier)** ของ group สำคัญๆ Microsoft กำหนดตายตัวไว้แล้ว ทุก AD ในโลกเหมือนกันหมด

```
Domain Admins    = RID 512  (ทุก Domain ในโลก)
Domain Users     = RID 513  (ทุก Domain ในโลก)
Enterprise Admins = RID 519 (ทุก Domain ในโลก)
```

เปรียบเหมือน: **เลขห้องประชุมผู้บริหารอยู่ที่ชั้น 512 ทุกสาขาทั่วโลก** — รู้แค่ว่าอาคารไหน (Domain Identifier) ก็ไปถึงได้เลย

RID ที่สำคัญ
519 = Enterprise Admins
512 = Domain Admins
516 = Domain Controllers
518 = Schema Admins
500 = Administrator