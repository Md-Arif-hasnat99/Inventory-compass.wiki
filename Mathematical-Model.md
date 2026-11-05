# Mathematical Model

## Series definition

Let a series be one pair of store and product. For series $i$, the observed demand at day $t$ is $y_{i,t}$. Features for day $t$ are computed only from observations before $t$.

## Feature engineering

Calendar features are derived from the date: day of week, day of month, month, ISO week of year, weekend flag, and quarter.

Temporal features use an explicit shift of one day before any window is computed:

$$
\text{lag}_k(i,t) = y_{i,t-k}, \qquad k \in \{1, 7, 14\}
$$

$$
\text{roll-mean}_w(i,t) = \frac{1}{w} \sum_{j=1}^{w} y_{i,t-j}, \qquad w \in \{7, 14, 30\}
$$

$$
\text{roll-std}_7(i,t) = \sqrt{\frac{1}{6} \sum_{j=1}^{7} \left(y_{i,t-j} - \text{roll-mean}_7(i,t)\right)^2}
$$

Categorical fields (store, product, category, region, weather, seasonality) are label-encoded. Unseen categories in inference are mapped to $-1$ rather than silently coerced to class $0$.

Contextual numeric features include price, discount, inventory level, holiday or promotion flag, and competitor pricing when present.

The complete 24-feature vector is:

```
day_of_week, day_of_month, month, week_of_year, is_weekend, quarter,
lag_1, lag_7, lag_14,
roll_mean_7, roll_mean_14, roll_mean_30, roll_std_7,
store_enc, product_enc, category_enc, region_enc, weather_enc, season_enc,
Price, Discount, Inventory Level, Holiday/Promotion, Competitor Pricing
```

## Forecast model

The seller-trained model is Ridge regression with $\alpha = 1.0$:

$$
\hat{y} = \beta_0 + \sum_{j=1}^{p} \beta_j x_j
$$

The objective minimizes squared error with L2 regularization:

$$
\min_{\beta} \sum_{i=1}^{n} \left(y_i - \hat{y}_i\right)^2 + \alpha \sum_{j=1}^{p} \beta_j^2
$$

Predictions are clipped at zero because demand cannot be negative:

$$
\hat{y} \leftarrow \max(0, \hat{y})
$$

Training uses an 80/20 chronological split. The earliest 80 percent of unique dates form the training set and the most recent 20 percent form the holdout test set. After metrics are computed, the model is refit on all valid rows for future forecasting.

## Recursive multi-step rollout

For a horizon $H \in \{7, 14, 30\}$, the model predicts sequentially:

$$
\hat{y}_{t+h} = f\left(x_{t+h}\right), \qquad h = 1, \dots, H
$$

At step $h = 1$, lag and rolling features use observed actuals up to day $t$. For steps $h \ge 2$, earlier predictions replace unobserved actuals inside the lag and rolling windows. No future actual value is ever used.

## Evaluation metrics

Metrics are computed only on the chronological holdout set.

Mean Absolute Error:

$$
\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} \left| y_i - \hat{y}_i \right|
$$

Root Mean Squared Error:

$$
\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2}
$$

Weighted Absolute Percentage Error:

$$
\text{WAPE} = \frac{\sum_{i=1}^{n} \left| y_i - \hat{y}_i \right|}{\sum_{i=1}^{n} \left| y_i \right|} \times 100\%
$$

Coefficient of determination:

$$
R^2 = 1 - \frac{\sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2}{\sum_{i=1}^{n} \left( y_i - \bar{y} \right)^2}
$$

WAPE is the primary supply-chain error measure because it remains defined when individual days have zero sales. A negative $R^2$ indicates the model performs worse than predicting the historical mean.

## Replenishment model

For each series, daily demand $d$ is the mean forecast over the horizon:

$$
d = \frac{1}{H} \sum_{h=1}^{H} \hat{y}_{t+h}
$$

Expected lead-time demand, with supplier lead time $L$ in days:

$$
\text{LTD} = d \times L
$$

Safety stock, with buffer $B$ in days:

$$
\text{SS} = d \times B
$$

Reorder point:

$$
\text{ROP} = \text{LTD} + \text{SS}
$$

Net inventory, where $I_{\text{on hand}}$ is current stock and $I_{\text{on order}}$ is outstanding supply:

$$
I_{\text{net}} = I_{\text{on hand}} + I_{\text{on order}}
$$

Recommended integer reorder quantity:

```math
Q^* =
\begin{cases}
\left\lceil \text{ROP} - I_{\text{net}} \right\rceil, & I_{\text{net}} < \text{ROP} \\
0, & I_{\text{net}} \ge \text{ROP}
\end{cases}
```

Days of supply:

$$
\text{Days of supply} = \frac{I_{\text{on hand}}}{d}
$$

When $d = 0$, no reorder is generated unless current inventory is zero or negative, in which case the risk is HIGH.

## Risk classification

| Risk tier | Condition | Interpretation |
| :--- | :--- | :--- |
| HIGH | $I_{\text{on hand}} \le 0$ or $I_{\text{net}} < \text{LTD}$ | Stockout is expected before the next delivery |
| MEDIUM | $\text{LTD} \le I_{\text{net}} < \text{ROP}$ | Stock is below the target safety buffer |
| LOW | $I_{\text{net}} \ge \text{ROP}$ | Inventory covers lead-time demand and safety stock |

Risk is always rendered with a text label in the interface, not by color alone.