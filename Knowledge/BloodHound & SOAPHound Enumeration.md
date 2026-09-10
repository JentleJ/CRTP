[[BloodHound]] (SharpHound Collector)

เครื่องมือวิเคราะห์ความสัมพันธ์ด้วยทฤษฎีกราฟ (Graph Theory) เพื่อหาเส้นทางที่สั้นที่สุดในการยึดสิทธิ์ Domain Admin โดยตัวรวบรวมข้อมูลหลักคือ **SharpHound**

#### 🔍 การเก็บรวบรวมข้อมูลแบบทั่วไป (All Methods)

```powershell
# รัน SharpHound ผ่าน Loader.exe เพื่อรวบรวมข้อมูลทั้งหมดในโดเมน
C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SharpHound\SharpHound.exe -args --collectionmethods All
```

```powershell
C:\AD\Tools\Loader.exe -Path C:\AD\Tools\sharphound\SharpHound.exe -args --collectionmethods All --outputdirectory C:\AD\Tools\BHOutput
```
_อธิบาย:_
- **`--collectionmethods All`**: ดึงข้อมูลทุกแง่มุมในระบบ เช่น Users, Groups, Sessions, ACLs, Trusts, GPOLocalGroup ฯลฯ
- ข้อมูลที่ได้จะถูกนำไปอัปโหลดเข้าตัว BloodHound GUI (หรือ BloodHound CE) เพื่อวิเคราะห์โหนดและเส้นทาง

#### 🥷 การเก็บรวบรวมข้อมูลแบบหลบเลี่ยงการตรวจจับ (Stealthy Collection)

```powershell
# รวบรวมข้อมูลโดยตัดวิธียอดนิยมที่สร้าง Log สุ่มเสี่ยง (Noisy Methods) ออกไป
C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SharpHound\SharpHound.exe -args --collectionmethods Group,GPOLocalGroup,Session,Trusts,ACL,Container,ObjectProps,SPNTargets --excludedcs
```

```powershell
# เอา noisy methods ออก
C:\AD\Tools\Loader.exe -Path C:\AD\Tools\SharpHound\SharpHound.exe -args --collectionmethods Group,GPOLocalGroup,Session,Trusts,ACL,Container,ObjectProps,SPNTargets,CertServices --excludedcs
```

_อธิบาย:_

- **`--collectionmethods ...`**: กำหนดเฉพาะวิธีที่ไม่เสียงดัง โดยตัดวิธีการสแกนอย่าง RDP, DCOM, PSRemote และ LocalAdmin ออก
- **`--excludedcs`**: ละเว้นการดึงข้อมูลบางประเภทจากเครื่อง Domain Controller เพื่อลดโอกาสถูกตรวจจับ
- _(หมายเหตุ: หากใช้งานกับ BloodHound Legacy ให้ตัด `CertServices` ออกจากรายการ)_

---

[[SOAPHound]]

เครื่องมือเก็บข้อมูล BloodHound ที่มีความแนบเนียนสูง (Stealth) โดยสื่อสารผ่าน **Active Directory Web Services (ADWS - Port 9389)** แทนการส่งคิวรี LDAP แบบปกติ ทำให้ลดการเกิด Alert บนระบบตรวจจับอย่าง MDI (Microsoft Defender for Identity)

#### ⚡ ขั้นตอนการสร้าง Cache และรวบรวมข้อมูล

```powershell
# ขั้นตอนที่ 1: สร้าง Cache ข้อมูลวัตถุพื้นฐานในโดเมน
SOAPHound.exe --buildcache -c C:\AD\Tools\cache.txt

# ขั้นตอนที่ 2: ดึงข้อมูลและแปลงให้อยู่ในรูปแบบที่ BloodHound รองรับ
SOAPHound.exe -c C:\AD\Tools\cache.txt --bhdump -o C:\AD\Tools\bloodhound-output --nolaps
```

```powershell
# Step 1: build cache ก่อน
SOAPHound.exe --buildcache -c C:\AD\Tools\cache.txt

# Step 2: collect แบบ BloodHound compatible
SOAPHound.exe -c C:\AD\Tools\cache.txt --bhdump -o C:\AD\Tools\bloodhound-output --nolaps
```

_อธิบาย:_
- **`--buildcache`**: รวบรวมข้อมูลวัตถุทั้งหมดครั้งเดียวเพื่อลดจำนวน LDAP Query
- **`--bhdump`**: บันทึกข้อมูลออกมาเป็นไฟล์ JSON สำหรับนำไป Import เข้า BloodHound
- **`--nolaps`**: ข้ามการดึงข้อมูล LAPS เพื่อเน้นความแนบเนียนและรวดเร็ว

---

