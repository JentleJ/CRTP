**Enumerate following for the dollarcorp domain:**
**List all the OUs**
```powershell
Get-DomainOU 
```

**List all the computers in the DevOps OU**
```powershell
Get-DomainComputer | ?{$_.DistinguishedName -match "DevOps"} 
```
> DCORP-CI

**List the GPOs** 
```
Get-DomainGPO
```

**Enumerate GPO applied on the DevOps OU**
```powershell
Get-DomainOU -Identity "DevOps" | select gplink

Get-DomainGPO -Identity "{0BF8D01C-1F62-4BDC-958C-57140B67D147}"
```
>DevOps Policy

**Enumerate ACLs for the Applocker and DevOps GPO**
Applocker
```powershell
Get-DomainObjectAcl -Identity "Applocker" -ResolveGUIDs
```
>

DevOps GPO
```powershell
Get-DomainObjectAcl -Identity "DevOps Policy" -ResolveGUIDs
```
>