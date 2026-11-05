# Data and Validation

## CSV input schema

Required columns are a date column and a units-sold column. Additional columns improve feature quality and replenishment accuracy.

```csv
Date,ShopID,ProductSKU,QuantitySold,InventoryOnHand,SellingPrice,Category
2024-01-01,Store_A,SKU_101,18,80,25.00,Apparel
2024-01-02,Store_A,SKU_101,15,65,25.00,Apparel
2024-01-03,Store_A,SKU_101,22,50,25.00,Apparel
2024-01-01,Store_B,SKU_102,12,40,15.50,Footwear
2024-01-02,Store_B,SKU_102,14,28,15.50,Footwear
```

Upload constraints:

- File extension: `.csv`
- Content type: `text/csv`, `application/csv`, `application/octet-stream`, or `text/plain`
- Maximum size: 50 MB
- Minimum rows: 8

## Column mapping

The validator resolves common header variants to canonical fields.

| Canonical field | Required | Accepted headers |
| :--- | :--- | :--- |
| `date` | Yes | `Date`, `date`, `transaction_date`, `sale_date`, `order_date`, `sales_date`, `SaleDate` |
| `units_sold` | Yes | `Units Sold`, `units_sold`, `sales`, `quantity_sold`, `demand`, `qty_sold`, `units`, `quantity`, `qty`, `UnitsSold`, `QuantitySold` |
| `product_id` | No | `Product ID`, `product_id`, `ProductID`, `SKU`, `item_id`, `sku`, `ProductSKU` |
| `store_id` | No | `Store ID`, `store_id`, `StoreID`, `shop_id`, `store`, `location_id`, `ShopID` |
| `inventory_level` | No | `Inventory Level`, `inventory_level`, `stock`, `current_inventory`, `stock_level`, `inventory`, `on_hand`, `onhand`, `InventoryOnHand` |
| `price` | No | `Price`, `price`, `unit_price`, `selling_price`, `SellingPrice` |
| `discount` | No | `Discount`, `discount`, `discount_pct`, `discount_percent`, `disc` |
| `promotion` | No | `Holiday/Promotion`, `promotion`, `promo`, `is_promo`, `holiday`, `is_holiday` |
| `category` | No | `Category`, `category`, `product_category`, `dept`, `department` |
| `region` | No | `Region`, `region`, `area` |
| `weather` | No | `Weather Condition`, `weather`, `weather_condition` |
| `seasonality` | No | `Seasonality`, `seasonality`, `season` |
| `competitor_pricing` | No | `Competitor Pricing`, `competitor_pricing`, `comp_price`, `competitor_price` |

If automatic detection is wrong, submit an explicit mapping via the validation endpoint and the override is persisted on the session.

## Validation rules

The validator applies the following checks in order:

1. **File content and size** - reject empty files and files larger than 50 MB.
2. **Header resolution** - resolve aliases to canonical fields; error if `date` or `units_sold` cannot be resolved.
3. **Date parsing** - parse dates and report unparseable or mixed formats as errors.
4. **Demand validity** - demand values must be numeric and non-negative.
5. **Duplicate records** - detect duplicate `(date, store, product)` combinations and emit warnings.
6. **Sufficiency** - require at least 8 rows for forecasting; warn when history is shorter than 14 unique dates.
7. **Temporal continuity** - detect large gaps and report them as warnings.

A dataset with blocking errors is marked `invalid`. A dataset with only warnings is marked `valid_with_warnings`.

## Session lifecycle

- Sessions are stored in an in-memory dictionary within the backend process.
- Raw CSV bytes are written to an OS temporary file with a UUID-based name; client filenames are never used on disk.
- Session metadata includes status, filename, size, row count, detected columns, canonical mapping, validation results, preview rows, and cached forecast and replenishment payloads.
- Sessions expire after 7,200 seconds (two hours) and are purged lazily on the next write.
- `DELETE /api/upload/{upload_id}` removes the session and its temporary file immediately.

Because the store is process-scoped, restarting the backend clears all active sessions.

## Demo data and seller data

| Behavior | Seller data | Demo data |
| :--- | :--- | :--- |
| Source | Uploaded CSV session | In-memory sample fixtures |
| Badge | Dataset state pill in the topbar | `Demo data` pill in the topbar |
| Failure behavior | Explicit error state; no silent fallback | Local sample rendering |
| Provenance | Actual model type and holdout metrics | Demo labeling |
| Reset | Clear dataset in the topbar | Not applicable |

A failed seller request never replaces seller results with synthetic data.