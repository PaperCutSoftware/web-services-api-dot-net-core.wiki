## Powershell installation information

https://docs.microsoft.com/en-us/powershell/module/packagemanagement/?view=powershell-6


https://stackoverflow.com/questions/3079346/how-to-reference-net-assemblies-using-powershell


https://www.red-gate.com/simple-talk/sysadmin/powershell/managing-packages-using-windows-powershell/

Note from @Joffcom

```
Add-Type -Path "$dllPath\ServerCommandProxy.dll"
Add-Type -Path "$dllPath\CookComputing.XmlRpcV2.dll"
$api = New-Object PaperCut.ServerCommandProxy($papercutHost, $papercutPort, $authToken);

# Get user count
$userCount = $api.getTotalUsers()
```



