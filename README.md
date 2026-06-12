# Churn Prediction Web App — Starter

End‑to‑end template to build a customer churn prediction system for an e‑commerce business.

## What’s inside
- **Data & Features**: scripts to create training sets and engineer features.
- **Model Training**: modular training & evaluation (scikit‑learn compatible).
- **Inference API**: FastAPI service exposing `/predict` & `/health`.
- **Minimal Frontend**: a simple web page that calls the API.
- **Configurable**: edit `config/config.json` to point to your data + experiment settings.

> This starter is framework‑agnostic; you can swap the model (e.g., XGBoost/LightGBM), the DB (e.g., Postgres/BigQuery), and the orchestrator (Airflow/Prefect).

## Quickstart

1) Create a Python env (3.10+ recommended) and install deps:
```bash
pip install -r requirements.txt
```

2) Put your raw CSVs in `data/raw/` (see schemas in `data/sample/`). Or connect to your data warehouse in `src/utils/io.py`.

3) Build a training set and train a model:
```bash
python -m src.training.prepare_data --config config/config.json
python -m src.training.train_model --config config/config.json
python -m src.training.evaluate --config config/config.json
```

4) Serve the model:
```bash
uvicorn src.inference.app:app --reload --host 0.0.0.0 --port 8000
```

5) Open `frontend/index.html` in a browser. It calls `http://localhost:8000/predict`.

## Project layout
```
churn-webapp-starter/
├── config/
│   └── config.json
├── data/
│   ├── raw/                 # put your raw exports here
│   └── sample/              # toy samples to understand schema
├── models/                  # trained artifacts (.joblib, .json)
├── notebooks/               # exploration / EDA
├── src/
│   ├── features/            # feature engineering
│   ├── training/            # data prep, training, eval
│   ├── inference/           # FastAPI app and model loader
│   └── utils/               # IO, config, logging helpers
└── frontend/                # tiny demo website (vanilla HTML/JS)
```

## Next steps / TODO
- Add proper auth & rate limiting to the API.
- Replace sample features with your real business logic.
- Add monitoring (data drift, performance, latency) and logging.
- Containerize (`Dockerfile`) and deploy behind an API gateway.
- Schedule retraining via Airflow/Prefect/GitHub Actions.


## Dashboard & Analytics
- Train the model and (optionally) run permutation importance:
  ```bash
  python -m src.training.feature_importance --config config/config.json
  ```
- Start the API:
  ```bash
  uvicorn src.inference.app:app --reload --host 0.0.0.0 --port 8000
  ```
- Open `frontend/dashboard.html` → set API base (default `http://localhost:8000`) → **Load**.

Endpoints:
- `GET /analytics/summary` → KPIs, ROC AUC, feature importance, recency cohorts
- `GET /analytics/distribution` → histograms + label balance
- `POST /predict-batch` → score multiple rows in one call
