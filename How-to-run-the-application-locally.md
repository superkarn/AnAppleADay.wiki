## Set environment to Development
Run the following command to set environment variable ASPNETCORE_ENVIRONMENT to "Development".  This is needed because running Entity Framework via Package Manager Console doesn't see the setting from project settings.

```Powershell
PM> $Env:ASPNETCORE_ENVIRONMENT = "Development"
```

## Set up databases
Run the following command from project `A3D.Api` and `A3D.Web` to use Entity Framework code behind to generate the databases.

```Powershell
PM> Update-Database
```
