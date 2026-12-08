# Jumpeno Server Developer Guide

A quick reference for running the project and finding the code behind common server features. The solution uses C# and .NET 10. The server references `Jumpeno.Client`, which contains shared models, validators, constants, translations, and client assets.

## Contents

- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [How the server works](#how-the-server-works)
- [HTTP API](#http-api)
- [Real-time hubs](#real-time-hubs)
- [Authentication and security](#authentication-and-security)
- [Database and migrations](#database-and-migrations)
- [Services and background jobs](#services-and-background-jobs)
- [Translations and localization](#translations-and-localization)
- [Configuration and publishing](#configuration-and-publishing)
- [Common changes](#common-changes)

Source paths below are relative to the repository root.

## Project structure

| Path | What you'll find |
| --- | --- |
| `Jumpeno.Server/Controllers/` | HTTP endpoints for users, authentication, games, cookies, culture, and administration |
| `Jumpeno.Server/Services/` | Database access, game state, JWT, email, CAPTCHA, settings, and request context |
| `Jumpeno.Server/Middlewares/` | Shared HTTP behavior: error conversion, API version checks, authorization, and response headers |
| `Jumpeno.Server/Services/Database/Entities/` | Database entities |
| `Jumpeno.Server/Services/Database/Migrations/` | Database schema changes |
| `Jumpeno.Server/Services/Game/Hubs/`, `Jumpeno.Server/Services/Chat/Hubs/` | SignalR hubs |
| `Jumpeno.Server/Pages/` | Razor page used as the app fallback |
| `Jumpeno.Client/Services/HTTP/DTO/`, `Jumpeno.Client/Models/` | Shared DTOs and models |

## Run locally

Use the .NET SDK version in the root `global.json` (currently `10.0.401`). Install Docker Desktop and restore workloads as described in the README.

If workloads are not restored yet, run this from the repository root:

```sh
dotnet workload restore
```

From the repository root, start MariaDB and MailCatcher:

```sh
docker-compose up
```

In another terminal, run the server:

```sh
cd Jumpeno.Server
dotnet watch
```

The `https` launch profile uses `https://localhost:7284` and `http://localhost:5119`; the `http` profile uses port `5119`. Some browser features require HTTPS. Swagger is available at `/swagger` in Debug builds.

## How the server works

`Jumpeno.Server/Program.cs` loads settings, registers services, waits for MariaDB, applies migrations, configures middleware, maps endpoints, and starts the app. It loads `AppSettings.Client.json` from the client project (or the server working directory as a fallback). Server settings are embedded in the server assembly.

```mermaid
flowchart LR
    Browser --> Host[ASP.NET Core]
    Host --> Middleware
    Middleware --> Controller[HTTP controller]
    Controller --> Service
    Service --> DB[(MariaDB / EF Core)]
    Middleware --> Hub[SignalR hub]
    Hub --> Game[In-memory game state]
    Hub --> Chat[In-memory chat history]
```

Controllers handle HTTP requests; hubs handle live client connections. Both pass work to services. Database services use the scoped `DB` context. Active games and global chat history are held in static in-memory structures, not MariaDB, and are lost when the server restarts.

Controllers coordinate requests and call services for reusable behavior. This lets HTTP actions and hubs share operations without putting transport-specific details in database code.

This separation is useful when the same operation can be reached through more than one transport. For example, game controls can be called from both an HTTP controller and a SignalR hub, while the game service remains responsible for the operation itself.

### Middleware and dependency injection

The pipeline includes CORS, static files, forwarded headers, localization, HTTPS redirection, Swagger in Debug builds, Blazor files, then `ErrorMiddleware`, `VersionMiddleware`, `APIMiddleware`, `AuthMiddleware`, and `HeadersMiddleware`. It maps Razor Pages, controllers, the Blazor hub, and a fallback page. `GameHub` and `ChatHub` are mapped through their `Init` methods.

Order matters: `ErrorMiddleware` handles errors from later middleware, version checks run before authorization, authorization reads controller metadata, and the headers middleware runs around the downstream handler. Check the surrounding order when adding middleware.

The API prefix comes from `AppSettings.Api.Base.Prefix` and is added to controllers by `ApiRoutePrefixConvention`. The current prefix is `/api`.

ASP.NET Core creates registered services and supplies them where needed. Common registrations include:

- `DB` and database services such as `UserService` and `RefreshService` are scoped.
- `CookieStorage` and `AttemptService` are singletons; `RequestStorage` and `CaptchaValidatorService` are scoped.
- `ActivationCleaner` and `RefreshCleaner` are hosted background services.
- SignalR is registered with `AddSignalR()`.

Check lifetimes when changing registrations.

This is dependency injection: a controller receives the services it needs rather than creating them itself. Constructor parameters make those dependencies visible, and the registered lifetime controls how long each instance is reused.

### DTOs and entities

A **DTO** (Data Transfer Object) defines data sent between the client and server. An **entity** represents data stored in the database. For example, `UserLoginDTO` defines login input; EF Core maps `UserEntity` to the database; `UserProfileDTOR` defines profile data returned to the client.

Shared DTOs and validators are mainly in `Jumpeno.Client/Services/HTTP/DTO/` and `Jumpeno.Client/Models/`. Server entities are in `Jumpeno.Server/Services/Database/Entities/`. Prefer DTOs at API boundaries rather than returning EF entities directly.

`GameService` stores active `GameEngine` instances in static dictionaries keyed by game code and player/host identity. It protects shared state with a lock. `GameEngine` runs the game loop and sends updates through `GameHub`. This state is local to one server process and is lost on restart.

## HTTP API

Controllers use `[Route("[controller]/[action]")]`; `ApiRoutePrefixConvention` adds the current `/api` prefix. For example:

- `UserController.Login` → `POST /api/User/Login`
- `GameController.Maps` → `GET /api/Game/Maps`

The client builds matching URLs in `Jumpeno.Client/Services/HTTP/Constants/API.cs`.

Controller groups include:

| Controller | Typical operations |
| --- | --- |
| `UserController` | Register, activate, login, reset/change password, profile, update, delete |
| `AuthController` | Refresh, invalidate, and delete refresh tokens |
| `GameController` | Read maps and administer active games |
| `AdminController` | Email-link admin login and selected configuration endpoints |
| `CookieController` | Set cookie consent |
| `CultureController` | Set culture preference and redirect |

Request bodies use `[FromBody]`; query values use `[FromQuery]`. Many DTOs implement `IValidable<T>` and provide `Assert()`, which controllers call before processing input. Shared `AppException` types handle validation errors, in addition to data annotations.

A request DTO is the API contract. It controls which fields a caller can submit, provides a place to validate input, and can evolve separately from the database entity.

For example, `UserController.Login` accepts `UserLoginDTO`, validates it, checks CAPTCHA and the password, creates tokens, stores the refresh token, sets its cookie, and returns `UserLoginDTOR`.

```csharp
var body = new UserLoginDTO(
    Email: "player@example.com",
    Password: "example password",
    CAPTCHAToken: null
);
body.Assert();
```

This shows the request shape only; never put a real password in source code. The DTO is in `Jumpeno.Client/Services/HTTP/DTO/User/UserLoginDTO.cs`.

`GameController.Map` accepts a `GameMapDTO` from the query string, validates it, and returns a `GameMapDTOR`. `GameController.Start` accepts a protected `GameControlDTO` and calls `GameService.StartGame`.

Protected actions use `[Role(Role.User)]` or `[Role(Role.Admin)]`. `AuthMiddleware` reads the role and bearer token, then calls `JWT.Authorize`. Actions without `[Role(...)]` skip this middleware check but may perform their own checks.

`ErrorMiddleware` maps `AppException.Code` to an HTTP status and returns JSON with `Info`, `Errors`, and exception `Data`. Unexpected errors use a default response without exposing exception details. Swagger response attributes describe expected responses; check the action and exception types for actual behavior.

Examples of role-protected actions: `UserController.Profile` requires `Role.User`; `GameController.Start` requires `Role.Admin`. `UserController.Login` is public and performs credential checks itself.

`ProducesResponseType` attributes document intended responses for Swagger; they do not guarantee runtime behavior. Swagger imports XML comments from the Server and Client projects and uses filters for role and content-type metadata. It is enabled for Debug builds, which define `IS_DEVELOPMENT`; Release defines `IS_PRODUCTION`. These compile-time symbols are separate from `ASPNETCORE_ENVIRONMENT`, set to `Development` by the launch profiles.

## Real-time hubs

SignalR keeps a connection open so the client and server can send named events. Routes use `AppSettings.Hub.Base.Prefix` (currently `/hub`):

| Hub | Route | Shared constants |
| --- | --- | --- |
| `GameHub` | `/hub/Game` | `Jumpeno.Client/Services/Game/Constants/GameHubs.cs` |
| `ChatHub` | `/hub/chat` | `Jumpeno.Client/Services/Chat/Constants/ChatHubConstants.cs` |

Keep client event names and DTOs in sync with server methods.

### Game hub

On connection, `GameHub` checks the optional app version, reads `DtoType` and `Dto` from the query string, deserializes and validates the selected DTO, and requires an access token for registered connections. `GameHubCreateDTO` creates a game; `GameHubAnonymousDTO` and `GameHubRegisteredDTO` connect to one. The hub asks `GameService` to create or connect a player or spectator, then sends `ConnectionSuccessful`.

Client methods include `GameActionRequestUpdate`, `PlayerReadyRequestUpdate`, `PlayerKickRequestUpdate`, `KeyUpdate`, and `PingUpdate`. Server events include `GamePlayUpdate`, `PlayerUpdate`, `RoundUpdate`, `SpectatorUpdate`, action responses, and `Error`. SignalR groups target players, watchers, or one connection.

### Chat hub

`ChatHub` authenticates the `AccessToken` query parameter and requires an activated user. It accepts `SendGlobalMessage` and broadcasts `ReceiveGlobalMessage`; it can also send recent history based on `LastMessageId`.

Messages must be 2–500 characters. The hub removes control and invisible characters and collapses repeated spaces and newlines. Each connection is limited to 3 messages per 5 seconds; a third identical message within 10 seconds is rejected. Up to 10 recent messages are kept in static in-memory storage, not persisted.

For connection errors, hubs send an `Error` event with the shared `AppExceptionDTO`; clients should close the connection. Game connect/disconnect hooks register groups and update game membership.

To add an event:

1. Define or update the shared contract in the relevant `Jumpeno.Client` service models.
2. Add the hub method or server send path.
3. Add the matching client handler or invocation.
4. Validate input and authorization on the server, then document the event here.

Event names are strings, so spelling mistakes can compile but fail at runtime. Shared constants and DTOs help prevent mismatches. Treat each event name and payload shape as a contract that both client and server must follow.

## Authentication and security

`JWT` creates and validates signed tokens. Claims include type, subject (`sub`), role, data, and issue time. Access, refresh, and data tokens use separate signing secrets. User and admin access tokens have different audiences and roles.

For protected controller actions, `AuthMiddleware` reads `[Role(...)]` and expects `Authorization: Bearer <access-token>`. `JWT.Authorize` validates the token, stores decoded token data in request-scoped `RequestStorage`, creates the claims principal, and checks the required role.

Access tokens are short-lived credentials for authorizing requests. Refresh tokens are used to obtain new access tokens.

### Login and refresh

- `UserController.Login` checks credentials and CAPTCHA, creates access and refresh tokens, stores the refresh token, and sets a cookie.
- `AuthController.Refresh` accepts a token from the body or cookie, checks that it is valid and stored, creates a replacement pair, and links it to the previous token.
- `Invalidate` removes a token and its successor chain. `Delete` removes one token and clears its cookies.

Refresh cookies are HttpOnly and Secure, with paths limited to the refresh, invalidate, and delete endpoints. The response DTO returns the access token to the client.

`PasswordService` stores a 32-byte PBKDF2 hash, not the plaintext password. It uses a random 16-byte salt, SHA-256, 100,000 iterations, and the configured pepper. Hashes are compared with `CryptographicOperations.FixedTimeEquals`. Password reset and change are handled by `UserController`; changing a password also deletes the user's refresh tokens. Reuse these service methods rather than adding another hashing scheme.

`CaptchaValidatorService` checks CAPTCHA for registration and login when `AppSettings.ReCAPTCHA.On` is enabled. `AttemptService` keeps short-lived email/IP counters in memory. Check `Jumpeno.Server/Services/Captcha/AttemptService.cs` for current thresholds.

These counters are stored in the running process, not in the database, so they are not shared across server instances.

Admin login checks the email against `ServerSettings.Auth.Admins` and sends a login link by email. Admin role tokens protect admin endpoints. Some endpoints return database or email settings; do not copy secrets into logs or documentation. `ServerSettings` reads server secrets and connection details. Use deployment configuration where supported; the server settings file contains development defaults, not production credentials.

## Database and migrations

The server uses Entity Framework Core with the Pomelo MySQL provider to connect to MariaDB. `DB` exposes the `User`, `Password`, `Activation`, and `Refresh` tables. The MariaDB version comes from `ServerSettings.Database.Version`. Entities are in `Jumpeno.Server/Services/Database/Entities/`.

Entity Framework Core is an object-relational mapper: it maps C# objects to database tables and turns queries into database commands. Services use the `DB` context to query and update the database.

- `UserEntity` stores identity, email, display name, skin, and timestamps; email and name have unique indexes.
- `PasswordEntity` and `ActivationEntity` share the user ID as primary and foreign key.
- `RefreshEntity` stores the token, optional user ID, origin token, and expiry. It has indexes for user, origin, and expiry.

`UserService`, `PasswordService`, `ActivationService`, and `RefreshService` contain database queries and updates. Controllers call these services rather than building queries themselves.

The services validate inputs and return entities or simple results to callers. Prefer DTOs or shared user models in API responses instead of exposing tracked EF entities.

`TransactionService.Transaction` uses `ReadCommitted` isolation by default. It commits on success and rolls back on error. Registration uses a transaction to create the user, password, and activation record together. Password changes use a transaction with stricter isolation.

A transaction groups related database changes into one operation. If one step fails, rollback prevents only part of the change from being saved.

`SaveWithDuplicationCheck` and `UpdateWithDuplicationCheck` map recognized MySQL duplicate-key errors to shared validation errors using index names. When adding a unique index, keep its name aligned with the service mapping.

### Change the schema

1. Update the entity and `DB` model.
2. Stop the server and open a terminal in `Jumpeno.Server`.
3. Run `dotnet ef migrations add <MigrationName>`.
4. Review the migration's `Up` and `Down` methods and its effect on existing data.
5. Start the app and confirm the migration applies to a development database.

Migrations are in `Jumpeno.Server/Services/Database/Migrations/`; the current model snapshot is `DBModelSnapshot.cs`. At startup, the server retries the MariaDB connection every five seconds, then runs `dbContext.Database.Migrate()`. Do not edit a migration already applied in production; create a new one instead. Adminer is available locally on port `8080` for inspection and development troubleshooting. Use services and migrations for normal application changes.

## Services and background jobs

Services hold reusable operations. Controllers and hubs coordinate requests and call services rather than containing all database or email logic.

Some services use dependency injection; game and email helpers also expose static APIs. Follow the existing pattern in the subsystem you are changing.

- `Email` sends localized HTML mail through MailKit SMTP. MailCatcher uses SMTP port `1025` and its web UI is at port `1080`.
- Email templates and content helpers are in `Jumpeno.Server/Services/Email/Utils/` and `Jumpeno.Server/Services/Email/Constants/EmailsContents.cs`. Activation, password reset, and admin login flows use them.
- When enabled, `CaptchaValidatorService` verifies reCAPTCHA with Google. `AttemptService` tracks attempts in `IMemoryCache` by email or remote IP. These counters exist only in the current server process.
- `ActivationCleaner` removes expired unactivated accounts; `RefreshCleaner` removes expired refresh tokens. Both run through `Cron` and create a dependency-injection scope for database work.
- `Cron` catches operation exceptions and continues its loop. For new recurring tasks, consider cancellation, scoped dependencies, interval configuration, and error reporting.
- `RequestStorage` stores data in `HttpContext.Items` for the current request only. `ServerContext` helps access the current `HttpContext` and resolve scoped services. Do not use request storage for persistent data.
- `GameService` and `GameEngine` keep active games in memory; `GameHub` handles client communication and `GameController` provides admin controls.

## Translations and localization

Shared resources are in `Jumpeno.Client/Services/Internationalization/Translations/`: `Resource.resx`, `Resource.en.resx`, and `Resource.sk.resx`. `Jumpeno.Client/AppSettings.Client.json` configures supported languages, the default language, host mappings, and URL prefixes. The current supported languages are English (`en`, default) and Slovak (`sk`).

Translation supplies text for a language. Localization also selects the culture for a request, which determines which resources are used and can affect response culture metadata.

Use `I18N.T(...)` for user-facing text in server and client code. It uses ASP.NET Core's `IStringLocalizer<Resource>`. Add new keys and translations to the resource files, following their existing key style. Examples include `UserController` success messages, email subjects and bodies in `Services/Email/Utils/`, and metadata in `Pages/_Index.cshtml`.

```csharp
return new(I18N.T("Registration successful."));
```

For parameterized messages, pass a values dictionary; shared `TInfo` stores the key, values, and resolved text. Game messages may use placeholders such as `I18N{code}`.

`CultureController.SetupAction()` configures culture selection. The result depends on request type:

- Pages use the URL prefix or host according to `UsePrefix`, then the `AppCulture` cookie. For unmatched requests, `Accept-Language` is checked where applicable.
- API requests may use `Accept-Language`.
- Hubs use the default language; static file paths skip the custom culture provider.

`CultureController.Redirect` sets the culture cookie. `HeadersMiddleware` sets `Content-Language`.

To add a language:

1. Update `Language.Languages` and the language/host settings in `AppSettings.Client.json`.
2. Add a `Resource.<culture>.resx` file and translate its keys.
3. Update the `Language` enum in `Jumpeno.Client/Services/Internationalization/Constants/LANGUAGE.cs` if needed.
4. Verify URL/host selection and translated server/API messages.

The initializer pairs language and host arrays by index, so keep their lengths and order aligned.

## Configuration and publishing

| Setting | Source and behavior |
| --- | --- |
| Shared app settings | `Jumpeno.Client/AppSettings.Client.json`; loaded from the client path or server working-directory fallback |
| Server settings | `Jumpeno.Server/AppSettings.Server.json`; embedded and read by `ServerSettings` |
| Database connection | Host `ConnectionStrings:DefaultConnection` overrides embedded `Database:ConnectionString` |
| Email connection | `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_PASSWORD`, `EMAIL_BACKUP_KEYS`, and `EMAIL_APP_PASSWORD` environment variables override embedded values |
| Language, API, and hub settings | `AppSettings.Client.json`, including API/hub prefixes, supported and fallback languages, and CAPTCHA enablement |

Config files contain development defaults. Never put production secrets or credentials in the wiki, commits, screenshots, or logs.

Build and publish from the repository root:

```sh
dotnet publish -c Release -o Publish
```

The `PreRunScript` build target also builds and runs `Scripts/ThemeProvider`. Check `Dockerfile.jumpeno`, `docker-compose.yml`, and CI workflow files for current deployment steps.

## Common changes

### Add an HTTP endpoint

1. Add or update a shared request/response DTO and validator if needed.
2. Add a controller action using the existing `[controller]/[action]` route and HTTP verb attributes.
3. Add `[Role(...)]` for protected actions and use existing services for business logic.
4. Add XML comments and response metadata for Swagger.

### Change the database schema

Follow the [migration steps](#change-the-schema), then review the change against existing data.

### Add a real-time message

Update the shared hub constants/DTOs and both server and client handlers. See [Real-time hubs](#real-time-hubs).

### Add a translated message

Add the key to the resource files and call `I18N.T(...)`. See [Translations and localization](#translations-and-localization).

When a change affects this guide, update it in the same change.
