# Inventory Compass Wiki

Retail demand forecasting and inventory replenishment planning.

Inventory Compass turns historical retail sales data into multi-horizon demand forecasts and reorder recommendations. The backend is a FastAPI service built on pandas, NumPy, and scikit-learn. The frontend is a React 19 and TypeScript application built with Vite and Tailwind CSS.

## Start here

| Page | What it covers |
| :--- | :--- |
| [System Architecture](System-Architecture) | Components, data flow, repository layout, technology stack |
| [How It Works](How-It-Works) | Upload, validation, preprocessing, forecasting, replenishment |
| [Mathematical Model](Mathematical-Model) | Features, Ridge regression, rollout, metrics, ROP formulas |
| [API Reference](API-Reference) | Endpoints, payloads, status codes |
| [Data and Validation](Data-and-Validation) | CSV schema, column mapping, validation rules, sessions |
| [Frontend](Frontend) | Routes, design conventions, data modes |
| [Getting Started](Getting-Started) | Installation, configuration, testing |
| [Security and Limitations](Security-and-Limitations) | Security posture and known constraints |

## What the system produces

- Multi-horizon demand forecasts per store and product for 7, 14, or 30 days.
- Model provenance describing how each forecast was produced.
- Holdout metrics: MAE, RMSE, WAPE, and R-squared.
- Reorder point, safety stock, lead-time demand, stockout risk tier, and integer reorder quantity per SKU.

## Data modes

**Seller data mode** uses a CSV uploaded through the API. The file is validated, processed, and used for forecasting and replenishment.

**Demo mode** uses an in-memory sample dataset for product exploration. It is labeled in the interface and never replaces a failed seller request.

## Quick links

- Repository: https://github.com/Md-Arif-hasnat99/Inventory-compass
- README: https://github.com/Md-Arif-hasnat99/Inventory-compass#readme
- Terms and Conditions: https://github.com/Md-Arif-hasnat99/Inventory-compass/blob/main/docs/TERMS_AND_CONDITIONS.md

## License

Released under the Apache License 2.0.