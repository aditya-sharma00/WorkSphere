# WorkSphere / WorkHub --- Development Summary

**Last updated:** 13 December 2026

## 1. Project overview

WorkSphere is a workforce-management product being developed with:

-   **Backend:** ASP.NET Core Web API, C#, SQL Server
-   **Frontend:** React Native with Expo
-   **Backend architecture:** Modular Monolith using Clean Architecture
    principles

Planned product capabilities include:

-   Authentication and authorization
-   Organizations and employee management
-   GPS-based attendance
-   Shifts and scheduling
-   Tasks and assignments
-   Team messaging and notifications
-   Reports and analytics

## 2. Repository structure

The repository is organized into separate frontend and backend areas:

``` text
WorkSphere/
├── WorkHub/       # ASP.NET Core backend
├── WorkDesk/      # React Native + Expo frontend
├── Study/
├── LICENSE
└── README.md
```

The backend's intended structure is:

``` text
WorkHub/
├── src/
│   ├── WorkHub.Api/
│   ├── WorkHub.Application/
│   ├── WorkHub.Domain/
│   └── WorkHub.Infrastructure/
├── tests/
│   ├── WorkHub.UnitTests/
│   └── WorkHub.IntegrationTests/
├── WorkHub.sln
├── .gitignore
└── README.md
```

The API project already exists under `src/WorkHub.Api`. The other three
projects are planned; their creation has not yet been confirmed.

## 3. Naming decisions

The agreed project names are:

-   `WorkHub.Api`
-   `WorkHub.Application`
-   `WorkHub.Domain`
-   `WorkHub.Infrastructure`
-   `WorkHub.UnitTests`
-   `WorkHub.IntegrationTests`

The intended solution name is `WorkHub`.

We chose descriptive project names rather than short names such as
`API`, `Application`, or abbreviated prefixes. This makes project and
assembly names easier to understand in Visual Studio, build output,
debugging, and CI/CD.

## 4. What each backend project is responsible for

### `WorkHub.Api` --- HTTP entry point

Responsibilities:

-   Receive HTTP requests from WorkDesk.
-   Expose API controllers and endpoints.
-   Configure middleware, CORS, Swagger, and application startup.
-   Register application and infrastructure dependencies.

Controllers should not contain database queries or complex business
rules.

### `WorkHub.Application` --- Use cases

Responsibilities:

-   Coordinate application workflows and use cases.
-   Define request/response DTOs.
-   Define interfaces needed by application workflows.
-   Coordinate operations involving domain entities and infrastructure
    abstractions.

Example use cases:

-   Login employee
-   Register organization
-   Create employee
-   Mark attendance
-   Request leave
-   Assign task

### `WorkHub.Domain` --- Core business model

Responsibilities:

-   Define business entities.
-   Define value objects and enums.
-   Enforce core business rules and invariants.
-   Represent concepts such as Employee, Organization, Attendance, and
    Shift.

The Domain project should not depend on HTTP, EF Core, SQL Server, or
other infrastructure technologies.

### `WorkHub.Infrastructure` --- Technical implementations

Responsibilities:

-   Configure Entity Framework Core and SQL Server.
-   Implement persistence and repository interfaces.
-   Configure database access and migrations.
-   Integrate Identity, JWT-related services, and external services
    where appropriate.
-   Provide technical implementations required by the Application layer.

## 5. Intended project dependency direction

The planned project references are:

  Project                    References
  -------------------------- -------------------------------------------------
  `WorkHub.Domain`           No other WorkHub project
  `WorkHub.Application`      `WorkHub.Domain`
  `WorkHub.Infrastructure`   `WorkHub.Application`, `WorkHub.Domain`
  `WorkHub.Api`              `WorkHub.Application`, `WorkHub.Infrastructure`

The Domain layer remains independent. Infrastructure implements
technical details behind abstractions, while the API is the composition
root that wires the application together.

These project references have not yet been configured.

## 6. Current API project status

The ASP.NET Core API project was originally generated using the .NET Web
API template.

Its project file was renamed from `WorkHub.csproj` to:

``` text
src/WorkHub.Api/WorkHub.Api.csproj
```

The generated startup and configuration files were moved into
`src/WorkHub.Api/`.

The current `Program.cs` contains:

-   CORS policy configuration for the WorkDesk frontend
-   Controller registration
-   API endpoint explorer registration
-   Swagger registration
-   Development-only Swagger middleware
-   HTTPS redirection
-   CORS middleware
-   Authorization middleware
-   Controller endpoint mapping

The earlier database context registration and `WorkHub.Api.Data` import
were removed because the `AppDbContext` class did not exist yet. EF Core
database configuration will be introduced through Infrastructure later.

The unused `using Microsoft.EntityFrameworkCore;` directive should also
be removed from `Program.cs` for cleanup.

## 7. Verified build

The API project was built successfully from:

``` powershell
D:\projects\WorkSphere\WorkHub\src\WorkHub.Api
```

Command:

``` powershell
dotnet build
```

Observed result:

``` text
Restore complete
WorkHub.Api succeeded

Build succeeded.
```

The build output targeted `net9.0`.

The API build is confirmed successful. Running the application and
verifying Swagger in a browser is still a pending check.

## 8. Creating the remaining projects

The three remaining projects should be generated as .NET Class
Libraries, not as ordinary folders.

First, navigate to the backend root:

``` powershell
cd D:\projects\WorkSphere\WorkHub
```

The PowerShell prompt should end with:

``` text
D:\projects\WorkSphere\WorkHub>
```

Then run:

``` powershell
dotnet new classlib -n WorkHub.Domain -o src/WorkHub.Domain

dotnet new classlib -n WorkHub.Application -o src/WorkHub.Application

dotnet new classlib -n WorkHub.Infrastructure -o src/WorkHub.Infrastructure
```

Command explanation:

-   `dotnet`: Runs the .NET CLI.
-   `new`: Creates a project from a template.
-   `classlib`: Selects the .NET Class Library template.
-   `-n`: Sets the project name.
-   `-o`: Sets the output directory.

Each command creates a project directory containing a `.csproj` file and
a default `Class1.cs` sample file. The sample class can be removed
later.

**Important:** The output paths are relative to the current directory.
Running these commands from inside `src/WorkHub.Api` would create the
projects in the wrong location.

The user was last shown how to move from `src/WorkHub.Api` to the
backend root with:

``` powershell
cd ..\..
```

The user has not yet confirmed that the three Class Library creation
commands have been executed.

## 9. Planned next steps

Proceed incrementally:

1.  Confirm the current directory is the `WorkHub` backend root.
2.  Generate `WorkHub.Domain`, `WorkHub.Application`, and
    `WorkHub.Infrastructure`.
3.  Inspect the resulting directory structure.
4.  Create the `WorkHub` solution file.
5.  Add all projects to the solution.
6.  Configure the project references according to the dependency table.
7.  Build the complete solution and resolve any errors.
8.  Verify the API runs and Swagger opens.
9.  Begin implementing the first feature, likely Authentication, after
    the architecture is in place.

## 10. Development approach

Work step by step. Before running commands, understand:

-   What the command does.
-   Why the project or folder is needed.
-   Where the command must be run.
-   What files or folders it will generate.
-   How the result fits into the overall architecture.

Do not create every possible folder or add packages prematurely. Add
structure and dependencies when a real implementation requires them.

Do not invent features, implementation details, or completed work.
Verify each step using actual terminal output before treating it as
complete.
