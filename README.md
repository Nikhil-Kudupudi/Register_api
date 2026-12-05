# Register API

A small ASP.NET Core (.NET 6) Web API for registering and managing admin user records in SQL Server, built in 2022 as a learning project. It exposes CRUD endpoints over a single `User` entity through Entity Framework Core, with Swagger UI for exploring them.

## Features

- CRUD REST endpoints for users at `api/Users` (list, get by id, create, update, delete)
- Entity Framework Core 6 data access against SQL Server
- Swagger / OpenAPI UI (Swashbuckle) in Development
- `WeatherForecast` endpoint left over from the project template

## Tech stack

| Area | Technology |
|------|------------|
| Framework | ASP.NET Core Web API, .NET 6 |
| Data access | Entity Framework Core 6.0.9 (SqlServer provider) |
| Database | SQL Server |
| API docs | Swashbuckle.AspNetCore 6.2.3 |

## Project structure

```
Controllers/   UsersController (CRUD), WeatherForecastController (template sample)
Data/          RegisterContext (EF Core DbContext)
Models/        User entity
Program.cs     App entry point (minimal hosting)
Startup.cs     Older Startup-style setup, not used by Program.cs
appsettings*.json  Configuration, including the connection string
```

## User model

`Id`, `AdminName`, `Email`, `Username`, `Password`, `CPassword`, `Address`, `Phone`, `PAN`.

## Setup and run

Prerequisites: .NET 6 SDK and a SQL Server instance.

1. Set the `ConnectionStrings:RegisterContext` value in `appsettings.json` (or `appsettings.Development.json`) to your own SQL Server connection string. `Data/RegisterContext.cs` also contains a hardcoded fallback connection string used only if the context is not configured; change it too if you rely on it.
2. Create the database and a `User` table matching the model above. The repository does not include EF migrations.
3. Run:
   ```
   dotnet restore
   dotnet run
   ```
4. Open `/swagger` on the URL printed by `dotnet run` (see `Properties/launchSettings.json`) to try the endpoints.

## Configuration

- `ConnectionStrings:RegisterContext` - SQL Server connection string

## Known limitations

- Passwords (and a confirm-password field) and PAN values are stored and returned as plain text; there is no hashing, authentication or authorization.
- No input validation; the entity is bound directly to requests.
- No EF migrations or schema script, and no automated tests.
- A machine-specific connection string is committed and duplicated in code; move it to user secrets or environment variables.
- `Startup.cs` and the `WeatherForecast` sample are unused template leftovers.
- Intended as a demo only, not for production use.
