# AI Growth Advisor — Built with Gemma



AI Growth Advisor is a browser-based business operating system for small and medium-sized enterprises. It combines a KPI dashboard with sales, customer collections, supplier and purchase, inventory, expense, cash-flow, reporting, alerts, goals, pricing-advisor, growth-simulator, and AI-advisor views. The root application is built around a FastAPI service, a SQLite database initialized from the repository's CSV datasets, and a static HTML/CSS/JavaScript interface.



> This repository appears to be a demo or hackathon-style submission: it presents a feature-rich prototype and includes sample business data, but it does not include a dependency lockfile, automated tests, or a license.
> 


## Features



- Dashboard KPIs for revenue, profit, receivables, cash, business health, and alerts.
- 
- Sales analytics backed by the `sales_raw` dataset.
- 
- Customer and collections views, including overdue-invoice information.
- 
- Supplier and purchase-order analysis.
- 
- Inventory views with stock and reorder information.
- 
- Expense and cash-flow views, reports, alerts, and goals.
- 
- Pricing-advisor and growth-simulation interactions.
- 
- AI-advisor chat and supplier analysis. The UI labels the advisor as Gemma; the backend also contains a configured NVIDIA-hosted LLM fallback and a local context-aware fallback.
- 
- Static KPI fallback through `kpis.json` when the FastAPI endpoint is unavailable.
- 


## Technology



- Python, FastAPI, Uvicorn, Pydantic, Requests, and SQLite for the root backend.
- 
- HTML5, CSS3, and vanilla JavaScript for the main dashboard.
- 
- Chart.js loaded from a CDN for charts, plus Font Awesome and Google Fonts in the dashboard page.
- 
- CSV datasets imported into SQLite at backend startup.
- 
- A separate `frontend/` directory containing a Next.js 16.2.10 / React 19.2.4 starter application. Its current `app/page.js` is still the default create-next-app page and is not the root dashboard.
- 


## Requirements



- Python 3 is required to run the root API. The repository does not provide `requirements.txt`, `pyproject.toml`, or another Python dependency manifest, so dependency installation must be completed separately for the imported packages (`fastapi`, `uvicorn`, `pydantic`, and `requests`).
- 
- A modern web browser is required for the dashboard.
- 
- Node.js and npm are required only if you work on the separate `frontend/` Next.js project.
- 


## Run the main application



1. Clone the repository and change into it.
2. 
2. Install the Python packages required by `api.py`. No repository-provided install command or dependency file is available.
3. 
3. Start the API and static dashboard:
4. 


   ```bash
   
   python api.py
   
   ```
   


   The file starts Uvicorn on `0.0.0.0:8080`.
   


4. Open `http://localhost:8080/` in a browser. `api.py` serves `index.html` at `/` and exposes API routes under `/api/`.
5. 


On first startup, the API imports the CSV files into `sme_data.db` when the database is absent or very small. The frontend requests `/api/kpis`, uses the checked-in `kpis.json` fallback when needed, and finally has an in-memory baseline fallback.



## API surface



The backend includes endpoints for KPIs and summaries, sales, products, customers, suppliers, inventory, expenses, chat, pricing advice, and related dashboard data. The browser client uses same-origin requests, so the root dashboard is intended to be served by the FastAPI process rather than opened as a fully connected file directly from disk.



## Separate `frontend/` project



The `frontend/package.json` defines these verified scripts:



```bash

npm run dev

npm run build

npm run start

npm run lint

```



Run those commands from `frontend/`. The checked-in Next.js page is a starter screen and is separate from the root `index.html` dashboard.



## Deployment



The repository metadata lists this deployment URL:



[https://build-with-gemma-track-3.vercel.app]

























