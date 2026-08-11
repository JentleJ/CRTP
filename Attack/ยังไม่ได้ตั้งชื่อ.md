**กลุ่มที่ 1 — ข้ามจาก Child ไป Parent (ภายใน Forest เดียวกัน)**

```
dollarcorp → moneycorp
วิธีที่ 1 → ใช้ Trust Key
วิธีที่ 2 → ใช้ krbtgt Hash
```

**กลุ่มที่ 2 — ข้ามไป Forest อื่น**

```
dollarcorp → eurocorp
ใช้ Trust Key ข้ามไป
```

**กลุ่มที่ 3 — ข้ามผ่าน MSSQL Database Links**

```
dcorp-mssql → dcorp-sql1 → eu-sql
ข้ามได้แม้ต่าง Forest กัน!
```
