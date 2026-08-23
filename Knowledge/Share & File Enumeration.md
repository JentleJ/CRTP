[[PowerView]]
#### 📂 การค้นหา File Server, Shares และไฟล์สำคัญ

```powershell
# ค้นหาเครื่องเซิร์ฟเวอร์ทั้งหมดในโดเมนที่ทำหน้าที่เป็น File Server
Get-NetFileServer

# สแกนหาโฟลเดอร์แชร์ (Network Shares) บนโฮสต์ทั้งหมดในโดเมนปัจจุบัน
Invoke-ShareFinder -Verbose

# ค้นหาไฟล์สำคัญหรือไฟล์สุ่มเสี่ยง (Sensitive Files) บนคอมพิวเตอร์ในโดเมน
Invoke-FileFinder -Verbose

Invoke-ShareFinder -CheckShareAccess
```
_อธิบาย:_
- `Get-NetFileServer`: ใช้ค้นหาและระบุรายชื่อเซิร์ฟเวอร์ที่มีบทบาทเป็น File Server ภายในโดเมน
- `Invoke-ShareFinder`: สแกนหาโฟลเดอร์แชร์บนโฮสต์ต่างๆ ในโดเมนเพื่อดูว่ามีแชร์ใดเปิดอยู่บ้าง
- `Invoke-FileFinder`: ทำการค้นหาไฟล์ที่มีข้อมูลสำคัญหรือข้อมูลลับที่อาจถูกบันทึกทิ้งไว้บนเครื่องในโดเมน

---

[[PowerHuntShares]]

โมดูลสำหรับทำวิเคราะห์และตรวจสอบ SMB Shares แบบอัตโนมัติ ซึ่งสามารถสำรวจโฟลเดอร์แชร์ ไฟล์สำคัญ สิทธิ์การเข้าถึง (ACLs) พร้อมสร้างรายงานสรุปในรูปแบบ HTML และแผนภาพความเชื่อมโยง (ShareGraph)

#### 🔍 การสแกนหาโฟลเดอร์แชร์และวิเคราะห์สิทธิ์

```powershell
# รันการสำรวจ SMB Shares ตามรายชื่อเครื่องเป้าหมาย และส่งออกรายงานไปยังไดเรกทอรีที่กำหนด
Invoke-HuntSMBShares -NoPing -OutputDirectory C:\AD\Tools -HostList C:\AD\Tools\servers.txt
```
_อธิบาย:_
- **`-NoPing`**: ข้ามการส่ง ICMP Ping ไปยังเครื่องเป้าหมายเพื่อหลีกเลี่ยงการถูกตรวจจับ
- **`-OutputDirectory`**: กำหนดไดเรกทอรีสำหรับบันทึกผลลัพธ์และรายงาน HTML
- **`-HostList`**: ระบุไฟล์ข้อความที่บรรจุรายชื่อเครื่องเป้าหมายที่ต้องการสแกน

📌 **ข้อแนะนำด้าน OPSEC (Operational Security):** ในไฟล์ `servers.txt` จะไม่มีการใส่รายชื่อของ Domain Controller (DC) รวมอยู่ด้วย เพื่อลดการเกิด Log และป้องกันการถูกตรวจจับการสแกนบนเครื่อง DC

---