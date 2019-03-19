## Set environment to Development
Run the following command to set environment variable ASPNETCORE_ENVIRONMENT to "Development".  
```Powershell
PM> $Env:ASPNETCORE_ENVIRONMENT = "Development"
```

## Set up databases
### A3D.Authentication
```Powershell
PS> cd <path-to-A3D.Authentication>
PS> dotnet ef database update
```

### A3D.Application
```Powershell
PS> cd <path-to-A3D.Library>
PS> dotnet ef migrations add InitialCreate --startup-project "../A3D.Api" --output-dir "Data/Migrations"
PS> dotnet ef database update --startup-project ../A3D.Api
```
