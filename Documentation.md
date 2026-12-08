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
- [Common changes](#common-changes)

Source paths below are relative to the repository root.

## Project structure

| Path | What you'll find |
| --- | --- |
| `Jumpeno.Server/Controllers/` | HTTP endpoints |
| `Jumpeno.Server/Services/` | Database, email, game, authentication, and other server logic |
| `Jumpeno.Server/Middlewares/` | Shared request handling, such as errors and authorization |
| `Jumpeno.Server/Services/Database/Entities/` | Database entities |
| `Jumpeno.Server/Services/Database/Migrations/` | Database schema changes |
| `Jumpeno.Server/Services/Game/Hubs/`, `Jumpeno.Server/Services/Chat/Hubs/` | SignalR hubs |
| `Jumpeno.Client/Services/HTTP/DTO/`, `Jumpeno.Client/Models/` | Shared DTOs and models |

## Run locally

Use the .NET SDK version in the root `global.json` (currently `10.0.401`). Install Docker Desktop and restore workloads as described in the README.

From the repository root, start MariaDB and MailCatcher:

```sh
docker-compose up
```

In another terminal, run the server:

```sh
cd Jumpeno.Server
dotnet watch
```

The HTTPS profile uses `https://localhost:7284`; HTTP uses port `5119`. Some browser features require HTTPS. Swagger is available at `/swagger` in Debug builds.

## How the server works

`Jumpeno.Server/Program.cs` loads settings, registers services, waits for MariaDB, applies migrations, configures middleware, maps endpoints, and starts the app.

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

Controllers handle HTTP requests; hubs handle live client connections. Both pass work to services. Database services use the scoped `DB` context. Active games and chat history are kept in memory and are lost when the server restarts.

### Middleware and dependency injection

The pipeline includes CORS, static files, forwarded headers, localization, HTTPS redirection, Swagger in Debug builds, Blazor files, then `ErrorMiddleware`, `VersionMiddleware`, `APIMiddleware`, `AuthMiddleware`, and `HeadersMiddleware`. Order matters: errors are handled by `ErrorMiddleware`, version checks run before authorization, and authorization reads controller metadata.

ASP.NET Core creates registered services and supplies them where needed. For example, `DB` and database services are scoped; `CookieStorage` and `AttemptService` are singletons; cleanup jobs are hosted services. Check lifetimes when changing registrations.

### DTOs and entities

A **DTO** (Data Transfer Object) defines data sent between the client and server. An **entity** represents data stored in the database. For example, `UserLoginDTO` defines login input; EF Core maps `UserEntity` to the database; `UserProfileDTOR` defines profile data returned to the client.

## HTTP API

Controllers use `[Route("[controller]/[action]")]`; `ApiRoutePrefixConvention` adds the current `/api` prefix. For example:

- `UserController.Login` → `POST /api/User/Login`
- `GameController.Maps` → `GET /api/Game/Maps`

The client builds matching URLs in `Jumpeno.Client/Services/HTTP/Constants/API.cs`.

Request bodies use `[FromBody]`; query values use `[FromQuery]`. Many DTOs implement `IValidable<T>` and provide `Assert()`, which controllers call before processing input. Shared `AppException` types handle validation errors.

Protected actions use `[Role(Role.User)]` or `[Role(Role.Admin)]`. `AuthMiddleware` reads the role and bearer token, then calls `JWT.Authorize`. Actions without `[Role(...)]` skip this middleware check but may perform their own checks.

`ErrorMiddleware` maps `AppException.Code` to an HTTP status and returns JSON with `Info`, `Errors`, and exception `Data`. Unexpected errors use a default response without exposing exception details. Swagger response attributes describe expected responses; check the action and exception types for actual behavior.

## Real-time hubs

SignalR keeps a connection open so the client and server can send named events. Routes use `AppSettings.Hub.Base.Prefix` (currently `/hub`):

| Hub | Route | Shared constants |
| --- | --- | --- |
| `GameHub` | `/hub/Game` | `Jumpeno.Client/Services/Game/Constants/GameHubs.cs` |
| `ChatHub` | `/hub/chat` | `Jumpeno.Client/Services/Chat/Constants/ChatHubConstants.cs` |

Keep client event names and DTOs in sync with server methods.

### Game hub

On connection, `GameHub` checks the optional app version, reads and validates `DtoType` and `Dto`, and requires an access token for registered connections. `GameHubCreateDTO` creates a game; `GameHubAnonymousDTO` and `GameHubRegisteredDTO` join one. `GameService` manages game state, and the hub sends `ConnectionSuccessful`.

Client methods include `GameActionRequestUpdate`, `PlayerReadyRequestUpdate`, `PlayerKickRequestUpdate`, `KeyUpdate`, and `PingUpdate`. Server events include `GamePlayUpdate`, `PlayerUpdate`, `RoundUpdate`, `SpectatorUpdate`, action responses, and `Error`. SignalR groups target players, watchers, or one connection.

### Chat hub

`ChatHub` authenticates the `AccessToken` query parameter and requires an activated user. It accepts `SendGlobalMessage` and broadcasts `ReceiveGlobalMessage`; it can also send recent history based on `LastMessageId`.

Messages must be 2–500 characters. The hub removes control and invisible characters and collapses repeated spaces and newlines. Each connection is limited to 3 messages per 5 seconds; a third identical message within 10 seconds is rejected. Up to 10 recent messages are kept in memory, not persisted.

To add an event, update the shared DTO/constants, server method or send path, and client handler. Validate input and authorization on the server. Event names are strings, so use shared constants to avoid runtime mismatches.

## Authentication and security

`JWT` creates and validates signed tokens. Claims include type, subject (`sub`), role, data, and issue time. Access, refresh, and data tokens use separate signing secrets. User and admin access tokens have different audiences and roles.

For protected controller actions, `AuthMiddleware` reads `[Role(...)]` and expects `Authorization: Bearer <access-token>`. `JWT.Authorize` validates the token, stores its data for the request, and checks the required role.

### Login and refresh

- `UserController.Login` checks credentials and CAPTCHA, creates access and refresh tokens, stores the refresh token, and sets a cookie.
- `AuthController.Refresh` accepts a token from the body or cookie and creates a linked replacement pair.
- `Invalidate` removes a token and its successor chain. `Delete` removes one token and clears its cookies.

Refresh cookies are HttpOnly and Secure, and limited to the refresh-related endpoints. The response DTO returns the access token to the client.

`PasswordService` stores PBKDF2 hashes, not plaintext passwords. It uses a random 16-byte salt, SHA-256, 100,000 iterations, a configured pepper, and fixed-time comparison. Password changes also delete the user's refresh tokens.

`CaptchaValidatorService` checks CAPTCHA for registration and login when `AppSettings.ReCAPTCHA.On` is enabled. `AttemptService` keeps short-lived email/IP counters in memory. Check `Jumpeno.Server/Services/Captcha/AttemptService.cs` for current thresholds.

Admin login checks `ServerSettings.Auth.Admins` and sends a login link by email. Some admin endpoints return database or email settings; do not copy secrets into logs or documentation. Server settings contain development defaults, not production credentials.

## Database and migrations

The server uses Entity Framework Core with the Pomelo MySQL provider to connect to MariaDB. `DB` exposes the `User`, `Password`, `Activation`, and `Refresh` tables. Entities are in `Jumpeno.Server/Services/Database/Entities/`.

- `UserEntity` stores account data; email and name have unique indexes.
- `PasswordEntity` and `ActivationEntity` share the user ID as primary and foreign key.
- `RefreshEntity` stores the token, optional user ID, origin token, and expiry.

`UserService`, `PasswordService`, `ActivationService`, and `RefreshService` contain database operations. `TransactionService.Transaction` commits on success and rolls back on error. Registration uses a transaction to create the user, password, and activation record together.

### Change the schema

1. Update the entity and `DB` model.
2. Stop the server and open a terminal in `Jumpeno.Server`.
3. Run `dotnet ef migrations add <MigrationName>`.
4. Review the migration's `Up` and `Down` methods and its effect on existing data.
5. Start the app and confirm the migration applies to a development database.

Migrations are in `Jumpeno.Server/Services/Database/Migrations/`. Do not edit a migration already applied in production; create a new one instead. At startup, the server retries the MariaDB connection every five seconds, then applies migrations. Adminer is available locally on port `8080` for inspection.

## Services and background jobs

Services hold reusable operations. Controllers and hubs coordinate requests and call services rather than containing all database or email logic.

- `Email` sends localized HTML mail through MailKit SMTP. MailCatcher uses SMTP port `1025` and its web UI is at port `1080`.
- `ActivationCleaner` removes expired unactivated accounts; `RefreshCleaner` removes expired refresh tokens. Both run through `Cron` and create a dependency-injection scope for database work.
- `RequestStorage` stores data in `HttpContext.Items` for the current request only. Do not use it for persistent data.
- `GameService` and `GameEngine` keep active games in memory; `GameHub` handles client communication and `GameController` provides admin controls.

## Translations and localization

Shared resources are in `Jumpeno.Client/Services/Internationalization/Translations/`: `Resource.resx`, `Resource.en.resx`, and `Resource.sk.resx`. The current supported languages are English (`en`, default) and Slovak (`sk`), configured in `Jumpeno.Client/AppSettings.Client.json`.

Use `I18N.T(...)` for user-facing text in server and client code. Add new keys and translations to the resource files, following their existing key style. For parameterized messages, pass a values dictionary; game messages may use placeholders such as `I18N{code}`.

Culture selection depends on request type:

- Pages use the URL prefix or host, then the `AppCulture` cookie.
- API requests may use `Accept-Language`.
- Hubs use the default language; static files skip the custom culture provider.

`CultureController.Redirect` sets the culture cookie. `HeadersMiddleware` sets `Content-Language`.

To add a language, update `Language.Languages` and language/host settings, add a `Resource.<culture>.resx` file, update the `Language` enum if needed, and verify culture selection. The initializer pairs language and host arrays by index, so keep their lengths and order aligned.

## Common changes

| Change | Remember to update |
| --- | --- |
| HTTP endpoint | Shared DTO/validator, controller action, `[Role(...)]` if protected, Swagger metadata |
| Database schema | Entity/model, new migration, and existing-data checks |
| Real-time event | Shared DTO/constants, server method, and client handler |
| Translated text | Resource keys and translations |

When a change affects this guide, update it in the same change.
