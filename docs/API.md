# REST API

Base URL for local development: `http://localhost:8080/api`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /health | Health check |
| GET | /transactions?year=2026&month=1 | List transactions; month optional |
| POST | /transactions | Create transaction (201) |
| PUT | /transactions/{id} | Replace editable transaction fields |
| DELETE | /transactions/{id} | Delete transaction (204) |
| GET | /reports/annual?year=2026 | Annual totals and 12 monthly breakdowns |
| GET | /reports/monthly?year=2026&month=1 | Monthly summary |
| GET | /reports/monthly/2026/1/pdf | Download PDF attachment |

Year query/path parameters accept 1900–2200; month parameters accept 1–12.

## Example create request

```json
{
  "date": "2026-01-05",
  "type": "INCOME",
  "category": "Salary",
  "subcategory": null,
  "description": "Example income",
  "amount": 10000.00
}
```

Send JSON with Content-Type: application/json. Type must be INCOME or EXPENSE. Category and description are required; category and subcategory have a maximum length of 70, description 200. Amount must be at least 0.01 with up to 12 integer digits and two decimal places.

## Responses and failures

- Health returns `{"status":"ok"}`.
- Invalid request bodies and validation errors return HTTP 400. The existing handler returns an error string for handled validation failures.
- Missing entries on update/delete return HTTP 404.
- PDF responses use application/pdf and a filename in Content-Disposition.
- A successful delete has no JSON body.

Use synthetic records for API testing. The current API has no authentication, so it is suitable only for isolated local development.
