## Pure Powershell XML-RPC library

Note: This information is draft.

1. Download the PSXmlRpcClient module from here https://github.com/PaperCutSoftware/PSXmlRpcClient

2. You can then write some code like this

```pwsh
Import-Module .\PSXmlRpcClient\PSXmlRpcClient -Force

$appServer= $([uri]"http://localhost:9191/rpc/api/xmlrpc")

$auth="xtoken"

try {
     $r = Invoke-XmlRpcRequest -ServerUri $appServer  -MethodName  "api.getConfigValue"  -Params $($auth, "auth.webservices.auth-token")
     if ($r.faultCode -and  $r.faultstring ) {
         throw $r.faultstring
     }
}

catch { Write-Error -message $r.faultstring }

finally { Write-Host $r }
```

## Powershell Binary lib installation information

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



