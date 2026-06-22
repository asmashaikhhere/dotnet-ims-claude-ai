# ADR-001: Clean Architecture over Modular Monolith

**Date:** 2026-06-22
**Status:** Accepted
**Author:** Asma Shaikh

---

## Context

Building a Mini Incident Management System as an MVP with a 3-day delivery target. Two architecture options were considered:

**Option 1 — Clean Architecture (Monolith)**
Single deployable unit with layered separation: Domain, Application, Infrastructure, API.

**Option 2 — Modular Monolith**
Bounded contexts as independent modules within a single process — each with its own domain, application, and infrastructure layer.

The system requirements:
- Internal IT team usage only
- ~10-20 incidents per day
- 3-day MVP build target
- Small team (1-2 developers)
- Must be extensible to Modular Monolith later if needed

---

## Decision

**Clean Architecture** for the MVP.

---

## Rationale

| Factor | Clean Architecture | Modular Monolith |
|---|---|---|
| Build speed | Fast — less upfront design | Slower — module boundaries add complexity |
| Team size fit | Ideal for 1-2 devs | Better for 3+ devs |
| Migration path | Can evolve to Modular Monolith by reorganising folders | Already structured correctly |
| Risk | Lower for MVP scope | Higher — over-engineering risk |
| Testability | High | High |

**Key insight from Claude AI planning session:**
> *"Structure your solution so modules are loosely coupled from day one — migrating to Modular Monolith later becomes a folder reorganisation, not a rewrite."*

This means: use feature folders inside the Application layer, avoid cross-feature dependencies, and treat each feature as if it were a future module boundary.

---

## Consequences

**Positive:**
- Faster to build for MVP scope
- Clear layer separation — Domain, Application, Infrastructure, API
- Easy to test — domain logic has no infrastructure dependencies
- Migration path to Modular Monolith is low-risk

**Negative:**
- Not ideal if the system grows to 10+ bounded contexts
- Shared domain model can become complex at scale

**Revisit trigger:**
If the system grows beyond 5 distinct business domains or team size exceeds 5 developers — re-evaluate Modular Monolith migration.
