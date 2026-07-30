### Dot Sourcing
```powershell
. C:\AD\Tools\PowerView.ps1
```

### Import Module or Script
```powershell
Import-Module C:\AD\Tools\ADModule-master\Microsoft.ActiveDirectory.Management.dll
```

```powershell
Import-Module C:\AD\Tools\ADModule-master\ActiveDirectory\ActiveDirectory.psd1
```

### lists รายการคำสั่งที่อยู่ใน module นั้น
```powershell
Get-Command -Module <modulename>
```