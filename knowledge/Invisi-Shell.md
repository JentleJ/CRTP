[OmerYa/Invisi-Shell: Hide your Powershell script in plain sight. Bypass all Powershell security features](https://github.com/OmerYa/Invisi-Shell)

## ต้องใช้เมื่อไหร่?
#BypassAMSI
- **ใช้เมื่อต้องการรัน PowerShell โดยไม่ให้ทิ้งร่องรอย (Stealth/Evasion):** ตอนมึงต้องรันสคริปต์สแกนหรือโจมตี AD (เช่น PowerView, BloodHound/SharpHound) บนเครื่องเหยื่อ แต่เครื่องนั้นเปิดระบบตรวจจับ Log ไว้แน่นหนา
    
- **ใช้หลบเลี่ยง AMSI หรือระบบดักจับพฤติกรรม:** ในคอร์สนี้ จะใช้ Invisi-Shell เป็นตัวช่วยให้รันคำสั่งโจมตีต่างๆ ในแล็บได้โดยไม่ถูกบล็อกหรือถูกบันทึกประวัติไว้

**Invisi-Shell (Bypass Logging/AMSI):**
```powershell
#With admin privileges
RunWithPathAsAdmin.bat

#With non-admin privileges:
RunWithRegistryNonAdmin.bat
```

Type exit from the new PowerShell session to complete the clean-up. ควย