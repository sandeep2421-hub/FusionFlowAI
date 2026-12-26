# FusionFlowAI

FusionFlowAI forecasts hourly traffic volume at Bengaluru's Silk Board Junction by combining time patterns with weather features.

## 2. Architecture

```text
Traffic + weather CSVs ──> feature engineering ──> historic XGBoost model
                                      └─────────> weather-fused XGBoost model
                                                        │
                                                        v
Browser <── Next.js dashboard <── FastAPI prediction, weather, stats, admin APIs
```

The Python service loads CSV data and serialized models at startup. The Next.js client calls the FastAPI routes for forecasts, model statistics, and admin operations. Live weather is fetched from Open-Meteo for prediction requests.

## 3. Guarantees & Engineering Decisions

- Predictions are built for each hour of the requested date; actual traffic is attached only when matching records exist.
- Historic and weather-fused models use separate feature sets, so forecasts can be compared against a time-only baseline.
- Missing live weather falls back to fixed temperature, humidity, and condition values; missing date-specific weather in the service helper also has defaults.
- Admin-triggered retraining runs as a FastAPI background task; failures are logged by the task. The implementation does not provide an atomic model swap or serialize concurrent retraining requests.

## 4. Measured Results / Tests

- The training script evaluates both models on a held-out 20% split with `random_state=42` and saves R², RMSE, and relative RMSE improvement in `training_summary.pkl`.
- No automated test files or test commands are present in the repository. The numeric values in the stats endpoint are fallback display values, not a verified run of the checked-in model artifacts.

## 5. How to Run

There are no Docker or Maven build files in this repository. Run the backend and frontend in separate terminals.

**Backend (PowerShell):**

```powershell
cd server
python -m venv venv
.\venv\Scripts\python -m pip install -r requirements.txt
.\venv\Scripts\python generate_data.py
.\venv\Scripts\python app\models\train_models.py
.\venv\Scripts\python -m uvicorn app.main:app --port 8000
```

The data generation and training commands are for creating fresh data and models. Existing CSV and model files are checked in.

**Frontend (PowerShell, separate terminal):**

```powershell
cd client
npm ci
npm run dev
```

Open `http://localhost:3000`. From the repository root, `./run_app.ps1` is also provided to set up dependencies and launch both services.

## 6. Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, pandas, scikit-learn, XGBoost, joblib
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Recharts
- **Data and models:** CSV datasets; serialized XGBoost models and training summary
- **External data:** Open-Meteo current weather API
