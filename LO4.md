**Enumerate all domains in the moneycorp.local forest.**
```powershell
Get-ForestDomain -Forest moneycorp.local
```

**Map the trusts of the dollarcorp.moneycorp.local domain.**
```powershell
Get-DomainTrust -Domain dollarcorp.moneycorp.local
```

**Map External trusts in moneycorp.local forest.**
```powershell
Get-DomainTrust | ?{$_.TrustAttributes -eq "FILTER_SIDS"}
```

**Identify external trusts of dollarcorp domain. Can you enumerate trusts for a trusting forest?**
```powershell
Get-DomainTrust -Domain eurocorp.local
```