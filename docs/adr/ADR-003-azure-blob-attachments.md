# ADR-003: Azure Blob Storage for File Attachments

**Date:** 2026-06-22
**Status:** Accepted
**Author:** Asma Shaikh

---

## Context

Incidents require file attachments — screenshots, logs, diagnostic files. Two storage approaches evaluated:

**Option 1 — Azure Blob Storage**
Store files in Azure Blob, store metadata (filename, URL, size) in Azure SQL.

**Option 2 — Database BLOB storage**
Store files as binary data directly in Azure SQL via `varbinary(max)`.

---

## Decision

**Azure Blob Storage** with metadata in Azure SQL.

---

## Rationale

| Factor | Azure Blob | DB Binary |
|---|---|---|
| Scalability | Unlimited, cheap | DB size grows rapidly |
| Performance | Optimised for large binary data | SQL not optimised for binary reads |
| Cost | ~$0.02/GB/month | SQL storage significantly more expensive |
| CDN/SAS tokens | Native support | Not applicable |
| Backup | Independent of DB backup | Coupled to DB backup |

**Risk identified during planning:**
File size limit mismatch between API Gateway (default 30MB) and Azure Blob (5TB). Without explicit validation, oversized files fail silently at the API layer before reaching Blob Storage.

**Mitigation:** Explicit file size validation in Application layer (max 10MB for MVP) before Blob upload attempt.

---

## Consequences

**Positive:**
- DB stays lean — only metadata stored
- File serving can bypass API via SAS tokens for large files
- Independent scaling of file storage

**Negative:**
- Two storage systems to manage
- Orphaned blobs possible if DB transaction fails after Blob upload

**Mitigation for orphaned blobs:**
- Upload to Blob first, then save metadata to DB
- If DB save fails — schedule blob for deletion via cleanup job
- Azure Blob lifecycle policies clean up orphaned files after 7 days
