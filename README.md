# AI Growth Advisor — Built with Gemma

AI Growth Advisor is a small-business dashboard backed by a FastAPI service and SQLite. The main dashboard is the root-level static application (`index.html`, `styles.css`, and `app.js`); it is served by the Python API and calls same-origin endpoints for business data. The separate `frontend/` directory is a Next.js starter and is not the dashboard used by the Python service.

## What is in this repository

- The dashboard presents business KPIs and views for sales, customers and collections, suppliers, inventory, expenses, forecasts, alerts, goals, and reports.
- `api.py` computes KPI summaries from SQLite, exposes data and advisor endpoints, and serves the root-level dashboard assets.
- `sme_data.db` is the database used by the API. If it is missing or smaller than 1 KB at startup, the API initializes it from the CSV files in this repository. The importer loads categories, products, suppliers, customers, employees, sales, invoices, expenses, inventory, pending payments, and purchase orders.
- `kpis.json` is a static KPI response fallback used by the browser dashboard when the API is unavailable; the client also has an in-memory baseline fallback.
- `frontend/` is an independently runnable Next.js application whose current page is still the default starter screen.

The repository does not include a Python dependency manifest, lockfile, or automated test suite.

## Run the main dashboard

Use Python 3 and pip. From the repository root, create an environment and install the packages imported by the API:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install fastapi uvicorn requests
python api.py
```

The service starts on port `8080` and serves the dashboard at <http://localhost:8080/>. SQLite is provided by Python's standard library. The checked-in database is used as-is when it is already present and at least 1 KB; CSV import runs only when the database is absent or smaller than that threshold.

## Optional hosted-model configuration

Chat and advisor routes call NVIDIA's hosted `meta/llama-3.1-8b-instruct` endpoint when `NVIDIA_API_KEY` is present in the process environment. Set the variable in the environment used to launch `api.py`; the project does not load a `.env` file. Without it, the routes use their existing rule-based or canned fallback responses. Some short chat questions are answered from computed dashboard metrics without a hosted-model call.

The dashboard branding says “Gemma,” but the hosted model named in the API source is `meta/llama-3.1-8b-instruct`. Requests with a configured key send the user's prompt and business context to NVIDIA's API.

## API overview

The Python service exposes these routes:

- `GET /api/kpis`, `/api/kpis/summary`, and `/api/kpis/refresh`
- `GET /api/sales`, `/api/products`, `/api/customers`, `/api/suppliers`, `/api/inventory`, `/api/expenses`, `/api/pending-payments`, `/api/purchase-orders`, and `/api/employees`
- `POST /api/chat`, `/api/pricing-advisor`, and `/api/growth-advisor`

The root page and its CSS, JavaScript, and static KPI fallback are also served by `api.py`. The dashboard is designed to be opened through this server so its same-origin API requests work.

## Optional Next.js starter

See [`frontend/README.md`](frontend/README.md) for commands to run the separate starter application. It is not required to run the main dashboard.

## Development and safety notes

There are no repository-provided automated tests. The API has no user authentication and configures permissive cross-origin access; treat it as a demo, and do not expose it publicly with sensitive business data without adding appropriate protections. The hosted-model endpoints require network access when a key is configured.
