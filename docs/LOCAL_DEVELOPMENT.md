# Local development

## Prerequisites

- JDK 21 and Maven (check with `java -version` and `mvn -v`).
- Node.js 22 LTS and npm (check with `node -v` and `npm -v`).
- Docker Compose only if using PostgreSQL.

Run the full-stack frontend and backend in separate terminals. The standalone root application is independent.

## H2 (default)

From `backend/`, run `mvn spring-boot:run`. The database is file-based under `backend/data/` when launched from this directory. Stop the backend before taking a filesystem backup of its database. Never commit database files.

From `frontend/`, run `npm ci` followed by `npm run dev`. Use http://localhost:5173. Copy `.env.example` to `.env` only if you need a different API address.

## PostgreSQL

From the repository root, run `docker compose up -d postgres` and `docker compose ps`. The Compose service exposes PostgreSQL on host port 5433.

In PowerShell, from `backend/`:

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5433/caturza_finance"
$env:DB_USER = "caturza"
$env:DB_PASSWORD = "caturza_dev"
mvn spring-boot:run "-Dspring-boot.run.profiles=postgres"
```

The example credentials are for disposable local development only. If running PostgreSQL separately, substitute your actual host, port, database and credentials. Do not publish the API or database on the internet.

## Troubleshooting

- API unavailable: open http://localhost:8080/api/health and check backend logs.
- Port already used: stop the conflicting process or configure PORT and VITE_API_URL.
- CORS error: use the configured frontend origin (default http://localhost:5173).
- PostgreSQL connection refused: check Docker health, DB_URL and the host port.
- Unexpected empty data: confirm which app mode, database profile, calendar year and browser origin you selected.

## Shutdown

Stop the frontend/backend with Ctrl+C. Use `docker compose stop` to stop PostgreSQL without deleting its persistent volume. Do not run `docker compose down -v` unless intentionally deleting the database.
