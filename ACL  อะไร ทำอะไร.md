## GenericAll (FullControl)

### เป้าหมายเป็น User
├── Reset Password (เปลี่ยน password ได้เลย)
├── [[Targeted Kerberoasting - Set SPN]]
└── [[AS-REP Roasting]]

### เป้าหมายเป็น Group
├── Add ตัวเองเข้า group ได้เลย
└── Reset password of members

### เป้าหมายเป็น Computer
└── Resource-based Constrained Delegation (RBCD)

### เป้าหมายเป็น Domain Object
├── DCSync
└── AdminSDHolder Backdoor

### เป้าหมายเป็น GPO
└── GPO Abuse (GPOddity)

---

### GenericWrite

```
เป้าหมายเป็น User
├── Targeted Kerberoasting - Set SPN
└── Targeted Kerberoasting - AS-REPs

เป้าหมายเป็น Computer
└── Resource-based Constrained Delegation (RBCD)
```

---

### WriteDACL

```
เป้าหมายเป็น Domain Object
├── เพิ่มสิทธิ์ DCSync ให้ตัวเอง
└── เพิ่มสิทธิ์ FullControl ให้ตัวเอง

เป้าหมายเป็น GPO
└── GPO Abuse (GPOddity)
```

---

### WriteOwner

```
เปลี่ยน Owner ของ object เป็นตัวเอง
    │
    ▼
แล้วแก้ ACL ได้ตามใจ
    │
    ▼
ทำได้ทุกอย่างเหมือน WriteDACL
```

---

### ResetPassword

```
เป้าหมายเป็น User
└── Reset password ได้เลยโดยไม่ต้องรู้ password เดิม
```

---

### WriteMembers

```
เป้าหมายเป็น Group
└── เพิ่ม/ลบ member ใน group ได้
    เช่น เพิ่มตัวเองเข้า Domain Admins
```

---

### AllExtendedRights

```
เป้าหมายเป็น Domain Object
└── DCSync ได้เลย

เป้าหมายเป็น User
└── Reset Password ได้เลย
```

---

### สรุปภาพรวม

```
อยากได้ DA เร็วที่สุด
→ หา GenericAll/WriteDACL บน Domain Object
→ เพิ่มสิทธิ์ DCSync ให้ตัวเอง
→ dump hash ทุกคนได้เลย 😈

อยากได้ password
→ หา GenericWrite บน User
→ Set SPN → Kerberoast → crack

อยากได้ persistence
→ หา GenericAll บน AdminSDHolder
→ SDPROP จะ copy สิทธิ์ให้อัตโนมัติทุก 60 นาที
```

---

ทำ format card ของ Persistence using ACLs ต่อเลยมั้ยครับ? 😊