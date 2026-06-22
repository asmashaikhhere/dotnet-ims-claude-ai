# 🏥 Mini Incident Management System — Built with Claude AI

> A step-by-step series documenting how I built a real .NET 10 system using Claude AI as my technical partner — from architecture decisions to working code.

[![.NET](https://img.shields.io/badge/.NET-10.0-purple)](https://dotnet.microsoft.com)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Series](https://img.shields.io/badge/LinkedIn-Series-0077B5)](https://www.linkedin.com/in/asma-shaikh-615560179)

---

## 📖 About This Series

This repo accompanies a LinkedIn series showing exactly how senior engineers use AI in their development workflow — not as a code generator, but as a **technical partner**.

Every prompt, every decision, every mistake Claude made (and I caught) is documented here.

**Series posts:**
- ✅ Post 1 — Plan Mode: Brainstorming the system with Claude AI
- ✅ Post 2 — Documentation: ERD, ADRs, API contracts with Claude AI
- 🔜 Post 3 — API Contract + README
- 🔜 Post 4 — Day 1: Backend API with Claude as pair programmer
- 🔜 Post 5 — Day 2: Azure integrations
- 🔜 Post 6 — Day 3: React frontend

---

## 🎯 What We're Building

A **Mini Incident Management System** — a lightweight internal tool for logging and tracking technical incidents.

**Core features:**
- Log and track incidents (Title, Description, Severity, Status)
- File attachments via Azure Blob Storage
- Status updates — Open → In Progress → Resolved
- Audit trail — every change logged
- Email notifications via Azure Functions
- React frontend

---

## 🏗️ Architecture

**Clean Architecture** — chosen for MVP scope. Fast to build, easy to extend.

```
dotnet-ims-claude-ai/
├── src/
│   ├── IMS.Api                    # ASP.NET Core — controllers, middleware
│   ├── IMS.Application            # CQRS, MediatR, use cases
│   ├── IMS.Domain                 # Entities, value objects, domain events
│   └── IMS.Infrastructure         # EF Core, Azure Blob, Azure Functions
├── tests/
│   ├── IMS.UnitTests
│   └── IMS.IntegrationTests
└── docs/
    ├── adr/                       # Architecture Decision Records
    └── diagrams/                  # ERD and architecture diagrams
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | ASP.NET Core (.NET 10) |
| ORM | EF Core 10 + Azure SQL |
| Messaging | MediatR (CQRS) |
| File Storage | Azure Blob Storage |
| Notifications | Azure Functions |
| Secrets | Azure Key Vault |
| Frontend | React 19 |
| Testing | xUnit + Testcontainers |

---

## ☁️ Azure Services

| Service | Purpose |
|---|---|
| **Azure SQL** | Primary database |
| **Azure Blob Storage** | File attachments |
| **Azure Functions** | Email notifications on incident creation |
| **Azure Key Vault** | Connection strings and secrets |
| **Azure App Service** | API hosting |

---

## 🚀 Getting Started

### Prerequisites
- .NET 10 SDK
- Azure subscription (or Azurite for local emulation)
- Node.js 20+ (for React frontend)

### Environment Variables

```env
ConnectionStrings__DefaultConnection=your_azure_sql_connection
Azure__BlobStorage__ConnectionString=your_blob_connection
Azure__KeyVault__Uri=https://your-keyvault.vault.azure.net/
```

### Run locally

```bash
git clone https://github.com/asmashaikhhere/dotnet-ims-claude-ai
cd dotnet-ims-claude-ai
dotnet restore
dotnet run --project src/IMS.Api
```

---

## 📋 Architecture Decision Records

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](docs/adr/ADR-001-clean-architecture.md) | Clean Architecture over Modular Monolith | ✅ Accepted |
| [ADR-002](docs/adr/ADR-002-efcore-over-dapper.md) | EF Core over Dapper | ✅ Accepted |
| [ADR-003](docs/adr/ADR-003-azure-blob-attachments.md) | Azure Blob Storage for attachments | ✅ Accepted |

---

## 🤖 How Claude AI Was Used

This project documents the full AI-assisted development workflow:

- **Plan Mode** — architecture decisions before any code
- **Documentation** — ERD, ADRs, API contracts
- **Pair programming** — code generation with senior review
- **Code review** — catching what Claude missed

Every prompt used is documented in the series posts.

---

## 📝 License

MIT — free to use, fork, and build on.

---

## 👩‍💻 Author

**Asma Shaikh** — Engineering Manager · Senior .NET Architect · Azure

- LinkedIn: [linkedin.com/in/asma-shaikh-615560179](https://linkedin.com/in/asma-shaikh-615560179)
- Topmate: [topmate.io/asma_shaikh21](https://topmate.io/asma_shaikh21)
- GitHub: [github.com/asmashaikhhere](https://github.com/asmashaikhhere)
