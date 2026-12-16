## PHASE 2 

## Phase 2: Demand Forecasting Model

### Objective
Develop a machine learning model to predict the next 30 days of sales for every store-item combination and convert demand forecasts into actionable inventory decisions.

### 1. Feature Engineering

Raw sales data alone is not sufficient for accurate demand forecasting. Therefore, we created additional features to help the model identify sales patterns, seasonality, and historical demand.

**Date Features**
- Year
- Month
- Day
- Weekday
- Week of the year
- Weekend indicator

**Lag Features**

Historical sales values were used to capture recurring demand patterns:
- `lag_35` – Sales 35 days earlier
- `lag_42` – Sales 42 days earlier
- `lag_49` – Sales 49 days earlier
- `lag_364` – Sales on the corresponding weekday in the previous year

**Rolling Average Features**
- `roll_mean_7` – 7-day rolling average
- `roll_mean_28` – 28-day rolling average

Lags start at 35 days to ensure that the model does not depend on recent actual sales that would be unavailable when forecasting 30 days into the future.

### 2. Time-Based Train/Validation Split

The dataset was divided chronologically to simulate real-world forecasting conditions.

| Dataset | Period | Records |
|---|---|---:|
| Training | January 2013 – September 2017 | 685,000 |
| Validation | October 2017 – December 2017 | 46,000 |

A time-based split was used instead of random splitting to ensure that the model learns from historical data and predicts future demand.

### 3. Model Training – LightGBM

A global LightGBM regression model was trained using historical sales and engineered features.

- One global model was used for all 500 store-item combinations.
- Early stopping was applied to prevent unnecessary training and reduce overfitting.
- The model learned patterns across different stores and products.

### 4. Model Evaluation

The model was evaluated using Mean Absolute Error (MAE) and Symmetric Mean Absolute Percentage Error (SMAPE).

| Model | MAE | SMAPE |
|---|---:|---:|
| Baseline (same weekday last year) | 8.35 | 17.86% |
| **LightGBM** | **5.92** | **12.46%** |

**Performance Highlights**
- LightGBM achieved an MAE of 5.92.
- SMAPE was reduced from 17.86% to 12.46%.
- The model achieved approximately 30% lower MAE compared with the baseline.
- Feature importance analysis highlighted the 28-day rolling average and previous-year sales as important forecasting features.

### 5. 30-Day Demand Forecasting

After evaluation, the model was retrained using the complete available historical dataset.

- The final model was trained with 892 trees.
- It generated 30-day sales predictions for 500 store-item combinations.
- Total predictions generated: **15,000** (500 × 30).
- Forecast results were exported to `forecast.csv`.

### 6. Inventory Optimization Logic

The demand forecasts were converted into inventory recommendations using safety stock and reorder point calculations.

**Safety Stock**

Safety stock provides an additional buffer against unexpected demand variations.

`Safety Stock = Z × Demand Standard Deviation × √Lead Time`

**Reorder Point**

The reorder point identifies when new inventory should be ordered.

`Reorder Point = Demand During Lead Time + Safety Stock`

**Inventory Status**
- `REORDER` – Current stock is below the reorder point.
- `OK` – Current stock is sufficient.

**Order Quantity**

The quantity of inventory recommended for replenishment based on forecast demand and the inventory position.

**Inventory Analysis Results**

| Status | Number of Items |
|---|---:|
| REORDER | 182 |
| OK | 318 |
| **Total** | **500** |

*Note: Current inventory levels were simulated for demonstration purposes.*

### Phase 2 Deliverables

The following outputs were generated:

| File | Description |
|---|---|
| `02_model.ipynb` | Complete model development and evaluation notebook |
| `lgbm_model.pkl` | Trained LightGBM model |
| `forecast.csv` | 30-day sales predictions |
| `inventory_plan.csv` | Inventory recommendations, reorder points and order quantities |

**Reusable Function:** `make_features()` was developed to generate the required forecasting features and can be reused during Phase 3 AWS Lambda integration.

### Phase 2 Outcome

Successfully developed a global LightGBM demand forecasting model using 913,000 sales records, achieving **12.46% SMAPE** and generating 15,000 future sales predictions. The forecasts were integrated with inventory optimization logic to identify products requiring replenishment.

**Phase 2 Status: Completed**

Next: **Phase 3 – AWS Cloud Deployment and Serverless Integration**
