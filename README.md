# FusionFlowAI

FusionFlowAI forecasts hourly traffic volume at Bengaluru's Silk Board Junction by comparing a historic baseline with a model that also uses weather data.

## Problem

Traffic volume changes by hour and day, while weather can add useful context to a forecast. FusionFlowAI presents hourly predictions and historical context in a dashboard, with a separate admin panel for operating the data and models.

## Architecture

- **Data:** `server/app/data/traffic.csv` and `server/app/data/weather.csv` provide traffic and weather records.
- **Models:** `server/app/models/train_models.py` trains two XGBoost models. The historic baseline uses hour, day of week, and month. The weather-fused model adds temperature, humidity, and encoded weather condition. Serialized artifacts are `historic_model.pkl` and `fused_model.pkl`; `training_summary.pkl` stores validation metrics.
- **API and weather:** A FastAPI backend serves prediction, statistics, weather, and admin operations. Live weather is provided by the Open-Meteo weather API.
- **Dashboard:** Next.js components include `WeeklyChart` and `traffic-chart` for the 24-hour comparative chart, and `HeatmapGrid` for the hour-by-hour congestion heatmap. The dashboard also includes a model validation table and professor explainer.
- **Admin panel:** `client/app/admin/page.tsx` provides secure admin access for live weather simulation, on-demand model retraining, and database ingestion.

## Guarantees/Decisions

- The historic and weather-fused models use separate feature sets so users can compare the baseline and weather-informed forecasts.
- Forecasts are generated for each hour of the requested date. Actual traffic is attached when matching records are available.
- The training script evaluates each model on a held-out 20% split using `random_state=42` and stores R2, RMSE, and relative RMSE improvement in `training_summary.pkl`.
- Admin-triggered retraining runs as a FastAPI background task. Failures are logged; concurrent retraining requests are not serialized and model replacement is not atomic.

## Measured Results

Metrics below are read from the checked-in `server/app/models/training_summary.pkl` artifact:

| Model | R2 | RMSE |
| --- | ---: | ---: |
| Historic baseline | 0.8661318615 | 5.6221095921 |
| Weather-fused | 0.9617796858 | 3.0040545945 |

The stored relative RMSE improvement for the weather-fused model over the historic baseline is **46.5671284909%**.

## How to Run

Run the launcher from the repository root in PowerShell:

```powershell
.\run_app.ps1
```

To start the services separately, use two PowerShell terminals from the repository root.

**Backend:**

```powershell
cd server
python -m venv venv
.\venv\Scripts\python -m pip install -r requirements.txt
.\venv\Scripts\python -m uvicorn app.main:app --port 8000
```

**Frontend:**

```powershell
cd client
npm ci
npm run dev
```

Open `http://localhost:3000` after both services start. The launcher creates missing data or model artifacts when needed; the checked-in data and model artifacts can also be used directly.

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, pandas, scikit-learn, XGBoost, joblib
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Recharts
- **Data and models:** CSV datasets and serialized XGBoost model and training summary artifacts
- **Weather source:** Open-Meteo weather API
