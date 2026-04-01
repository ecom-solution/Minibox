# Minibox

Minibox is a monorepo-based e-commerce platform built with:

* **Backend:** ASP.NET Core Web API
* **Admin:** Blazor (Interactive Server)
* **Web:** Next.js
* **Database:** PostgreSQL

The project is structured following **Clean Architecture** and **modular monorepo** principles for scalability and maintainability.

---

# 📦 Project Structure

```text
minibox/
├─ src/
│  ├─ backend/
│  ├─ admin/
│  └─ web/
│
├─ contracts/
├─ infra/
├─ .github/workflows/
├─ docs/
├─ tools/
```

---

# 🧠 Architecture Overview

| Layer     | Responsibility             |
| --------- | -------------------------- |
| Backend   | Business logic, API        |
| Admin     | Internal management system |
| Web       | Customer-facing website    |
| Contracts | API schema & communication |
| Infra     | Deployment & environment   |
| CI/CD     | Automation pipelines       |

---

# 🔧 Source Code (`src/`)

## Backend (`src/backend`)

ASP.NET Core API following Clean Architecture.

```text
backend/
├─ apps/
│  └─ Minibox.Api/
│
├─ core/
│  ├─ Minibox.Domain/
│  ├─ Minibox.Application/
│  ├─ Minibox.Contracts/
│  └─ Minibox.Abstractions/
│
├─ infrastructure/
│  ├─ Minibox.Infrastructure/
│  └─ Minibox.Persistence/
│
├─ shared/
│  ├─ Minibox.SharedKernel/
│  └─ Minibox.SharedInfrastructure/
│
└─ tests/
```

### Key Concepts

* **Domain**

  * Entities, ValueObjects, Domain Events
  * No external dependencies

* **Application**

  * Business use cases
  * Orchestrates logic

* **Abstractions**

  * Interfaces (repositories, services)

* **Infrastructure**

  * External integrations (DB, email, caching)

* **Persistence**

  * EF Core, DbContext, migrations

* **SharedKernel**

  * BaseEntity, Result pattern

---

## Admin (`src/admin`)

Blazor-based internal management system.

```text
admin/
├─ src/
│  └─ Minibox.Web.Admin/
│     ├─ Components/
│     ├─ Features/
│     ├─ Services/
│     ├─ State/
│     ├─ Api/
│     ├─ Auth/
│     └─ Config/
│
└─ tests/
```

### Key Concepts

* **Components**

  * Layout, UI reusable elements

* **Features**

  * Feature-based structure (Users, Orders, etc.)

* **Services**

  * API communication

* **State**

  * UI state management

* **Auth**

  * Authentication & authorization

---

## Web (`src/web`)

Next.js application for customer-facing UI.

```text
web/
├─ apps/
│  └─ web/
│     ├─ app/
│     ├─ components/
│     ├─ features/
│     ├─ services/
│     ├─ hooks/
│     ├─ store/
│     ├─ types/
│     └─ utils/
│
├─ packages/
│  ├─ ui/
│  ├─ api-client/
│  ├─ config/
│  └─ types/
│
└─ tests/
```

### Key Concepts

* **app/**

  * Routing (Next.js App Router)

* **features/**

  * Business logic per domain

* **packages/**

  * Shared frontend modules

---

# 🔄 Contracts (`contracts/`)

Defines communication between systems.

```text
contracts/
├─ openapi/
├─ postman/
└─ examples/
```

* OpenAPI (Swagger)
* API testing collections
* Sample payloads

---

# 🐳 Infrastructure (`infra/`)

Deployment and environment configuration.

```text
infra/
├─ compose/
├─ docker/
├─ nginx/
├─ postgres/
└─ scripts/
```

* **compose/** → Docker Compose (dev/staging/prod)
* **docker/** → Dockerfiles per service
* **nginx/** → Reverse proxy config
* **postgres/** → DB setup
* **scripts/** → automation scripts

---

# ⚙️ CI/CD (`.github/workflows/`)

GitHub Actions pipelines.

```text
.github/workflows/
├─ backend.yml
├─ admin.yml
├─ web.yml
└─ deploy.yml
```

Each app is built independently using path-based triggers.

---

# 📚 Documentation (`docs/`)

```text
docs/
├─ architecture/
├─ api/
├─ deployment/
├─ conventions/
├─ onboarding/
└─ adr/
```

* Architecture decisions
* Coding standards
* Setup guides

---

# 🛠 Tools (`tools/`)

Internal development utilities.

```text
tools/
├─ generators/
└─ local/
```

---

# 🚀 Getting Started

## Run locally (Docker)

```bash
docker-compose -f infra/compose/docker-compose.dev.yml up
```

---

# 🧠 Design Principles

* Clean Architecture
* Separation of concerns
* Monorepo with independent apps
* Feature-based frontend structure
* API-first design

---

# 📌 Notes

* Each application is **independently deployable**
* Backend does not depend on UI layers
* Frontend communicates via API contracts only

---

# 👨‍💻 Maintainers

Minibox Team
