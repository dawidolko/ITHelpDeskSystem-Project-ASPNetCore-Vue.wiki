# Getting Started

## Prerequisites

- .NET SDK 9.0 (`<TargetFramework>net9.0</TargetFramework>`) and the `dotnet-ef` tool
- Node.js with npm (README: 18 or newer, 20 recommended; the frontend Docker image uses Node 18)
- MySQL 8.0
- For Docker: Docker with Docker Compose

## Run with Docker

```bash
git clone https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue.git
cd ITHelpDeskSystem-Project-ASPNetCore-Vue/.tools/docker
docker compose up -d       # or ./start.sh / start.bat
```

| Service | Default URL |
| --- | --- |
| Frontend | http://localhost:8080 |
| API | http://localhost:5001 |
| Swagger UI | http://localhost:5001/swagger |
| MySQL | localhost:3307 |

The backend applies EF Core migrations and seeds the database on start. Ports and credentials can be overridden, see [[Deployment]].

![Login page with email and password fields](https://raw.githubusercontent.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/main/docs/screenshots/login.webp)

## Run locally

### Database

Create the database and user named in `backend/appsettings.json` (`helpdesk_db` / `helpdesk_user`; the README has the SQL), or change the `ConnectionStrings:DefaultConnection` value to your own.

### Backend

```bash
cd backend
dotnet tool install --global dotnet-ef
dotnet restore
dotnet ef database update
dotnet run                 # http://localhost:5000, Swagger at /swagger
```

`backend/start.sh` / `start.bat` do the same (installing `dotnet-ef` if missing). `dotnet watch run` gives hot reload.

### Frontend

```bash
cd frontend
npm install
npm run dev                # http://localhost:5173
```

The API address comes from `VITE_API_URL` and defaults to `http://localhost:5000/api` (`src/services/api.ts`). `frontend/start.sh` / `start.bat` install dependencies if needed and run `npm run dev`.

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run build` | `vue-tsc && vite build` |
| `npm run preview` | `vite preview` |

## Trying the API

[`backend/api-test.http`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/backend/api-test.http) has ready-made requests. Seeded login accounts (admin, technician, user) are listed in the README's "Sample Data" section and created by `backend/Data/DbSeeder.cs`.

## Tests

There is no test project in the repository.
