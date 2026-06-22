# Entity Relationship Diagram

> Generated with Claude AI assistance — reviewed and corrected by Asma Shaikh
> 
> **What Claude missed:** `RowVersion` for optimistic concurrency — added manually
> **What Claude got wrong:** `Status` as string enum — corrected to value object

```mermaid
erDiagram
    INCIDENT {
        int Id PK
        string Title
        string Description
        string Severity "Low | Medium | High"
        string Status "Open | InProgress | Resolved"
        datetime CreatedAt
        datetime UpdatedAt
        byte[] RowVersion "optimistic concurrency"
    }

    ATTACHMENT {
        int Id PK
        int IncidentId FK
        string FileName
        string BlobUrl
        string ContentType
        long FileSizeBytes
        datetime UploadedAt
        string UploadedBy
    }

    AUDIT_ENTRY {
        int Id PK
        int IncidentId FK
        string Action
        string ChangedBy
        string OldValue
        string NewValue
        datetime ChangedAt
    }

    INCIDENT ||--o{ ATTACHMENT : "has"
    INCIDENT ||--o{ AUDIT_ENTRY : "logs"
```

## Key Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| `Status` type | Value object | Encapsulates valid transitions — prevents invalid state from outside |
| `RowVersion` | `byte[]` timestamp | Optimistic concurrency — concurrent updates detected cleanly |
| `AuditEntry` | Append-only | No updates or deletes — full audit trail preserved |
| `BlobUrl` | Stored in DB | Metadata in SQL, file in Blob — separation of concerns |

## Concurrency Strategy

`RowVersion` on `Incident` enables optimistic concurrency via EF Core:

```csharp
public class Incident
{
    public int Id { get; private set; }
    public string Title { get; private set; }
    public IncidentStatus Status { get; private set; }

    [Timestamp]
    public byte[] RowVersion { get; private set; }
}
```

When two engineers update the same incident simultaneously — the second `SaveChangesAsync()` throws `DbUpdateConcurrencyException` rather than silently overwriting.
