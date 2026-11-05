# API Reference

Base URL: `http://127.0.0.1:8000`

## Service and model

| Method | Path | Description |
| :--- | :--- | :--- |
| GET | `/` | Service name, status, and model-loaded flag |
| GET | `/health` | Health check with model-loaded flag |
| GET | `/api/health` | Alias of the health check |
| GET | `/api/model/metadata` | Model specification, medians, and training metrics |
| GET | `/api/model/f1-metrics` | Stockout-detection metrics from `reports/f1_metrics.json` |
| GET | `/api/model/benchmarks` | Model comparison rows from `reports/model_comparison.csv` |

## Upload and validation

| Method | Path | Description |
| :--- | :--- | :--- |
| POST | `/api/upload` | Upload a CSV; returns `201` with upload ID and preview |
| GET | `/api/upload/{upload_id}` | Retrieve current session state |
| POST | `/api/upload/{upload_id}/validate` | Validate the dataset or apply a mapping override |
| DELETE | `/api/upload/{upload_id}` | Delete the session and its temporary file; returns `204` |

## Forecasting

| Method | Path | Description |
| :--- | :--- | :--- |
| POST | `/api/forecast/{upload_id}` | Generate a forecast for horizon 7, 14, or 30 |
| GET | `/api/forecast/{upload_id}` | Retrieve the cached forecast |

`POST /api/forecast` accepts parameters in the query string or JSON body:

```json
{
  "horizon_days": 14,
  "model_preference": "auto",
  "store_id": null,
  "product_id": null
}
```

`model_preference` accepts `auto`, `seller_trained`, `pretrained`, or `baseline`.

## Replenishment

| Method | Path | Description |
| :--- | :--- | :--- |
| POST | `/api/replenishment/{upload_id}` | Generate or refresh replenishment recommendations |
| GET | `/api/replenishment/{upload_id}` | Retrieve cached recommendations |

```json
{
  "lead_time_days": 4,
  "safety_stock_days": 2,
  "horizon_days": 14,
  "inventory_overrides": {
    "SKU_101": 80
  }
}
```

Constraints: `lead_time_days >= 1.0`, `safety_stock_days >= 0.0`, and `horizon_days` in `{7, 14, 30}`.

Error responses use standard FastAPI semantics: `400` for invalid parameters, `404` for unknown or expired sessions, and `500` for engine failures.