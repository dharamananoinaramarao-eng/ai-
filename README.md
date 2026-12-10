# RESQSWARM

RESQSWARM is a demonstration emergency response coordination platform. It pairs a responsive React command center with a FastAPI backend, persistent SQLite demo data, a modular eight-agent rule-based workflow, inventory endpoints, human approval records, and simulated vehicle updates over WebSockets.

> **Demonstration only:** seeded locations, GPS movement, event signals, weather context, and road conditions are illustrative and are not verified live information. The built-in workflow prepares recommendations. Dispatch is not initiated automatically.

## Run locally

Requirements: Node.js 20+ and Python 3.11+.

```powershell
# Terminal 1: API
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py

# Terminal 2: web UI (from the project root)
npm install
npm run dev
```

Open `http://localhost:5173`. The API documentation is available at `http://localhost:8000/docs`. The API initializes `backend/resqswarm.db` with sample events, inventory, vehicles, and pending plans on first run. Set `DATABASE_URL` to a PostgreSQL SQLAlchemy URL to use PostgreSQL instead. The default is SQLite.

## Hosted demo

The repository includes a Render Blueprint at `render.yaml` for a single service that builds the Vite frontend and serves it with the FastAPI backend. Push this project to a Git provider, connect that repository to Render, and create a Blueprint from the repository. Render will assign the public `onrender.com` address after its first successful deploy. Free services sleep after 15 minutes without traffic and may take about a minute to wake; their local SQLite file is temporary. Use a managed database and persistent service plan if the demo needs durable data. The hosted address remains tied to the Render service and account.

## Demo features

- Command center with incident summaries, a response signal chart, map illustration, event search and severity filter.
- Emergency registration starts a rule-based analysis workflow and creates a pending supervisor approval.
- Eight separately named agent controls, workflow execution, agent logs, and WebSocket operation events.
- Inventory create, update and delete APIs with duplicate checks, reservation constraints, and low-stock status.
- Simulated available vehicle position updates over `/ws/operations` every five seconds.
- Approval endpoint, API health and overview endpoints, plus seeded operational data.

Use `npm run build` to create the production frontend bundle. Start the backend with `uvicorn app.main:app --app-dir backend --host 0.0.0.0 --port 8000` from the project root or `python run.py` inside `backend`.

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health`, `/api/overview` | Health and dashboard data |
| GET, POST | `/api/emergencies` | List and register events |
| GET, POST, PATCH, DELETE | `/api/inventory` | Inventory CRUD |
| GET | `/api/vehicles` | Fleet data |
| GET | `/api/agents` | Agent status |
| POST | `/api/agents/{id}/run` | Run a demonstration agent |
| POST | `/api/workflow/run` | Prepare a response plan |
| GET | `/api/approvals` | Pending plans |
| POST | `/api/approvals/{id}/approve` | Record supervisor approval |
| GET | `/api/agents/{id}/logs` | Agent execution log |
| WebSocket | `/ws/operations` | Simulated fleet position events |

## Scope and production notes

The demo uses open CORS for the local Vite origins, seeds realistic sample records, and does not require paid APIs. Authentication, role-based access, upload handling, verified OSRM routing, external LLM integration, and production deployment controls are not implemented; configure these before using the platform with real response operations. The dashboard labels its map as illustrative. The API models and endpoints are a local development foundation, not an operational emergency dispatch system.
