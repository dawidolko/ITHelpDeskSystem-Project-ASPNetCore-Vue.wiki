# FAQ

### Which port is the API on?

`dotnet run` listens on http://localhost:5000. The development Docker stack maps it to 5001, so Swagger is at http://localhost:5001/swagger there. In production the API is not published; it is reached through `/api` on the frontend domain.

### The frontend cannot reach the API.

`src/services/api.ts` uses `VITE_API_URL` and falls back to `http://localhost:5000/api`. `VITE_API_URL` is baked in at build time, so a rebuilt Docker image is needed after changing it. CORS in `Program.cs` allows only `http://localhost:5173`, `5174`, `3000` and `8080`; add your origin there if you serve the SPA elsewhere.

### How long is a login valid?

Seven days. `AuthController` sets the token expiry with `AddDays(7)`. The README mentions a `Jwt:ExpiryMinutes` setting, but `appsettings.json` has no such key and the code does not read one.

### Do I have to run migrations by hand?

Not in Docker: `Program.cs` calls `Database.Migrate()` and `DbSeeder.Initialize()` on start, retrying while MySQL comes up. Locally, `dotnet ef database update` (or just `dotnet run`) creates the schema.

### Are internal notes hidden from regular users?

Only in part. Users can open only their own tickets, but `GET /api/tickets/{id}` returns all comments of that ticket, including those with `isInternal: true`, and `POST /api/tickets/{id}/comments` does not check the role before accepting `isInternal`. The UI marks internal notes; the API does not filter them.

### How is "overdue" decided?

By ticket age against the priority: Critical after 4 hours, High after 24, Medium after 72 and Low after 168 hours (`TicketsController`). The `isOverdue` filter uses the same rule.

### The deploy workflow is green but nothing was deployed.

If `SERVER_IP`, `SERVER_USER` or `SSH_PRIVATE_KEY` is missing, the workflow skips the deploy job on purpose and only leaves a notice. The deploy job also fails early if `.tools/docker/.env` does not exist on the server.

### Is Swagger available in production?

`Program.cs` calls `UseSwagger()` and `UseSwaggerUI()` without an environment check, so the API serves Swagger in every environment. In the production stack the backend is only reachable through the frontend's `/api/` proxy, so `/swagger` is not routed from outside.
