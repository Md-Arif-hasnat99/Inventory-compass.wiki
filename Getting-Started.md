# Getting Started

## Prerequisites

- Python 3.10 or newer
- Node.js 20.19 or newer (Vite 8 requirement)
- npm
- Git

## Backend

From the repository root in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
uvicorn backend.src.main:app --host 127.0.0.1 --port 8000 --reload
```

The API is available at `http://127.0.0.1:8000`. Interactive documentation is available at `http://127.0.0.1:8000/docs`.

## Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

The development server runs at `http://localhost:5173`.

## Environment variables

Frontend (`frontend/.env`):

```env
VITE_API_BASE_URL=http://localhost:8000
```

Backend (`backend/.env`, optional for local development):

```env
DATABASE_URL=postgresql://user:password@localhost:5432/inventory_compass
API_SECRET_KEY=change_me
```

The current backend does not require a database or an API secret for local use. These variables are reserved for future deployment.

## Testing

Backend:

```powershell
python -m pytest backend/tests -v
```

The suite contains 82 tests across six modules:

| Module | Tests | Coverage |
| :--- | :--- | :--- |
| `test_upload_validation.py` | 32 | Alias resolution, schema checks, session management |
| `test_preprocessing_features.py` | 16 | Cleaning, imputation, lag and rolling safety |
| `test_replenishment.py` | 12 | ROP math, risk tiers, batching, caching |
| `test_forecasting.py` | 9 | Horizons, provenance, fallbacks, caching |
| `test_e2e_workflow.py` | 9 | Upload to replenishment end-to-end |
| `test_pipeline.py` | 4 | Cleaning, feature pipeline, metrics, inference |

Current result: 82 passed.

Frontend:

```powershell
cd frontend
npm run lint
npm run build
```

The lint command uses oxlint. The build command runs the TypeScript compiler and the Vite production build.