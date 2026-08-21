### Flag 1
```powershell
Get-DomainGroupMember -Identity "Enterprise Admins" -Domain moneycorp.local 
```

### Flag 2
```powershell
Find-InterestingDomainAcl -ResolveGUIDs | ?{$_.IdentityReferenceName -match "RDPUsers"}
```

### Flag 3
```powershell
Get-DomainGPO | ?{$_.IdentityReferenceName -match "student"}
```

