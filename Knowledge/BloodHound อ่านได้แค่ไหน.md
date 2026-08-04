### BloodHound อ่านได้แค่ไหน — ขึ้นอยู่กับ "คนเก็บข้อมูล" ครับ
### ก่อนอื่น BloodHound มี 2 ส่วน

```
1. SharpHound (Collector)  — ตัวเก็บข้อมูล วิ่งบนเครื่อง Windows
2. BloodHound (UI)         — ตัวแสดงผล รับข้อมูลจาก SharpHound มา Graph
```

BloodHound เองไม่ได้ "อ่าน" อะไรครับ — **SharpHound** ต่างหากที่วิ่งไปเก็บข้อมูล แล้วส่งให้ BloodHound วาด Graph

---

### SharpHound อ่านได้แค่ไหน?

#### ตอบสั้นๆ: **อ่านได้เท่าที่ Account ที่ run มันมีสิทธิ์เข้าถึง**

```
Run ด้วย User ธรรมดาใน Domain A
→ เก็บข้อมูลได้แค่ Domain A

Run ด้วย Domain Admin ใน Domain A
→ เก็บได้ทั้ง Domain A + Child Domain ของ A

Run ด้วย Enterprise Admin
→ เก็บได้ทั้ง Forest
```


Attacker ใช้ BloodHound เพื่อ: → หา Path สั้นที่สุด จาก user ที่มีอยู่ → Domain Admin → หา Account ที่ตั้ง Delegation ผิด → หา ACL ที่ misconfigure → วางแผน Lateral Movement ข้าม Domain