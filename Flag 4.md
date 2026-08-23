### Trust Direction for the trust between dollarcorp.moneycorp.local and eurocorp.local

```powershell
# run invishell and import powerview.ps1
Get-ForestDomain | select Name, Parent
Geyt-DomainTrust | select SourceName, TargetName, TrustDirection, TrustAttributes
```
![[Pasted image 20260823134537.png]]

>[!success] Bidirectional