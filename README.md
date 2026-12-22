# Azunt.InstructionManagement

`Azunt.InstructionManagement` is a reusable .NET module for managing instruction templates with `Name`, `Content`, `Active`, `CreatedAt`, and `CreatedBy` fields.

This package follows the same structure as `Azunt.ConclusionManagement` and `Azunt.ReasonManagement`:

- `Azunt.InstructionManagement`: reusable class library/NuGet package
- `Azunt.SqlServer`: SQL Server Database Project containing the `Instructions` table
- `Azunt.Web`: Blazor Server test web app using EF Core In-Memory by default

## Supported frameworks

Build and pack the library with the .NET 11 SDK. The package includes all three targets. The sample Azunt.Web app runs on .NET 10.

| Target | EF Core / InMemory / SqlServer | Microsoft.Data.SqlClient |
| --- | --- | --- |
| net8.0 | 8.0.34 | 6.1.8 |
| net10.0 | 10.0.16 | 6.1.8 |
| net11.0 | 11.0.1 | 7.1.2 |

With the default registration, calls without a connection use the shared in-process InMemory store. Pass a stable name such as `InMemory:TenantA` on every call to isolate a tenant's test data. In SQL Server mode, calls use the configured connection unless a tenant connection string is supplied.

EF Core generates SQL at compatibility level 150 without altering the database. For connection-string authentication via Microsoft Entra ID with SqlClient 7, reference `Microsoft.Data.SqlClient.Extensions.Azure` in the host app.

From the repository root, run

```bash
dotnet pack src/Azunt.InstructionManagement/Azunt.InstructionManagement/Azunt.InstructionManagement.csproj -c Release
```

## Projects

```txt
src/Azunt.InstructionManagement
 ├─ Azunt.InstructionManagement.sln
 ├─ Azunt.InstructionManagement
 │  ├─ 00_Common
 │  ├─ 01_Models
 │  ├─ 02_Contracts
 │  ├─ 03_Repositories
 │  ├─ 04_Extensions
 │  ├─ 05_Enhancers
 │  └─ 06_Exporters
 ├─ Azunt.SqlServer
 │  └─ dbo/Tables/Instructions.sql
 └─ Azunt.Web
    └─ Components/Pages/Instructions
```

## DI registration

For quick testing without SQL Server:

```csharp
builder.Services.AddDependencyInjectionContainerForInstructionApp(
    mode: InstructionServicesRegistrationExtensions.RepositoryMode.EfCoreInMemory);
```

For SQL Server:

```csharp
builder.Services.AddDependencyInjectionContainerForInstructionApp(
    connectionString,
    InstructionServicesRegistrationExtensions.RepositoryMode.EfCoreSqlServer);
```

Compatibility overloads are also included:

```csharp
builder.Services.AddDependencyInjectionContainerForInstructionApp(
    connectionString,
    InstructionRepositoryMode.EfCoreSqlServer);
```

## Azunt.Web test pages

- `/Instructions`
- `/InstructionsByTenant`
- `/api/InstructionApi`
- `/api/InstructionExport/Excel`

## SQL table

```sql
CREATE TABLE [dbo].[Instructions]
(
    [Id]        BIGINT         IDENTITY (1, 1) NOT NULL PRIMARY KEY,
    [Active]    BIT            DEFAULT ((1)) NULL,
    [CreatedAt] DATETIMEOFFSET NULL DEFAULT SYSDATETIMEOFFSET(),
    [CreatedBy] NVARCHAR(255)  NULL,
    [Name]      NVARCHAR(MAX)  NULL,
    [Content]   NVARCHAR(MAX)  NULL
);
```
