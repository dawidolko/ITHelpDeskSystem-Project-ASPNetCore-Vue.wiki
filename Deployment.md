# Deployment

The live instance is [ithelpdesk.dawidolko.pl](https://ithelpdesk.dawidolko.pl) (`CNAME` in the repository root). It is deployed by one GitHub Actions workflow.

## deploy.yml

[`.github/workflows/deploy.yml`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/.github/workflows/deploy.yml) runs on every push to `main` and on `workflow_dispatch`:

1. **verify** - validates `.tools/docker/docker-compose.prod.yml` with placeholder values (`docker compose config`).
2. **sekrety** - checks the secrets `SERVER_IP`, `SERVER_USER` and `SSH_PRIVATE_KEY`. If any is missing, the run ends green and deploy is skipped.
3. **deploy** - over SSH: `cd /var/www/ithelpdesk`, `git fetch` and `git reset --hard origin/main`, stop if `.tools/docker/.env` is missing, then `docker compose -f .tools/docker/docker-compose.prod.yml --env-file .tools/docker/.env up -d --build` and poll `http://127.0.0.1:8130/` until it answers 200, 301 or 302.

```mermaid
flowchart LR
    A[push to main] --> V[verify compose]
    A --> S[check SSH secrets]
    V --> D{secrets present?}
    S --> D
    D -->|yes| E[SSH: git reset + compose prod up --build]
    D -->|no| K[skip deploy]
    E --> F[frontend Nginx on 127.0.0.1:8130]
    F --> P[server reverse proxy: ithelpdesk.dawidolko.pl]
```

## Production stack

[`docker-compose.prod.yml`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/.tools/docker/docker-compose.prod.yml):

| Service | Image / build | Exposed | Notes |
| --- | --- | --- | --- |
| `mysql` | mysql:8.0 | no | reduced memory settings, 320 MB limit |
| `backend` | `Dockerfile.backend` (dotnet/sdk:9.0 build, dotnet/aspnet:9.0 runtime) | no | listens on 5000, `ASPNETCORE_ENVIRONMENT=Production` |
| `frontend` | `Dockerfile.frontend` (node:18-alpine build, nginx:alpine) with `VITE_API_URL=/api` | `127.0.0.1` and the Docker bridge, port `FRONTEND_PORT` (default 8130) | `nginx.prod.conf` proxies `/api/` to the backend |

TLS and ports 80/443 are handled by a reverse proxy on the server, outside this repository. The backend runs EF Core migrations and the seeder at start-up (`Program.cs`), with retries while MySQL starts.

## Development stack

[`docker-compose.yml`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/.tools/docker/docker-compose.yml) publishes all three services: frontend on `FRONTEND_PORT` (8080), backend on `BACKEND_PORT` (5001), MySQL on `MYSQL_PORT` (3307), and builds the frontend with `VITE_API_URL` defaulting to `http://localhost:5001/api`.

## Secrets and variables

GitHub secrets: `SERVER_IP`, `SERVER_USER`, `SSH_PRIVATE_KEY`.

Server file `.tools/docker/.env` (template [`.env.example`](https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/blob/main/.tools/docker/.env.example)):

| Name | Purpose |
| --- | --- |
| `FRONTEND_PORT` | Host port for the frontend container |
| `MYSQL_ROOT_PASSWORD` | MySQL root password |
| `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Application database and user |
| `JWT_KEY` | JWT signing key (at least 32 characters) |
| `JWT_ISSUER`, `JWT_AUDIENCE` | JWT issuer and audience |

The development compose also reads `BACKEND_PORT`, `MYSQL_PORT` and `VITE_API_URL`. In the backend they map to the ASP.NET Core settings `ConnectionStrings__DefaultConnection`, `Jwt__Key`, `Jwt__Issuer` and `Jwt__Audience` (`appsettings.json` keys `ConnectionStrings:DefaultConnection`, `Jwt:Key`, `Jwt:Issuer`, `Jwt:Audience`).
