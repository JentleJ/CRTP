1. เครื่องมือเกี่ยวกับการ Evasion และ Obfuscation ที่มีการพูดถึงในสไลด์

- **Invisi-Shell**: เครื่องมือที่ใช้สกัดกั้นระบบบันทึก Log และการตรวจสอบของ PowerShell (Bypass logging/AMSI) โดยการใช้ CLR Profiler API เข้าไปทำการ Hook ตัว .NET assemblies.
- **DefenderCheck**: เครื่องมือตรวจสอบไฟล์สคริปต์หรือไบนารี เพื่อระบุส่วนของโค้ดหรือสตริงที่ติด Signature ของ Windows Defender.
- **ByteToLineNumber.ps1**: สคริปต์ PowerShell ที่ใช้ระบุบรรทัดของโค้ดที่มีปัญหาจากค่า Hex Offset ที่ได้จาก DefenderCheck.
- **Codecepticon**: เครื่องมือสำหรับทำ Source Code Obfuscation เพื่อหลบเลี่ยง Signature ของระบบป้องกันภัยคุกคาม โดยการเปลี่ยนชื่อโครงสร้างต่างๆ ของ .NET ซอร์สโค้ด เช่น namespaces, classes, variables รวมถึงการเขียนข้อความสตริงใหม่ด้วยการเข้ารหัส XOR.
- **ConfuserEx**: โปรแกรมช่วยทำ Obfuscation ให้กับไฟล์ที่คอมไพล์เสร็จเรียบร้อยแล้ว (Compiled Binary) โดยตั้งค่า Preset เป็นระดับ "Maximum" เพื่อให้ระบบแอนตี้ไวรัสจับลายเซ็น (Signature) ไม่ได้.
- **NetLoader (Loader.exe)**: เครื่องมือที่ใช้ส่งมอบและสั่งรันตัว Payload จากระยะไกลหรือผ่านพาธไฟล์ โดยการโหลดเข้าทำงานบนหน่วยความจำตรงๆ (In-memory execution) พร้อมพ่วงกลไกช่วยทำการ Patch ระบบ AMSI และ ETW ไปพร้อมกันในระหว่างรันคำสั่ง.
- **MiniDumpDotNet (minidumpdotnet.dll)**: ไลบรารีที่เขียนเลียนแบบคำสั่งดัมพ์เมมโมรีมาตรฐาน เพื่อหลีกเลี่ยงการเรียกใช้ API `MiniDumpWriteDump` ของระบบตรงๆ ที่มักจะโดนระบบ EDR บล็อก.
- **SOAPHound**: เครื่องมือเก็บข้อมูล AD (Recon) ผ่านพอร์ต Active Directory Web Services (ADWS พอร์ต 9389) เพื่อหลบเลี่ยงการถูกตรวจจับด้านทราฟฟิกเครือข่ายของ LDAP คิวรีโดยระบบ MDI.

---

2. เครื่องมือที่สไลด์ระบุให้เราทำ Obfuscate เอง

- **Rubeus**: สไลด์มีกระบวนการสาธิตแบบเป็นขั้นตอนในการทำ Obfuscate ด้วยตนเอง โดยเริ่มตั้งแต่การนำซอร์สโค้ดโปรเจกต์ (`Rubeus.sln`) ไปพรางโครงสร้างผ่าน **Codecepticon** และเมื่อคอมไพล์เสร็จเรียบร้อยแล้ว ก็นำไฟล์ไบนารีไปทำ Obfuscate ผ่านทางอินเตอร์เฟส GUI ของ **ConfuserEx** ก่อนรันงานจริง.
- **PowerUp.ps1**: ไม่ได้ใช้วิธี Obfuscate ทั้งไฟล์ แต่ใช้วิธีทำ **Script Modification** โดยนำไฟล์สคริปต์ไปสแกนหาจุดที่ติด Signature ด้วย DefenderCheck และค้นหาพิกัดบรรทัดด้วยสคริปต์ ByteToLineNumber.ps1 จากนั้นทำการลบบล็อกรหัส Base64 ของตัว unpatched service binary (ที่อยู่ภายในฟังก์ชัน `Write-ServiceBinary`) ออกไปเพื่อให้ไฟล์ส่วนที่เหลือนั้นกลายเป็นมิตรกับ Defender.

---

3. เครื่องมือที่ระบุว่า "ทำการ Obfuscate มาให้แล้ว"

ในเอกสารระบุไว้ว่ามีเครื่องมือ **2 ตัว** ที่ผ่านกระบวนการ Obfuscate เพื่อหลบเลี่ยงการสแกนของระบบความปลอดภัยมาให้แล้วตั้งแต่แรก ได้แก่:

1. **NetLoader (****Loader.exe****)**: ในหัวข้อ Payload Delivery ระบุไว้อย่างชัดเจนว่าผู้เรียนจะใช้งาน NetLoader เวอร์ชันที่ผ่านการทำ Obfuscated ด้วย **Codecepticon** (ในเอกสารพิมพ์ผิดเป็น Codeception) และ **ConfuserEx** เรียบร้อยแล้วเพื่อใช้บายพาส Windows Defender.
2. **MiniDumpDotNet (****minidumpdotnet.dll****)**: ในหัวข้อการหลบเลี่ยงระบบ MDE สำหรับการทำ LSASS Dump ระบุว่าในเครื่องแล็บจะมีไฟล์ไลบรารี MiniDumpDotnet เวอร์ชันที่มีการปรับแต่งแก้ไขมาให้แล้ว โดยได้มีการ **Obfuscate ชื่อคลาสและเมธอดต่างๆ** ตลอดจนเขียนฟังก์ชันสลับทิศทางอาร์เรย์ (`reverseArray()`) มาให้พร้อมใช้งานทันที.
