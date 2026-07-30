#ิbypasspowershell
## Execution Policy คืออะไร?

- **ไม่ใช่ระบบความปลอดภัย (Not a security measure):** มันไม่ได้ถูกสร้างมาเพื่อป้องกันแฮกเกอร์ แต่ทำไว้เตือนผู้ใช้ธรรมดาไม่ให้เผลอไปกดรันสคริปต์แปลกปลอมเล่นโดยไม่ตั้งใจ

```powershell
powershell -ExecutionPolicy bypass
```
    
    - **ทำอะไร:** สั่งเปิด PowerShell ขึ้นมาใหม่โดยไม่สนใจว่านโยบายเครื่องจะบล็อกไว้ไหม (บล็อกการรันสคริปต์) เป็นวิธีคลาสสิกที่ใช้บ่อยที่สุด
        
```powershell
powershell -c <cmd>
```
    
    - **ทำอะไร:** ย่อมาจาก `-Command` ใช้สำหรับโยนคำสั่งหรือสคริปต์สั้นๆ เข้าไปรันตรงๆ โดยไม่ต้องเปิดหน้าต่าง Interactive ค้างไว้
        
```powershell
powershell -encodedcommand
```
    
    - **ทำอะไร:** รันคำสั่งที่ถูกแปลงเป็นรหัส Base64 (มักจะใช้ UTF-16LE)
        
    - **ใช้เมื่อไหร่:** หลบเลี่ยงตัวดักจับ (AV/EDR) หรือปัญหานโยบายความปลอดภัยที่ชอบบล็อกตัวอักษรบางประเภทตอนรันตรงๆ
        
```powershell
$env:PSExecutionPolicyPreference="bypass"
```
    
    - **ทำอะไร:** ตั้งค่า Environment Variable ของ Session ปัจจุบันให้ข้าม Policy ทันทีโดยไม่ต้องเปิด PowerShell ใหม่


### 15 ways to bypass PowerShell execution policy
https://www.netspi.com/blog/technical-blog/network-pentesting/15-ways-to-bypass-the-powershell-execution-policy/