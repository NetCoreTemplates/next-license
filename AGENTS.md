# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Licensing

This repository implements simple ES256 JWT licensing for Acme Studio. The client uses Next.js static export for dev and build, with the Vite+ toolchain (Vitest, Oxlint, Oxfmt) for checks and tests.

- Read docs/licensing/STATUS.md before making completion or production-readiness claims.
- Paid access must remain clock-free and offline. Compare the embedded build date against signed JWT update coverage only. No seat enforcement or recurring billing.
- The server signs JWTs with its configured private P-256 key; apps embed only the public key. Do not log refresh keys, license blobs, private keys or webhook bodies.
- Preserve immutable release dates and settlement evidence. Fix published mistakes by yanking and releasing a new version.
- Stripe owns promotion eligibility, tax, payment and refunds. Snapshot checkout policy before redirect and verify fresh provider evidence before fulfillment.
- The template is unpublished: keep one OrmLite baseline and recreate disposable development databases as needed. After release, never modify a deployed migration. Identity alone uses EF Core. See docs/licensing/TABLE-REVIEW.md before adding tables; no triggers, release catalog or activation telemetry.
- After changing DTOs: build and restart the backend, which regenerates MyApp.Client/lib/dtos.ts on startup (keeping its MakePropertiesOptional header option), then run client check, tests and production export.
- Verify with dotnet test MyApp.Tests, dotnet build MyApp.SampleApp, and npm run check/test:run/build in MyApp.Client. External Stripe/GitHub acceptance requires an explicitly configured test environment.
- The default sample CLI uses disposable demonstration keys. Shipping builds embed the real public key and immutable build date. Keep demo credentials out of shipping artifacts.

## Project Overview

A full-stack .NET 10 + React 19 + Next.js template combining ServiceStack backend with Next.js static site generation. Uses ASP.NET Core Identity for auth, OrmLite for application data, and Entity Framework Core for Identity data management.

## Skills

<!-- sync:skills -->
Read the skill for the task before starting it, even if your tools don't load skills automatically:

| Task | Skill |
|---|---|
| Add or change database tables, migrations, CRUD or query APIs | [autoquery](.claude/skills/autoquery/SKILL.md) |
| Create, protect, call or test any other API | [servicestack-api](.claude/skills/servicestack-api/SKILL.md) |
| Send emails, or run slow, retryable or scheduled work | [servicestack-jobs](.claude/skills/servicestack-jobs/SKILL.md) |
| Accept, store and serve uploaded files | [servicestack-uploads](.claude/skills/servicestack-uploads/SKILL.md) |
<!-- /sync:skills -->

For the UI:

- Load or save data, forms, grids and auth in React: [servicestack-react](.claude/skills/servicestack-react/SKILL.md)

These differ from the skills in this project:

- There are no Bookings or `TestApp.cs`. Follow the existing licensing APIs and tests, e.g. [LicenseMaintenance.cs](MyApp.ServiceModel/LicenseMaintenance.cs)
- Until the template is released, change tables in the `Migration1000.cs` baseline and recreate development databases instead of adding a migration
- Licenses, orders and settlement evidence have business rules, so change them with a Service instead of AutoQuery CRUD APIs

## Rules

- Never edit `MyApp.Client/lib/dtos.ts`. It's generated from the C# DTOs when the .NET App starts
<!-- sync:rules -->
- APIs without an auth attribute, like `[ValidateHasRole]`, are public
- Use OrmLite for application data. Entity Framework is only for Identity tables
<!-- /sync:rules -->
<!-- sync:rules-client -->
- `client.api()` never throws. Check `api.succeeded` or `api.error` instead of using `try/catch`
<!-- /sync:rules-client -->

## Common Commands

Requires .NET 10 and Node 24.15 or later. Run each from the folder shown:

```bash
cd MyApp && dotnet watch               # Start .NET and Next.js at https://localhost:5001
cd MyApp && npm run migrate            # Run new migrations (OrmLite and EF Core)
cd MyApp && npm run rerun:last         # Revert and re-run the last migration, deleting its data
cd MyApp && npm run ui:build           # Build Tailwind CSS for Razor Pages

dotnet test MyApp.Tests -m:1           # Backend tests
dotnet build MyApp.SampleApp           # Sample licensed App

cd MyApp.Client && npm install         # Install frontend dependencies
cd MyApp.Client && npm run check       # Format, lint and type check
cd MyApp.Client && npm run fmt         # Fix formatting
cd MyApp.Client && npm run test:run    # Frontend tests
cd MyApp.Client && npm run build       # Production build (static export)
```

