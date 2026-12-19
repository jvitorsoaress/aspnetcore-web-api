<div align="center">

# ASP.NET Core Task API

**Task management REST API built with ASP.NET Core Web API: a study case on API fundamentals done properly.**

[![Last commit](https://img.shields.io/github/last-commit/jvitorsoaress/aspnetcore-web-api)](https://github.com/jvitorsoaress/aspnetcore-web-api/commits/main)
[![License](https://img.shields.io/github/license/jvitorsoaress/aspnetcore-web-api)](LICENSE)
![Status](https://img.shields.io/badge/status-in%20development-yellow)

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-9-512BD4?logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?logo=swagger&logoColor=black)

</div>

---

## Overview

**Goal**: practice the core of ASP.NET Core Web API (controllers, routing, model binding, DTOs, status codes, validation and EF Core persistence) on a small but non-trivial domain.

**Domain**: a task manager with two entities in a one-to-many relation: a `Projeto` has many `Tarefas`. Each task has a `Status` (to do, in progress, done), a `Prioridade` and an optional due date. That is enough to cover nested routes, foreign keys, filtering by status, enum serialization and delete restrictions.

**Starting point**: the project began from the official Microsoft `TodoItems` tutorial, which is the code you will find today. It is the base that will be evolved into the domain above.

**Out of scope**: authentication, a front-end and multi-project architectures. This is intentionally a single Web API project.

---

## Features

- [x] `TodoItems` CRUD endpoints with async EF Core calls
- [x] DTOs instead of exposing entities (prevents over-posting of the `Secret` field)
- [x] Swagger UI in the Development environment
- [x] EF Core with SQLite and migrations
- [ ] Domain entities: `Projeto` and `Tarefa` (with `Status` and `Prioridade` enums)
- [ ] Seed data
- [ ] Input validation and RFC 7807 `ProblemDetails` error responses
- [ ] Business rules: unique project name, no deleting a project that still has open tasks, optimistic concurrency
- [ ] Paging, filtering (by status/priority) and sorting on the task list

---

## Design Decisions

| Decision | Reason | Trade-off |
|---|---|---|
| Single Web API project | A CRUD does not justify Clean Architecture layers | Less structure if the domain grows |
| `DbContext` injected directly, no generic repository | EF Core already acts as Unit of Work and repository | Controllers depend on EF Core |
| DTOs instead of binding entities | Stable API contract; prevents over-posting | Manual mapping code |
| SQLite | Clone and run with no database server | Not representative of production databases |
| `dotnet-ef` as a local tool | Same EF CLI version for everyone via `dotnet tool restore` | One more step on the first run |

---

## Project Structure

```text
.
├── .config/        # Local .NET tools manifest (dotnet-ef)
├── Controllers/    # API controllers (TodoItemsController)
├── Data/           # EF Core DbContext
├── Dtos/           # Request/response contracts exposed by the API
├── Migrations/     # EF Core migrations
├── Models/         # Domain entities persisted by EF Core
├── Properties/     # Launch profiles (ports, environment)
└── Program.cs      # Service registration and request pipeline
```

---

## Getting Started

### Prerequisites

- [.NET SDK 8.0+](https://dotnet.microsoft.com/download)

### Running

```bash
git clone https://github.com/jvitorsoaress/aspnetcore-web-api.git
cd aspnetcore-web-api
dotnet restore
dotnet tool restore         # installs dotnet-ef from .config/dotnet-tools.json
dotnet ef database update   # creates app.db from the migrations
dotnet run
```

The API runs at `http://localhost:5047` (or `https://localhost:7288` with the `https` profile) and Swagger UI at `http://localhost:5047/swagger`.

> The SQLite database file (`app.db`) is created in the project folder and ignored by Git. Delete it and run `dotnet ef database update` again to start from scratch.

---

## API Endpoints

Current endpoints (tutorial base):

| Method | Endpoint | Description | Success |
|---|---|---|---|
| `GET` | `/api/TodoItems` | List all items | `200 OK` |
| `GET` | `/api/TodoItems/{id}` | Get one item | `200 OK` |
| `POST` | `/api/TodoItems` | Create an item | `201 Created` |
| `PUT` | `/api/TodoItems/{id}` | Replace an item | `204 No Content` |
| `DELETE` | `/api/TodoItems/{id}` | Delete an item | `204 No Content` |

Unknown ids return `404 Not Found`; a `PUT` whose route id differs from the body id returns `400 Bad Request`.

---

## Roadmap

1. Domain entities `Projeto` and `Tarefa`, replacing `TodoItem`
2. Seed data
3. Nested routes (`/api/projetos/{id}/tarefas`), validation and `ProblemDetails`
4. Business rules and error handling (uniqueness, restricted delete, concurrency)
5. Paging, filtering and sorting
6. Integration tests with `WebApplicationFactory` and final README review

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

## Author

**João Vitor Soares**

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/jvitorsoaress)
