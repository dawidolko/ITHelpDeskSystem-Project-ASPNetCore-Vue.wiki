# Architecture

Diagrams: [`docs/diagrams/app-layer.svg`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/docs/diagrams/app-layer.svg) and [`docs/diagrams/architecture.svg`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/docs/diagrams/architecture.svg).

## Folder structure

```text
ITHelpDeskSystem-Project-ASPNetCore-Vue/
├── backend/
│   ├── Controllers/      # AuthController, TicketsController, UsersController
│   ├── Data/             # HelpDeskContext (EF Core), DbSeeder
│   ├── DTOs/             # AuthDtos, TicketDtos (query parameters, paged result, statistics)
│   ├── Models/           # Ticket, User, Comment, Enums
│   ├── Migrations/
│   ├── Swagger/          # EnumSchemaFilter
│   ├── Program.cs        # DI, JWT, CORS, Swagger, health, migrate + seed on start
│   └── appsettings.json
├── frontend/
│   └── src/
│       ├── pages/        # Dashboard, Tickets (list, create, detail), Statistics, Users, Login, Register, 404
│       ├── components/   # Pagination, SearchInput, StatusBadge, navigation, footer
│       ├── services/     # api.ts (Axios), ticketService, userService
│       ├── stores/       # Pinia: authStore, ticketStore, userStore
│       └── routes/routes.ts
├── docs/                 # documentation, diagrams, screenshots
├── .tools/docker/        # dev and prod compose, Dockerfiles, nginx configs
└── .github/workflows/deploy.yml
```

## API

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | public |
| GET | `/api/tickets` (query parameters below) | signed in; role User sees only own tickets |
| GET | `/api/tickets/{id}` | signed in; User only own |
| POST | `/api/tickets` | signed in |
| PUT | `/api/tickets/{id}` | signed in |
| DELETE | `/api/tickets/{id}` | Admin |
| POST | `/api/tickets/{id}/comments` | signed in |
| GET | `/api/tickets/statistics` | signed in |
| GET | `/api/users` | Admin, Technician |
| GET | `/api/users/technicians`, `/api/users/{id}` | signed in |
| POST / PUT / DELETE | `/api/users`, `/api/users/{id}`, `/api/users/{id}/role` | Admin |
| GET | `/api/health` | public |

Ticket list parameters: `page` (from 1), `pageSize` (1-100, default 10), `search` (max 200 characters), `status`, `priority`, `category`, `assignedToId`, `createdById`, `isOverdue`, `sortBy` (`id`, `title`, `status`, `priority`, `category`, `createdAt`, `updatedAt`, `viewcount`) and `sortOrder` (`asc`, `desc`). Invalid values return 400.

## Data model

```mermaid
erDiagram
    USER ||--o{ TICKET : creates
    USER ||--o{ TICKET : "assigned to"
    TICKET ||--o{ COMMENT : has
    USER ||--o{ COMMENT : writes
```

## Request flow

```mermaid
flowchart LR
    B[Browser] -->|SPA| N[Nginx]
    B -->|Axios, Bearer JWT, VITE_API_URL| A[ASP.NET Core API :5000]
    N -.->|prod only: /api/ proxy| A
    A -->|EF Core, Pomelo| DB[(MySQL 8)]
```

In local and development Docker setups the browser calls the API directly (`http://localhost:5000/api` or `http://localhost:5001/api`). In production the frontend is built with `VITE_API_URL=/api` and Nginx forwards `/api/` to the backend, which is not published outside the Docker network.

![Application Architecture](https://raw.githubusercontent.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/main/docs/diagrams/architecture.svg)
