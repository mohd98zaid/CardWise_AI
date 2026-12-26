# CardWise AI

A local credit-card rewards simulator for comparing card variants against the same spending scenario. The alpha ships with fictional cashback and points fixtures. Use it to inspect calculations, compare allocations and test rule changes. It cannot verify the current benefits of a real card.

## What works locally

- Browse the catalogue, categories, channels and evidence behind the seeded rules.
- Calculate rewards with Decimal arithmetic, effective dates, caps and explicit point valuations.
- Compare alternatives and explore allocations across cards. Save scenarios, manage reminders and request exports with a local account.
- Ask the signed-in assistant to find excerpts in the source table. It uses [lexical matching](backend/app/ai/assistant.py). No NVIDIA key is required. Adding a provider key does not turn this route into generative chat.
- Review draft rules with administrator access. Keep fictional fixtures separate from reviewed issuer terms.

## Start on Windows

Use Git, Python 3.12 and a recent Node.js LTS release with npm. Run these commands in PowerShell. Using the virtual environment executable directly avoids activation-policy issues.

### Terminal 1 · API

~~~powershell
git clone https://github.com/mohd98zaid/CardWise_AI.git
cd CardWise_AI
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
~~~

If you already have the repository, start in its backend folder and skip cloning. On Linux or macOS use python3.12 and .venv/bin/python. Keep the API terminal open.

### Terminal 2 · Browser UI

From the repository root run the following.

~~~powershell
cd frontend
npm.cmd ci
$env:VITE_API_BASE_URL = "http://127.0.0.1:8000"
npm.cmd run dev -- --host 127.0.0.1 --port 5173 --strictPort
~~~

Open [CardWise](http://127.0.0.1:5173). Stop both terminals with Ctrl+C. On Unix use npm and export VITE_API_BASE_URL=http://127.0.0.1:8000.

The optional launch.bat opens two windows using the Python on PATH. It checks only three Python imports and the existence of node_modules. If the environment is incomplete, use the explicit installation above.

## Verify the first calculation

1. Check [health](http://127.0.0.1:8000/health), [database readiness](http://127.0.0.1:8000/ready) and [catalogue](http://127.0.0.1:8000/api/v1/catalogue/cards). Inspect request schemas at [Swagger UI](http://127.0.0.1:8000/docs).
2. Choose the synthetic online cashback variant. Use a date in January 2026, category online_shopping and channel online_card.
3. With no earlier cap usage, ₹1,000 of eligible spend at 5% gives ₹50. In a separate fresh scenario ₹12,000 gives ₹500 after the monthly cap. Inspect the [fixture](rule-data/fixtures/synthetic-cashback-rule.json) and compare the calculation trace.
4. Change the channel or category and inspect eligibility before interpreting the result. A missing rule is different from a confirmed zero reward.

## Architecture and storage

The React/Vite client calls FastAPI under /api/v1. SQLAlchemy stores catalogue, scenarios and account state. [Bootstrap](backend/app/db/bootstrap.py) initializes the local database and loads fixtures from rule-data. Keep the repository layout intact. The calculation engine runs independently of the assistant.

| Setting | Default or purpose |
|---|---|
| DATABASE_URL | sqlite:///./cardwise.db relative to the API working directory |
| APP_ENV | development for local use |
| ALLOWED_ORIGINS | localhost and 127.0.0.1 on port 5173 |
| VITE_API_BASE_URL | http://localhost:8000 unless overridden before Vite starts or builds |
| INITIAL_ADMIN_EMAIL and INITIAL_ADMIN_PASSWORD | Optional initial administrator provisioning. Supply privately to the backend process only. |

Set backend variables in the API terminal before startup. Restart after changes. Back up the database before migrations or switching branches. Never enter real account credentials, full card numbers, PINs, CVVs or OTPs. Use test accounts and synthetic data.

## Docker alternative

With Docker Compose running, stop native services and run **docker compose up --build** from the repository root. The Compose stack uses PostgreSQL on 5432, API on 8000 and UI on 5173. PostgreSQL data lives in a named volume separate from SQLite. Stop with **docker compose down**. The bundled credentials are for local development only.

## Troubleshooting

| Symptom | Check |
|---|---|
| Import error or API window closes | Run Terminal 1 manually. Check the Python version and install the entire project in the same environment. |
| Failed to fetch | Check /health first. Use the same IPv4 host for both processes and restart Vite after changing its API URL. |
| UI on 5174, browser reports CORS | Free 5173 or explicitly include the exact new origin in ALLOWED_ORIGINS and restart the API. |
| Catalogue empty or database errors | Check /ready, the working directory, writable database location and fixture folder. Inspect the first backend exception before changing data. |
| 401 or 403 | Sign in again for private routes. Admin routes require administrator privileges. |
| No real issuer or assistant has no answer | The seed catalogue is synthetic and the assistant requires relevant local source excerpts. |

## Development checks

From backend run **.venv\\Scripts\\python.exe -m pytest -q** and **.venv\\Scripts\\python.exe -m ruff check app tests**. From frontend run **npm.cmd test** and **npm.cmd run build**. Review the test fixtures before pointing any development process at persistent data.

## Design and operations references

The documents below include planned capabilities. Check the running API schema for implemented routes.

1. [Exhaustive implementation blueprint](docs/EXHAUSTIVE_BLUEPRINT.md)
2. [Product requirements](docs/PRD.md)
3. [Architecture](docs/ARCHITECTURE.md)
4. [System design](docs/SYSTEM_DESIGN.md)
5. [Technical stack](docs/TECH_STACK.md)
6. [Implementation plan](docs/IMPLEMENTATION_PLAN.md)
7. [Implementation backlog](docs/IMPLEMENTATION_BACKLOG.md)
8. [Data model](docs/DATA_MODEL.md)
9. [Rule schema and governance](docs/RULE_SCHEMA.md)
10. [Calculation engine](docs/CALCULATION_ENGINE.md)
11. [Portfolio optimizer](docs/PORTFOLIO_OPTIMIZER.md)
12. [API specification](docs/API_SPEC.md)
13. [Frontend specification](docs/FRONTEND_SPEC.md)
14. [AI/RAG design](docs/AI_RAG_DESIGN.md)
15. [Source verification](docs/SOURCE_VERIFICATION.md)
16. [Security threat model](docs/SECURITY_THREAT_MODEL.md)
17. [Privacy and retention](docs/PRIVACY.md)
18. [Test plan](docs/TEST_PLAN.md)
19. [Deployment](docs/DEPLOYMENT.md)
20. [Operations runbook](docs/OPERATIONS_RUNBOOK.md)
21. [Configuration](docs/CONFIGURATION.md)
22. [Observability](docs/OBSERVABILITY.md)
23. [UX specification](docs/UX_SPEC.md)
24. [Acceptance criteria](docs/ACCEPTANCE_CRITERIA.md)
25. [Risk register](docs/RISK_REGISTER.md)
26. [Release plan](docs/RELEASE_PLAN.md)
27. [Implementation status](docs/IMPLEMENTATION_STATUS.md)
28. [Architecture Decision Records](docs/ADR/README.md)
29. [Contribution guide](CONTRIBUTING.md)
30. [Security policy](SECURITY.md)
31. [Privacy summary](PRIVACY.md)
