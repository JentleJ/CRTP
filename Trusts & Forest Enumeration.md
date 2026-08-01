### 1. [[PowerView]] 

#### 🤝 การตรวจสอบความสัมพันธ์ระหว่างโดเมน (Domain Trust Mapping)

```powershell
# ดึงรายการความเชื่อใจ (Trusts) ทั้งหมดของโดเมนปัจจุบัน
Get-DomainTrust

# ดึงรายการความเชื่อใจของโดเมนอื่นที่ระบุ
Get-DomainTrust -Domain us.dollarcorp.moneycorp.local
```

_อธิบาย:_ ใช้ระบุทิศทางความสัมพันธ์ (One-way / Two-way) และประเภทของ Trust ระหว่างโดเมนเป้าหมายกับโดเมนอื่น

#### 🌲 การสำรวจโครงสร้างฟอเรสต์ (Forest Mapping)

```powershell
# ดึงรายละเอียดทั่วไปของฟอเรสต์ปัจจุบัน
Get-Forest

# ดึงรายละเอียดของฟอเรสต์อื่นที่ระบุ
Get-Forest -Forest eurocorp.local

# ดึงรายชื่อโดเมนทั้งหมดที่อยู่ในฟอเรสต์ปัจจุบัน
Get-ForestDomain

# ดึงรายชื่อโดเมนทั้งหมดในฟอเรสต์อื่น
Get-ForestDomain -Forest eurocorp.local

# ดึงรายชื่อเซิร์ฟเวอร์ที่เป็น Global Catalog ทั้งหมดในฟอเรสต์
Get-ForestGlobalCatalog
Get-ForestGlobalCatalog -Forest eurocorp.local

# ดึงข้อมูลการทำ Forest Trust (ความสัมพันธ์ระดับฟอเรสต์)
Get-ForestTrust
Get-ForestTrust -Forest eurocorp.local
```

_อธิบาย:_
- **`Get-Forest` / `Get-ForestDomain`**: สำรวจขอบเขตความปลอดภัยระดับฟอเรสต์และรายชื่อโดเมนลูก/ในเครือ
- **`Get-ForestGlobalCatalog`**: หาเซิร์ฟเวอร์เก็บข้อมูลส่วนกลาง (Global Catalog) สำหรับค้นหาวัตถุข้ามโดเมน
- **`Get-ForestTrust`**: ตรวจสอบความสัมพันธ์ Trust ระหว่างฟอเรสต์ต่างระบบ

---

### 2. Active Directory PowerShell Module ([[AD Module]])

การใช้ Commandlet มาตรฐานของ Microsoft เพื่อตรวจสอบ Trust และ Forest

#### 🤝 การตรวจสอบ Domain Trust

```powershell
# ดึงรายการ Trust ทั้งหมดของโดเมนปัจจุบัน
Get-ADTrust

# ดึงรายการ Trust ของโดเมนอื่นที่ระบุ
Get-ADTrust -Identity us.dollarcorp.moneycorp.local
```

_อธิบาย:_ คำสั่งดึงข้อมูลความสัมพันธ์ Trust ระหว่างโดเมนผ่าน AD Module

#### 🌲 การสำรวจโครงสร้างฟอเรสต์ (Forest Mapping)

```powershell
# ดึงรายละเอียดฟอเรสต์ปัจจุบัน
Get-ADForest

# ดึงรายละเอียดของฟอเรสต์อื่น
Get-ADForest -Identity eurocorp.local

# ดึงรายชื่อโดเมนทั้งหมดในฟอเรสต์
(Get-ADForest).Domains

# ดึงรายชื่อ Global Catalog ทั้งหมดในฟอเรสต์
Get-ADForest | select -ExpandProperty GlobalCatalogs

# ตรวจสอบความสัมพันธ์ Forest Trust
Get-ADTrust -Filter 'msDS-TrustForestTrustInfo -ne "$null"'
```

_อธิบาย:_ ใช้ตรวจสอบโครงสร้างฟอเรสต์ โดเมนสมาชิก Global Catalog และ Forest Trust ด้วยโมดูลมาตรฐาน

---
