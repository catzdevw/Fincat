<div align="center">

# FINCAT
### Caturza Financing Statement

A personal finance workspace to record income, understand expenses, review monthly and annual performance, and generate financial statements.

<p>
  <a href="#quick-start"><strong>Get started</strong></a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#api-reference">API reference</a>
</p>

[![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646cff?logo=vite&logoColor=white)](https://vite.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6db33f?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-21-ed8b00?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Database](https://img.shields.io/badge/Database-H2%20%7C%20PostgreSQL-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

</div>

---

## Explore Fincat

<details open>
  <summary><strong>Table of contents</strong></summary>

  - [Choose your application mode](#choose-your-application-mode)
  - [Screenshots](#screenshots)
  - [Features](#features)
  - [Technology stack](#technology-stack)
  - [How it works](#how-it-works)
  - [Quick start](#quick-start)
  - [Database configuration](#database-configuration)
  - [API reference](#api-reference)
  - [Testing](#testing)
  - [Project structure](#project-structure)
  - [Data and privacy](#data-and-privacy)
  - [Limitations](#limitations)

</details>

## Choose your application mode

Fincat currently includes two independent implementations. Choose the one that matches how you want to run the application.

| | Standalone application | Full-stack application |
| --- | --- | --- |
| Start from | Repository root | frontend/ and backend/ |
| Interface | HTML, CSS, JavaScript | React, TypeScript, Vite |
| Data storage | Browser localStorage | Backend database (H2 or PostgreSQL) |
| Setup | Static local web server | Node.js, Java 21, Maven |
| Best for | Simple offline personal tracking | API-backed application development |

> **Important:** These modes have separate data stores. Entries saved in the standalone version do not automatically appear in the full-stack version, or vice versa.

## Screenshots

Select a preview to open its full-size image.

<p align="center">
  <a href="preview-dashboard.png">
    <img src="preview-dashboard.png" width="88%" alt="Fincat annual financial dashboard" />
  </a>
</p>

<p align="center">
  <a href="preview-monthly.png">
    <img src="preview-monthly.png" width="64%" alt="Fincat monthly statement view" />
  </a>
  &nbsp;
  <a href="preview-mobile.png">
    <img src="preview-mobile.png" width="25%" alt="Fincat mobile layout" />
  </a>
</p>

## Features

| Capability | Standalone | Full stack |
| --- | :---: | :---: |
| Annual financial dashboard | ✓ | ✓ |
| Monthly financial views | ✓ | ✓ |
| Add, edit, and delete transactions | ✓ | ✓ |
| Search and filter transactions | ✓ | ✓ |
| Income and expense categories | ✓ | ✓ |
| Annual and monthly charts | ✓ | ✓ |
| Download monthly PDF statements | ✓ | ✓ |
| Download monthly CSV | ✓ | — |
| JSON backup and restore | ✓ | — |
| Persistent database storage | Browser storage | H2 / PostgreSQL |
| React + REST API architecture | — | ✓ |

The full-stack interface includes daily activity charts, category breakdowns, year navigation, transaction editing, and server-generated monthly PDF reports. The standalone version includes CSV exports and JSON backup/restore.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Standalone UI | HTML5, CSS3, JavaScript |
| Full-stack frontend | React 19, TypeScript 5.9, Vite 7 |
| Charts and icons | Recharts, Lucide React |
| Backend | Java 21, Spring Boot 4.1 |
| Persistence | Spring Data JPA, H2, PostgreSQL |
| PDF generation | Apache PDFBox |
| Local PostgreSQL | Docker Compose, PostgreSQL 17 |

## How it works

The standalone app runs in the browser and saves entries to that browser's localStorage. The full-stack app sends HTTP requests from React to the Spring Boot REST API, which validates transactions, accesses the database, calculates summaries, and generates PDF statements.

~~~mermaid
flowchart TD
    U[User] --> MODE{Choose application mode}
    MODE -->|Standalone| S[HTML / CSS / JavaScript]
    S --> LS[(Browser localStorage)]
    MODE -->|Full stack| FE[React + TypeScript]
    FE -->|HTTP / JSON| API[Spring Boot REST API]
    API --> DB[(H2 database by default)]
    API -. Optional profile .-> PG[(PostgreSQL)]
    API --> PDF[PDF statement service]
    PDF --> U
~~~

## Quick start

### Prerequisites

For the full-stack application:

- **JDK 21**
- **Maven**
- **Node.js 22 LTS** and npm
- **Docker Compose** only when using PostgreSQL

The standalone application only needs a modern browser and a local static web server.

<details open>
  <summary><strong>Option A — Run the full-stack application (recommended)</strong></summary>

  **1. Clone the repository**

  ~~~bash
  git clone https://github.com/catzdevw/Fincat.git
  cd Fincat
  ~~~

  **2. Start the backend**

  In terminal 1:

  ~~~bash
  cd backend
  mvn spring-boot:run
  ~~~

  The Spring Boot API starts at <http://localhost:8080>. The default profile uses a persistent, file-based H2 database under backend/data/ when launched from this directory.

  Check the health endpoint: <http://localhost:8080/api/health>

  **3. Start the frontend**

  In terminal 2, from the repository root:

  ~~~bash
  cd frontend
  npm ci
  npm run dev
  ~~~

  Open <http://localhost:5173>.

  **4. Create a production build**

  From frontend/:

  ~~~bash
  npm run build
  ~~~

  Vite writes the production frontend bundle to frontend/dist/.

  <details>
    <summary><strong>Configure the frontend API URL</strong></summary>

    By default, the React app connects to http://localhost:8080. To use another API address, copy frontend/.env.example to frontend/.env and edit:

    ~~~env
    VITE_API_URL=http://localhost:8080
    ~~~

    Restart the Vite development server after changing environment variables.
  </details>
</details>

<details>
  <summary><strong>Option B — Run the standalone application</strong></summary>

  From the repository root, start a local static server:

  ~~~bash
  python -m http.server 5500
  ~~~

  Open <http://localhost:5500>.

  The standalone version does not require npm, a backend server, or a database. Its records are stored in browser localStorage for the current browser and origin.

  You can also open index.html directly, but serving the folder locally is the more consistent option across browsers.
</details>

## Database configuration

The full-stack backend uses file-backed H2 by default. PostgreSQL is optional for local development and is defined in compose.yaml.

<details>
  <summary><strong>Run with PostgreSQL</strong></summary>

  **1. Start the database** from the repository root:

  ~~~bash
  docker compose up -d postgres
  ~~~

  The Compose service maps PostgreSQL to host port 5433.

  **2. Start the backend with the PostgreSQL profile** from backend/.

  PowerShell:

  ~~~powershell
  $env:DB_URL = "jdbc:postgresql://localhost:5433/caturza_finance"
  $env:DB_USER = "caturza"
  $env:DB_PASSWORD = "caturza_dev"
  mvn spring-boot:run "-Dspring-boot.run.profiles=postgres"
  ~~~

  macOS / Linux:

  ~~~bash
  DB_URL=jdbc:postgresql://localhost:5433/caturza_finance DB_USER=caturza DB_PASSWORD=caturza_dev mvn spring-boot:run -Dspring-boot.run.profiles=postgres
  ~~~

  The credentials above are only for local development. Replace them with secure values before using a shared environment.

  **3. Stop PostgreSQL** when finished:

  ~~~bash
  docker compose stop
  ~~~

  This stops the database without deleting its persistent volume. Avoid docker compose down -v unless you intentionally want to delete the PostgreSQL data volume.
</details>

For additional setup notes and troubleshooting, see **[docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md)**.

## API reference

The full-stack backend exposes the following REST endpoints under /api. The default server address is http://localhost:8080.

<details>
  <summary><strong>Health and transaction endpoints</strong></summary>

  | Method | Endpoint | Description |
  | --- | --- | --- |
  | GET | /api/health | Check API availability. |
  | GET | /api/transactions?year=2026 | List transactions for a year. |
  | GET | /api/transactions?year=2026&month=1 | List transactions for a month. |
  | POST | /api/transactions | Create a transaction. |
  | PUT | /api/transactions/{id} | Update a transaction. |
  | DELETE | /api/transactions/{id} | Delete a transaction. |

</details>

<details>
  <summary><strong>Financial report endpoints</strong></summary>

  | Method | Endpoint | Description |
  | --- | --- | --- |
  | GET | /api/reports/annual?year=2026 | Retrieve annual totals and monthly summaries. |
  | GET | /api/reports/monthly?year=2026&month=1 | Retrieve one monthly summary. |
  | GET | /api/reports/monthly/{year}/{month}/pdf | Generate and download a monthly PDF statement. |

</details>

### Example health check

~~~bash
curl http://localhost:8080/api/health
~~~

Expected response:

~~~json
{"status":"ok"}
~~~

## Financial calculations

- **Income** is the sum of income transactions in the selected period.
- **Expenses** are the sum of expense transactions in the selected period.
- **Net balance** = income − expenses.
- **Annual totals** aggregate the selected calendar year's monthly transactions.
- **Remaining income rate** = net balance ÷ income × 100 (0% when income is zero).
- Monthly totals are calculated independently; a previous month's balance is not carried into the next month.
- The application uses Philippine pesos (PHP).

## Testing

Run backend unit tests from backend/:

~~~bash
mvn test
~~~

Run frontend checks from frontend/:

~~~bash
npm run typecheck
npm run build
~~~

For a manual end-to-end regression pass, follow **[ACCEPTANCE_TESTS.md](ACCEPTANCE_TESTS.md)**. It covers transaction CRUD, annual and monthly calculations, charts, PDF downloads, filters, custom categories, year navigation, and mobile navigation.

## Project structure

~~~text
Fincat/
├── backend/
│   ├── src/main/java/com/caturza/finance/
│   │   ├── api/          # REST controllers and API error handling
│   │   ├── config/       # Web configuration
│   │   ├── domain/       # Finance entities and entry types
│   │   ├── dto/          # Request and response models
│   │   ├── repository/   # Spring Data repositories
│   │   └── service/      # Finance calculations and PDF generation
│   ├── src/main/resources/
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── App.tsx       # Main React interface
│   │   ├── api.ts        # REST API client
│   │   ├── types.ts      # Frontend data types
│   │   └── styles.css    # Application styles
│   ├── package.json
│   └── vite.config.ts
├── docs/
│   └── LOCAL_DEVELOPMENT.md
├── preview-dashboard.png
├── preview-monthly.png
├── preview-mobile.png
├── compose.yaml
└── ACCEPTANCE_TESTS.md
~~~

The root-level index.html, styles.css, and app.js belong to the standalone version. The full-stack frontend and backend are maintained separately in frontend/ and backend/.

## Data and privacy

- The standalone version stores records in browser localStorage. Browser data is specific to the device, browser, and origin.
- The full-stack version stores records in the configured backend database (H2 by default, or PostgreSQL when the optional profile is enabled).
- The current full-stack API does **not** implement account login or per-user access control.
- Neither mode provides bank integration or automatic cloud synchronization.
- Back up important data. The standalone JSON backup is not encrypted; keep exported files and database backups private.

## Limitations

Fincat is a personal finance tracking application, not a banking service. It does not connect to financial institutions, import bank transactions, or synchronize standalone and full-stack records. The full-stack API is intended for local development and should not be exposed publicly with sensitive financial information until authentication, authorization, and deployment security are implemented.

---

<div align="center">

**Fincat — Organized money, clearer decisions.**

[Back to top ↑](#fincat) · [View repository](https://github.com/catzdevw/Fincat)

</div>
