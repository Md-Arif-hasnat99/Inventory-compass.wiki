# How It Works

The backend processes a seller dataset in five stages.

## Stage 1 - Upload

`POST /api/upload` accepts a multipart CSV file. The service checks the content type, the 50 MB size limit, and that the file is not empty. It then creates a UUID4 session, writes the bytes to an OS temporary file, and parses the header row.

The response includes the upload ID, row count, detected columns, an automatically resolved canonical mapping, unmapped columns, and a five-row preview. Validation does not run automatically at this stage.

## Stage 2 - Validate

`POST /api/upload/{upload_id}/validate` performs the full validation pipeline. The caller may supply a mapping override in the request body:

```json
{
  "mapping": {
    "date": "SaleDate",
    "units_sold": "QuantitySold",
    "product_id": "ProductSKU",
    "store_id": "ShopID",
    "inventory_level": "InventoryOnHand"
  }
}
```

The result status is `valid`, `valid_with_warnings`, or `invalid`, with explicit error and warning lists, a parsed date range, and preview rows.

## Stage 3 - Preprocess

Validated data is standardized to canonical column names, cleaned, deduplicated, chronologically sorted, and median-imputed. Each `(Store ID, Product ID)` pair is treated as an independent time series.

## Stage 4 - Forecast

`POST /api/forecast/{upload_id}` builds features, selects a model strategy, trains when appropriate, evaluates on a chronological holdout split, refits on all available data, and runs a recursive rollout for the requested horizon.

The response includes per-day predictions, the model type and provenance, warnings, and holdout metrics when a seller model was trained.

## Stage 5 - Replenish

`POST /api/replenishment/{upload_id}` converts forecast demand into inventory decisions. Daily demand is the mean predicted demand across the requested horizon for each series. Current inventory comes from the last observed `Inventory Level` value or from a per-product override. The engine then calculates lead-time demand, safety stock, reorder point, risk tier, days of supply, and reorder quantity.

## Model strategies

| Condition | Strategy | Provenance value |
| :--- | :--- | :--- |
| `model_preference = baseline` | Moving-average or mean baseline | `baseline_heuristic` |
| `auto` and unique dates < 14 | Moving-average or mean baseline | `baseline_heuristic` |
| `model_preference = pretrained` | Pretrained Linear Regression | `pretrained_compatible` |
| Otherwise, or pretrained load failure | Seller-trained Ridge regression | `seller_trained` |

Baseline behavior:

- With at least 7 unique dates, the forecast uses the mean of the last seven observations.
- With fewer than 7 unique dates, the forecast uses the overall mean demand.
- A warning is always attached to baseline forecasts.