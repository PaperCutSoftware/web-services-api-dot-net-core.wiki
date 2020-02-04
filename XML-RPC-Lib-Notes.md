## Possible .NET Core XML-RPC Libraries


| Name | URL | Comments |
|------|-----|----------|
|Kveer.XmlRPC | https://www.nuget.org/packages/Kveer.XmlRPC/ | Recently updated, no changes to old code required (.NET Core port of Cook lib) |


NOTE: Developer will need to install the [.NET Core SDK](https://www.microsoft.com/net/download/),
which provides the `dotnet` command-line tool.

This example seems to work (tested with PaperCut NG 19.2.2 and .NET Core SDK 3.1 on Linux and Windows 10)

1. Install .NET Core (tested on 3.1)
2. `mkdir dot-net-test`
3. `cd dot-net-test/`
4. `dotnet new console`
5. `dotnet add package Kveer.XmlRPC --version 1.1.1`
6. Copy PaperCut supplied files into your project
    * Linux and MacOS `cp  ~papercut/server/examples/webservices/csharp/* .`
    * Windows `cp 'C:\Program Files\PaperCut MF\server\examples\webservices\csharp\*' .`
7. `mv Example.cs  Program.cs`
8. Fix build problems in ServerCommandProxy.cs

```
	/// <summary>
	///  Set the user to Auto Charge to Personal
	/// </summary>
	///
	/// <param name="username">
	///  The name of the user with the account to credit.
	/// </param>
	/// <param name="withPopupConfirmation">
	///	  If a popup confirmation is to be used (Optional. Defaults to false)
	///	</param>
	///
	public void SetUserAccountSelectionAutoChargePersonal(string username, bool withPopupConfirmation = false)  {
		_proxy.SetUserAccountSelectionAutoChargePersonal(_authToken, username, withPopupConfirmation);
	}
```
