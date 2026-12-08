# Jumpeno.Server Developer Wiki

This wiki helps you find the right part of the code when changing server behavior. It assumes basic C# knowledge.

## Start here

1. To run the project locally, start with [Developer Workflow and Configuration](Developer-Workflow-and-Configuration.md).
2. To understand how the server, client, and services fit together, read [Architecture and Server Overview](Architecture-and-Server-Overview.md).
3. Then use the topic below that matches your change.

| If you are changing... | Read |
| --- | --- |
| An HTTP endpoint or request/response | [HTTP API](HTTP-API.md) |
| A live game or chat message | [Real-time Hubs](Real-time-Hubs.md) |
| Login, tokens, or authorization | [Authentication and Security](Authentication-and-Security.md) |
| Stored data or the schema | [Database and Migrations](Database-and-Migrations.md) |
| A translated message or supported language | [Translations and Localization](Translations-and-Localization.md) |
| Reusable server behavior or a recurring task | [Services and Background Work](Services-and-Background-Work.md) |

Source paths are relative to the repository root, for example `Jumpeno.Server/Program.cs`. The server references `Jumpeno.Client`, where many shared models, validators, and message contracts are defined.

> **Keep it current:** when a change affects a route, setting, or example in this wiki, update the relevant page with the code change.
