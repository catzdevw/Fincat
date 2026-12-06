# Architecture

Fincat currently contains two implementations. The standalone root app stores data in browser localStorage; the full-stack app uses the following flow:

```text
React + TypeScript (frontend/src/App.tsx)
  -> typed fetch client (frontend/src/api.ts)
  -> FinanceController (/api)
  -> FinanceService
  -> FinanceEntryRepository (Spring Data JPA)
  -> H2 or PostgreSQL
```

## Backend responsibilities

- Controller: HTTP routing, request validation, response status and PDF attachment headers.
- DTOs: entry input and financial reporting shapes.
- Service: transaction management, period selection, create/update/delete operations.
- Repository: database access and date-range query.
- FinanceMath: BigDecimal aggregation, independent calendar months, savings rate and expense categories.
- StatementPdfService: server-side PDF report creation.
- WebConfig: API CORS configuration.

## Frontend responsibilities

- App.tsx: selected year/month, transaction form, dashboard, chart and table rendering.
- api.ts: typed fetch calls, API failures and PDF download.
- types.ts: interface definitions.
- styles.css: responsive layouts.

## Data model

FinanceEntry contains a generated ID, transaction date, INCOME or EXPENSE type, category, optional subcategory, description, decimal amount and creation timestamp. The amount has precision 14 and scale 2 in persistence; the request validator accepts positive amounts with up to 12 integer digits and two decimal digits.

## Invariants

Calendar months are independent; transactions from a different year or month must not leak into a report. The backend is authoritative for server-side reports. No authentication, user ownership or cloud synchronization is present in the inspected baseline. Keep the server local until those boundaries are implemented and tested.

## Direction

Preserve standalone compatibility while evolving the full-stack implementation in small, independently reviewable changes. Prefer service-level business logic and explicit API contracts over duplicating financial rules in the UI.
