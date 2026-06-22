# ADR-002: EF Core over Dapper

**Date:** 2026-06-22
**Status:** Accepted
**Author:** Asma Shaikh

---

## Context

Choosing a data access strategy for the Incident Management System. Two primary options evaluated:

**Option 1 — EF Core 10**
Full ORM with change tracking, migrations, LINQ queries, and relationship management.

**Option 2 — Dapper**
Lightweight micro-ORM — raw SQL with object mapping.

---

## Decision

**EF Core 10** for all data access.

---

## Rationale

| Factor | EF Core | Dapper |
|---|---|---|
| Domain complexity | Handles relationships cleanly | Manual JOIN management |
| Migrations | Built-in — schema evolution managed | Manual scripts |
| Optimistic concurrency | Built-in `[Timestamp]` / `RowVersion` | Manual implementation |
| Audit trail | Interceptors for automatic auditing | Manual |
| Query performance | Good with projections + AsNoTracking | Excellent |
| Learning curve | Moderate | Low |

**Key factors for this decision:**
- `Incident → Attachment → AuditEntry` relationships benefit from EF Core's Include/navigation properties
- Optimistic concurrency (`RowVersion`) is a first-class EF Core feature
- Automatic audit trail via `SaveChanges` interceptors saves significant boilerplate
- Migration management for a 3-day build is significantly faster with EF Core

---

## Consequences

**Positive:**
- Concurrency, auditing, and migrations handled by the framework
- Cleaner domain model — entities own their relationships
- Faster MVP delivery

**Negative:**
- Risk of N+1 queries if navigation properties used carelessly
- Performance-sensitive reporting queries may need raw SQL or Dapper alongside EF Core

**Mitigation:**
- All read queries use `.AsNoTracking()` and `.Select()` projection to DTOs
- `ValidateOnBuild = true` enabled to catch misconfigured registrations at startup
- Complex reporting queries will use `FromSqlRaw` if needed
