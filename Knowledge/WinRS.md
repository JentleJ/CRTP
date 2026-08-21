## มันคืออะไร?

WinRS ทำสิ่งเดียวกับ PowerShell Remoting เลย คือ **รันคำสั่งบนเครื่องอื่น** แต่เงียบกว่ามาก

เปรียบเหมือน — PowerShell Remoting คือโทรหาเพื่อนแบบ **วิดีโอคอล** (มีคนเห็นเยอะ) แต่ WinRS คือ **ส่ง SMS** เงียบๆ ไม่มีใครสังเกต

---

## ทำไมถึงเงียบกว่า?

PowerShell Remoting มีการบันทึก Log หลายชั้น เช่น

- Script Block Logging
- PowerShell Transcription

**WinRS ไม่ผ่านระบบพวกนั้น** ใช้ช่องทางเดียวกัน (Port 5985) แต่หลบ Log ได้

---

## วิธีใช้

```cmd
# รูปแบบพื้นฐาน
winrs -r:dcorp-adminsrv cmd.exe

# ระบุ user/pass ด้วย
winrs -r:dcorp-adminsrv -u:dcorp\administrator -p:Pass@123 cmd.exe
```

> `-r` = remote (เครื่องปลายทาง) `-u` = username `-p` = password

---

## สรุปเปรียบเทียบ

| -                | PowerShell Remoting | WinRS      |
| ---------------- | ------------------- | ---------- |
| Port             | 5985                | 5985       |
| ถูก Log          | ✅ เยอะ              | ❌ น้อยกว่า |
| Built-in Windows | ✅                   | ✅          |
| ใช้งานง่าย       | ✅                   | ✅          |

---

