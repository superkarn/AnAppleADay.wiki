## Setting environment to Development
Run the following to set environment variable ASPNETCORE_ENVIRONMENT to "Development".  This is needed because running Entity Framework via Package Manager Console doesn't see the setting from project settings.

```Powershell
PS> $Env:ASPNETCORE_ENVIRONMENT = "Development"
```