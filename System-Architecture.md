# System Architecture

## Technology stack

### Backend

| Component | Version or library |
| :--- | :--- |
| Language | Python 3.10+ |
| API framework | FastAPI |
| ASGI server | Uvicorn |
| Data processing | pandas, NumPy |
| Modeling | scikit-learn, XGBoost (dependency), joblib |
| Validation | Custom schema and alias resolver |
| Testing | pytest |

### Frontend

| Component | Version or library |
| :--- | :--- |
| UI library | React 19 |
| Language | TypeScript |
| Build tool | Vite 8 |
| Routing | React Router DOM 7 |
| Styling | Tailwind CSS 4 |
| Charts | Recharts 3 |
| Linting | oxlint |

### Model artifacts

| Artifact | Purpose |
| :--- | :--- |
| `backend/models/best_model_linear_regression.joblib` | Pretrained champion regressor |
| `backend/models/model_metadata.json` | Feature list, medians, and training metrics |
| `backend/models/inventory_compass_model_bundle.zip` | Portable model bundle |
| `backend/reports/model_comparison.csv` | Historical benchmark comparison |
| `backend/reports/f1_metrics.json` | Stockout-detection evaluation metrics |

The pretrained champion is a Linear Regression model trained on 24 features with a 1-day-ahead target. Its metadata records a test MAE of 68.777, RMSE of 87.801, and WAPE of 50.41 percent on a synthetic retail dataset.

## Data flow

```
+--------------------------------------------------------------------------+
|                     Frontend (React 19 + TypeScript)                     |
|                                                                          |
|  Landing page            Workspace shell                                 |
|  - Product overview      - Collapsible sidebar and mobile drawer         |
|  - Demo preview          - Page title and dataset status in the topbar   |
|  - Workflow pipeline     - Overview, upload, forecasts, inventory,      |
|                          replenishment, products, guide, settings       |
|                                                                          |
|  API client: VITE_API_BASE_URL (default http://localhost:8000)           |
+-----------------------------------+--------------------------------------+
                                    |
                                    | HTTP REST (JSON and multipart/form-data)
                                    v
+--------------------------------------------------------------------------+
|                        Backend (FastAPI, Python 3.10)                    |
|                                                                          |
|  +----------------------+   +---------------------------------------+   |
|  | Upload and session   |   | Validation engine                     |   |
|  | - UUID4 session IDs  |   | - Column alias resolution             |   |
|  | - 50 MB limit        |   | - Date parsing and range check        |   |
|  | - Temp file per      |   | - Demand value checks                 |   |
|  |   session            |   | - Duplicate detection                 |   |
|  | - Two-hour TTL       |   | - Sufficiency and continuity checks   |   |
|  +----------+-----------+   +-------------------+-------------------+   |
|             |                                   |                       |
|             v                                   v                       |
|  +----------------------+   +---------------------------------------+   |
|  | Preprocessing        |   | Feature engineering                   |   |
|  | - Standardization    |   | - Calendar features                   |   |
|  | - Cleaning and       |   | - Lags: 1, 7, 14                      |   |
|  |   deduplication      |   | - Rolling mean: 7, 14, 30             |   |
|  | - Median imputation  |   | - Rolling standard deviation: 7       |   |
|  | - Series grouping    |   | - Categorical label encoding          |   |
|  +----------+-----------+   +-------------------+-------------------+   |
|             |                                   |                       |
|             v                                   v                       |
|  +----------------------+   +---------------------------------------+   |
|  | Forecasting engine   |   | Replenishment engine                  |   |
|  | - Ridge regression   |   | - Daily demand from forecast mean     |   |
|  | - Chronological 80/20|   | - Lead-time demand (LTD)              |   |
|  | - Recursive rollout  |   | - Safety stock (SS)                   |   |
|  | - Baseline fallback  |   | - Reorder point (ROP = LTD + SS)      |   |
|  | - Model provenance   |   | - Risk tiers and reorder quantity     |   |
|  +----------+-----------+   +-------------------+-------------------+   |
|             |                                   |                       |
|             +-----------------+-----------------+                       |
|                               v                                         |
|                 +----------------------------------+                    |
|                 | In-memory session cache          |                    |
|                 | forecast and replenishment data  |                    |
|                 +----------------------------------+                    |
+--------------------------------------------------------------------------+
```

## Repository layout

```
Inventory-compass/
|-- backend/
|   |-- data/
|   |   |-- raw/                         # Reference retail dataset
|   |   `-- processed/                   # Cleaned training data
|   |-- models/                          # Serialized model artifacts and metadata
|   |-- notebooks/                       # Exploratory and training notebook
|   |-- reports/                         # Evaluation CSV, JSON, and charts
|   |-- src/
|   |   |-- evaluate.py                  # MAE, RMSE, WAPE, R2 metrics
|   |   |-- features.py                  # Leakage-free temporal feature pipeline
|   |   |-- forecasting.py               # Seller forecasting and recursive rollout
|   |   |-- main.py                      # FastAPI application and endpoints
|   |   |-- predict.py                   # Pretrained model inference
|   |   |-- preprocessing.py             # Cleaning, standardization, imputation
|   |   |-- replenishment.py             # ROP, safety stock, and reorder engine
|   |   |-- train.py                     # Model training pipeline
|   |   |-- upload.py                    # Upload session store and temp files
|   |   `-- validation.py                # Schema validation and alias resolution
|   |-- tests/                           # 82 pytest tests across six modules
|   `-- requirements.txt
|-- docs/
|   `-- TERMS_AND_CONDITIONS.md
|-- frontend/
|   |-- public/
|   |   `-- compass.svg
|   |-- src/
|   |   |-- app/                         # Router, providers, SEO sync
|   |   |-- components/
|   |   |   |-- charts/                  # Demand and forecast charts
|   |   |   |-- layout/                  # Shell, sidebar, topbar, footer
|   |   |   `-- ui/                      # Buttons, forms, tables, icons
|   |   |-- context/                     # Upload session context
|   |   |-- features/                    # Products and guide pages
|   |   |-- hooks/                       # Route-level document SEO
|   |   |-- pages/                       # Landing, overview, upload, forecast,
|   |   |                                # replenishment, settings, terms
|   |   |-- services/                    # Typed API clients
|   |   `-- types/                       # Shared TypeScript contracts
|   |-- index.html
|   |-- package.json
|   `-- vite.config.ts
|-- PROJECT_DOCUMENTATION.md             # Extended technical documentation
|-- plan.md                              # Frontend redesign implementation plan
|-- LICENSE                              # Apache License 2.0
`-- README.md
```