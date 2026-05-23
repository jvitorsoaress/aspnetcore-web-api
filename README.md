<!-- GITHUB BADGES LINK: https://shields.io/ -->

# aspnetcore-web-api

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-5C2D91?style=for-the-badge&logo=dotnet)
![C#](https://img.shields.io/badge/C%23-Programming-239120?style=for-the-badge&logo=c-sharp)
![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-Data_Access-6DB33F?style=for-the-badge)
![JWT](https://img.shields.io/badge/Auth-JWT-black?style=for-the-badge&logo=jsonwebtokens)
![Swagger](https://img.shields.io/badge/API-Swagger-85EA2D?style=for-the-badge&logo=swagger)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker)
![SQL Server](https://img.shields.io/badge/Database-SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver)
![Architecture](https://img.shields.io/badge/Architecture-Clean_Architecture-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Enterprise-style backend API built with ASP.NET Core 8 following clean architecture principles and modern backend development practices.

The project includes authentication and authorization with JWT, layered architecture, Entity Framework Core, validation, logging, Docker support, and API documentation with Swagger.

Designed to simulate real-world enterprise scenarios focused on scalability, maintainability, and long-term project organization.

---

## Overview

This project demonstrates how a modern backend API can be structured in professional environments using ASP.NET Core and .NET 8.

The main focus is not only exposing endpoints, but also building a maintainable, scalable, and production-oriented architecture commonly used in enterprise applications.

---

## Architecture

The solution follows a layered architecture with clear separation of responsibilities.

### Layers

- **API Layer**
  - Endpoints
  - Middleware
  - Authentication & Authorization
  - Request/Response handling

- **Application Layer**
  - Business use cases
  - Services
  - DTOs
  - Validation

- **Domain Layer**
  - Core business rules
  - Entities
  - Contracts and abstractions

- **Infrastructure Layer**
  - Database access
  - External services
  - Logging and persistence concerns

---

## Tech Stack

### Backend
- .NET 8
- ASP.NET Core Web API
- C#

### Architecture & Patterns
- Clean Architecture
- Dependency Injection
- Repository Pattern
- CQRS principles

### Data Access
- Entity Framework Core
- SQL Server / PostgreSQL

### Authentication & Security
- JWT Authentication
- Role-based Authorization

### Validation & Documentation
- FluentValidation
- Swagger / OpenAPI

### Observability
- Serilog
- Structured Logging
- Global Exception Handling

### DevOps & Infrastructure
- Docker
- Environment-based configuration

### Testing
- xUnit
- FluentAssertions
- Moq

---

## Features

- RESTful API design
- JWT authentication and authorization
- Global exception handling
- Request validation
- Structured logging
- Swagger API documentation
- Environment-based configuration
- Pagination and filtering
- Health checks
- Docker support
- Clean and scalable project structure

---

## Key Design Decisions

- Thin controllers with separated business logic
- Clear separation between layers
- DTO-driven API responses
- Dependency injection across the application
- Focus on readability and maintainability
- Pragmatic and scalable architecture decisions

---

## What This Project Demonstrates

- Modern ASP.NET Core backend development
- Enterprise-style API organization
- Scalable and maintainable architecture
- Clean coding practices
- Real-world backend structure
- Production-oriented development practices

---

## Folder Structure

```txt
src/
 ├── Api
 ├── Application
 ├── Domain
 ├── Infrastructure

tests/
 ├── UnitTests
 ├── IntegrationTests
```

---

## How to Run

### Requirements

- .NET 8 SDK
- SQL Server or PostgreSQL
- Docker (optional)

### Running Locally

```bash
# Clone repository
git clone https://github.com/jvitorsoaress/aspnetcore-web-api.git

# Navigate to project
cd aspnetcore-web-api

# Restore dependencies
dotnet restore

# Apply migrations
dotnet ef database update

# Run application
dotnet run
```

---

## Environment Variables

Example:

```env
ConnectionStrings__DefaultConnection=
Jwt__Key=
Jwt__Issuer=
Jwt__Audience=
```

---

## Future Improvements

- Redis caching
- Background jobs
- Distributed tracing
- Rate limiting
- CI/CD pipelines
- Kubernetes deployment
- Full integration testing coverage

---

## Final Notes

This project prioritizes maintainability, scalability, and clean project organization over unnecessary complexity.

The architecture and practices used here reflect approaches commonly adopted in modern enterprise backend applications.