- If .NET can't configure HTTPS, run `dotnet dev-certs https`
- Vite+ (`vp`) runs the tests, linter and formatter, configured in [vite.config.ts](MyApp.Client/vite.config.ts). There is no ESLint, Prettier or `tsc`. Next.js runs the dev server and build

<!-- sync:run-app -->
### Running the App

`dotnet watch` is for developers. AI Agents should run the App in the background from the `MyApp` folder with `dotnet run`, as stopping `dotnet watch` can leave the App running:

```bash
dotnet run > /tmp/myapp.log 2>&1 &
until curl -ksfo /dev/null https://localhost:5001/up || ! kill -0 $!; do sleep 1; done    # Wait until it's ready
```

- If it stops instead, check the log for errors
- Stop it and run it again after changing C# code. New APIs return a 404 until the App is restarted, even with hot reload
- If port 5001 is already in use, the user may be running the App. Ask before stopping it
- Stop the App when you're finished
<!-- /sync:run-app -->

## Development Workflow

<!-- sync:workflow -->
1. Start the App, see [Running the App](#running-the-app)
2. Change the C# DTOs, Services or migrations
3. Run any new migrations, then restart the App, which also updates generated DTOs
4. Change the UI
<!-- /sync:workflow -->
5. Before finishing, run `dotnet test MyApp.Tests -m:1`, `dotnet build MyApp.SampleApp`, `npm run check`, `npm run test:run` and `npm run build`

<!-- sync:users -->
### Development users

Created with an empty database, all with the password `p@55wOrd`:

| User | Roles |
|---|---|
| `admin@email.com` | Admin, Manager, Employee |
| `manager@email.com` | Manager, Employee |
| `employee@email.com` | Employee |
| `test@email.com` | None |

To call a protected API with `curl`, see Verify in the [servicestack-api](.claude/skills/servicestack-api/SKILL.md) skill.
<!-- /sync:users -->

## Architecture

### Hybrid Development/Production Model

**Development Mode:**
- `dotnet watch` from MyApp starts .NET (port 5001) and Next.js dev server (port 3000), accessible via `https://localhost:5001`
- ASP.NET Core proxies requests to Next.js dev server via `NodeProxy` (configured in [Program.cs](MyApp/Program.cs))
- Hot Module Replacement (HMR) enabled via WebSocket proxying using `MapNotFoundToNode`, `MapNextHmr`, `RunNodeProcess`, `MapFallbackToNode` in [Program.cs](MyApp/Program.cs)

**Production Mode:**
- Next.js builds React app to `MyApp.Client/dist/`, which is copied to `MyApp/wwwroot/` when published
- ASP.NET Core serves static files directly from `wwwroot` - no Node.js required
- Fallback to `index.html` for client-side routing

<!-- sync:startup -->
### Modular Startup Configuration

AppHost uses .NET's `IHostingStartup` pattern to split configuration across multiple files in `MyApp/`:
- [Configure.AppHost.cs](MyApp/Configure.AppHost.cs) - Main ServiceStack AppHost registration
- [Configure.Auth.cs](MyApp/Configure.Auth.cs) - ServiceStack AuthFeature with ASP.NET Core Identity integration
- [Configure.AutoQuery.cs](MyApp/Configure.AutoQuery.cs) - AutoQuery features and audit events
- [Configure.Db.cs](MyApp/Configure.Db.cs) - Database setup (OrmLite for app data, EF Core for Identity)
- [Configure.Db.Migrations.cs](MyApp/Configure.Db.Migrations.cs) - Runs OrmLite and EF DB Migrations and creates initial users
- [Configure.BackgroundJobs.cs](MyApp/Configure.BackgroundJobs.cs) - Background job processing
- [Configure.HealthChecks.cs](MyApp/Configure.HealthChecks.cs) - Health monitoring endpoint

This pattern keeps [Program.cs](MyApp/Program.cs) clean and separates concerns. Each `Configure.*.cs` file is auto-registered via `[assembly: HostingStartup]` attribute.
<!-- /sync:startup -->

### Project Structure

```
MyApp/                         # .NET Backend (hosts both .NET and Next.js)
├── Configure.*.cs             # Modular startup configuration
├── Migrations/                # EF Core Identity migrations + OrmLite app migrations
├── Pages/                     # Identity Auth Razor Pages
└── wwwroot/                   # Production static files (from MyApp.Client/dist)

MyApp.Client/                  # React Frontend
├── app/                       # Next.js App Router pages
├── components/                # React components
├── lib/                       # Utilities and helpers
│   ├── dtos.ts                # Auto-generated from C# on .NET App startup
│   ├── gateway.ts             # ServiceStack JsonServiceClient
│   └── utils.ts               # Utility functions
├── public/                    # Static assets
├── dist/                      # Build output (production)
├── styles/                    # Tailwind CSS styles
├── next.config.mjs            # Next.js config for dev mode
└── vite.config.ts             # Vite+ config: lint, fmt, test (not used to build)

MyApp.ServiceModel/            # DTOs & API contracts
└── *.cs                       # C# data models and Request/Response DTOs

MyApp.ServiceInterface/        # Service implementations
├── Data/                      # EF Core DbContext and Identity models
└── *Services.cs               # ServiceStack service implementations

MyApp.Tests/                   # .NET tests (NUnit)
├── License*Tests.cs           # Licensing, order and refund tests
└── MigrationTasks.cs          # Migration task runner

config/
└── deploy.yml                 # Kamal deployment settings
.github/
└── workflows/
    ├── build.yml              # CI build and test
    ├── build-container.yml    # Container image build
    └── release.yml            # Production deployment with Kamal
```

### Database Architecture

<!-- sync:database -->
**Dual ORM Strategy:**
- **OrmLite**: All application data (faster, simpler, typed POCO ORM)
- **Entity Framework Core**: ASP.NET Core Identity tables only (Users, Roles, etc.)

Both use the same SQLite database by default (`App_Data/app.db`). Connection string in `appsettings.json`.
<!-- /sync:database -->

**SQLite connection strings:** Always use `DataSource=` with no space, never `Data Source=`. Use a complete connection string such as `DataSource=App_Data/app.db;Cache=Shared`, including for temporary databases and tests. In this template, an incorrectly formatted value can be interpreted as a file path and create stray directories such as `MyApp/Data Source=/tmp`. Apply this convention consistently to EF Core and OrmLite configuration.

**Migration Files:**
- `MyApp/Migrations/20240301000000_CreateIdentitySchema.cs` - EF Core migration for Identity
- `MyApp/Migrations/Migration1000.cs` - OrmLite baseline for all licensing tables and reference data

Run `npm run migrate` to execute both. The App only runs them by itself when the database is empty. For changes to Identity tables use `dotnet ef migrations add <Name>` in `MyApp`.

### Authentication Flow

<!-- sync:auth-flow -->
1. ASP.NET Core Identity handles user registration/login via Razor Pages at `/Identity/*` routes
2. ServiceStack AuthFeature integrates with Identity via `IdentityAuth.For<ApplicationUser>()` in [Configure.Auth.cs](MyApp/Configure.Auth.cs)
3. Custom claims added via `AdditionalUserClaimsPrincipalFactory` and `CustomUserSession`
<!-- /sync:auth-flow -->
4. ServiceStack APIs use `[ValidateIsAuthenticated]` and `[ValidateHasRole]` attributes for authorization (see [LicenseOperations.cs](MyApp.ServiceModel/LicenseOperations.cs))

### Routing

<!-- sync:routing -->
- `/api/*` → ServiceStack APIs
- `/Identity/*` → ASP.NET Core Identity Razor Pages, styled with `MyApp/tailwind.input.css`
- `/ui/*` → API Explorer
- `/admin-ui/*` → Admin UI for users and database (requires Admin role)
- `/up` → Health check
<!-- /sync:routing -->
- All other routes → Next.js

<!-- sync:background-jobs -->
### Background Jobs

Configured in [Configure.BackgroundJobs.cs](MyApp/Configure.BackgroundJobs.cs). See the [servicestack-jobs](.claude/skills/servicestack-jobs/SKILL.md) skill.
<!-- /sync:background-jobs -->

<!-- sync:deployment -->
## Deployment

GitHub Actions workflows in `.github/workflows/` uses [Kamal for Deployments](https://react-templates.net/docs/deployments):
- `build.yml` - CI build and test
- `build-container.yml` - Docker image build
- `release.yml` - Kamal deployment to production

Configure `KAMAL_DEPLOY_HOST` in GitHub secrets for your hostname. Kamal config in `config/deploy.yml` derives service names from repository name.
<!-- /sync:deployment -->
