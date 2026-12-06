# Fincat — Caturza Financing Statement

Fincat is a personal finance application for tracking income, expenses, monthly balances and annual financial performance in Philippine pesos (PHP).

## Choose an application mode

| Mode | Interface | Storage |
|---|---|---|
| Standalone | Root HTML, CSS and JavaScript | Browser localStorage |
| Full stack | React, TypeScript and Vite | Spring Boot REST API with H2 or PostgreSQL |

These modes have separate data stores. They do not automatically synchronize.

## Standalone quick start

From the repository root:

```sh
python -m http.server 5500
```

Open http://localhost:5500. The standalone version works without a backend or external packages. It includes annual and monthly reports, transaction editing, CSV/PDF downloads and JSON backup/restore. Browser data is device- and origin-specific; export a backup before clearing it.

## Full-stack quick start

Requirements: JDK 21, Maven, Node.js and npm.

Terminal 1:

```sh
cd backend
mvn spring-boot:run
```

Terminal 2:

```sh
cd frontend
npm ci
npm run dev
```

Open http://localhost:5173. Check the API at http://localhost:8080/api/health. The default backend uses persistent H2 under the backend working directory. For PostgreSQL, see [local development](docs/LOCAL_DEVELOPMENT.md).

The full-stack implementation includes transaction CRUD, annual and monthly API summaries, interactive charts and server-generated monthly PDF reports. CSV/JSON backup parity is not yet established in the React application.

## Financial calculations

- Monthly income and expenses are sums of transactions within the selected calendar month and year.
- Monthly net balance = income minus expenses; previous months are not carried forward.
- Annual totals aggregate the selected year's 12 months.
- Savings rate = net balance divided by income × 100, or zero when income is zero.
- Negative net balances are valid. Amounts are expressed in PHP.

## Repository layout

- `index.html`, `styles.css`, `app.js`: standalone application.
- `frontend/`: React application and typed API client.
- `backend/`: Java 21 Spring Boot API, persistence, arithmetic and PDF services.
- `compose.yaml`: local PostgreSQL service.
- `ACCEPTANCE_TESTS.md`: manual regression checklist.

## Validation

```sh
cd backend
mvn test
```

```sh
cd frontend
npm ci
npm run typecheck
npm run build
```

## Privacy and deployment

The current full-stack API has no authentication or per-user access control. Do not expose it publicly or enter sensitive financial records into an internet-accessible deployment. Keep database and browser backups secure; the standalone JSON export is not encrypted.

