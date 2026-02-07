# FoodDeliveryApp

A .NET 10 microservices-based food delivery platform built with clean architecture principles. Each service is independently deployable and communicates asynchronously via RabbitMQ.

## Architecture

The solution follows a **clean/onion architecture** per service with four layers:

- **Domain** — Core entities and business rules (no external dependencies)
- **Application** — Use cases, service interfaces, and orchestration logic
- **Infrastructure** — External concerns: messaging (RabbitMQ), persistence (EF Core InMemory)
- **WebApi** — Minimal API endpoints exposing the service to the outside world

## Services

| Service | Responsibility |
|---|---|
| **OrderService** | Manages order lifecycle — creation, updates, and status tracking |
| **PaymentService** | Handles payment processing and transaction management |
| **KitchenService** | Manages kitchen operations — order preparation and readiness |
| **NotificationService** | Sends notifications to customers and internal systems |
| **Shared.Contracts** | Shared DTOs, events, and enums used across services |

## Project Structure

```
FoodDeliveryApp/
├── docker-compose.yml
├── FoodDeliveryApp.slnx
└── src/
    ├── Shared.Contracts/        # Shared events, DTOs, enums
    ├── OrderService/
    │   ├── OrderService.Domain/
    │   ├── OrderService.Application/
    │   ├── OrderService.Infrastructure/
    │   └── OrderService.WebApi/
    ├── PaymentService/
    │   ├── PaymentService.Domain/
    │   ├── PaymentService.Application/
    │   ├── PaymentService.Infrastructure/
    │   └── PaymentService.WebApi/
    ├── KitchenService/
    │   ├── KitchenService.Domain/
    │   ├── KitchenService.Application/
    │   ├── KitchenService.Infrastructure/
    │   └── KitchenService.WebApi/
    └── NotificationService/
        ├── NotificationService.Domain/
        ├── NotificationService.Application/
        ├── NotificationService.Infrastructure/
        └── NotificationService.WebApi/
```

## Tech Stack

- **.NET 10** — Target framework
- **Minimal APIs** — Lightweight HTTP endpoints
- **Entity Framework Core InMemory** — Development data persistence
- **RabbitMQ** — Asynchronous inter-service messaging
- **Swashbuckle** — Swagger/OpenAPI documentation

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Docker](https://www.docker.com/) (for RabbitMQ)

## Getting Started

### 1. Start RabbitMQ

```bash
docker compose up -d
```

RabbitMQ Management UI will be available at `http://localhost:15672` (guest/guest).

### 2. Build the Solution

```bash
dotnet build FoodDeliveryApp.slnx
```

### 3. Run a Service

```bash
dotnet run --project src/OrderService/OrderService.WebApi
```

## License

This project is licensed under the MIT License.
