# CLAUDE.md — Incident Management System Context

> This file loads project context into Claude AI sessions automatically.
> Updated as the project evolves.

---

## Project Overview

Mini Incident Management System — .NET 10, Clean Architecture, Azure.
Built as part of a LinkedIn series documenting AI-assisted development.

## Stack

- **Backend:** ASP.NET Core (.NET 10), C# 13
- **ORM:** EF Core 10 + Azure SQL
- **Messaging:** MediatR (CQRS pattern)
- **Storage:** Azure Blob Storage
- **Notifications:** Azure Functions
- **Secrets:** Azure Key Vault
- **Frontend:** React 19

## Architecture

Clean Architecture with feature folders inside Application layer.
- `IMS.Domain` — entities, value objects, domain events. No infrastructure dependencies.
- `IMS.Application` — CQRS commands/queries via MediatR. Depends on Domain only.
- `IMS.Infrastructure` — EF Core, Azure services. Implements Application interfaces.
- `IMS.Api` — controllers, middleware, DI registration.

## Key Decisions (see /docs/adr for full ADRs)

- ADR-001: Clean Architecture over Modular Monolith for MVP
- ADR-002: EF Core over Dapper — concurrency + auditing built-in
- ADR-003: Azure Blob Storage — metadata in SQL, files in Blob

## Domain Rules

- `Status` is a **value object** — not a string or enum. Valid transitions: Open → InProgress → Resolved. No skipping states.
- `AuditEntry` is **append-only** — never updated or deleted.
- `RowVersion` on `Incident` — optimistic concurrency via `[Timestamp]`.
- File attachments — max 10MB, types: jpg/png/pdf/txt/log only.
- `OperationCanceledException` — never catch in request pipeline.

## Coding Conventions

- Always use `async/await` — no `.Result` or `.Wait()`
- Always use `ConfigureAwait(false)` in Infrastructure layer
- Read queries — always `AsNoTracking()` + `.Select()` projection to DTO
- Constructor injection only — no service locator
- `GetRequiredService` — never `GetService`
- `throw` to rethrow — never `throw ex`
- Global exception handler via `IExceptionHandler` — no try/catch in controllers
- `ValidateScopes = true` and `ValidateOnBuild = true` in all environments

## Naming Conventions

- Commands: `CreateIncidentCommand`, `UpdateIncidentStatusCommand`
- Queries: `GetIncidentByIdQuery`, `GetIncidentsQuery`
- Handlers: `CreateIncidentCommandHandler`, `GetIncidentByIdQueryHandler`
- DTOs: `IncidentDto`, `IncidentSummaryDto`, `CreateIncidentRequest`
- Exceptions: `NotFoundException`, `ConflictException`, `ValidationException`

## Current Build Status

- [ ] Domain layer
- [ ] Application layer (CQRS)
- [ ] Infrastructure layer (EF Core + Azure)
- [ ] API layer
- [ ] React frontend
- [ ] Azure deployment
