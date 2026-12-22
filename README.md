# ClearLedger — Personal Finance Coach & Spending Analyzer

ClearLedger turns raw transaction exports into actionable, personalized guidance **without manual tagging**. This project implements an end-to-end pipeline that ingests the provided datasets, cleans/enriches transactions, produces analytics, predicts **days remaining until a user hits their monthly discretionary limit**, generates top-3 spend reduction recommendations, emits threshold-based alerts, and provides simple Streamlit UIs (dashboard + chat coach).

## Project Structure

- `data/`
  - `raw/` — original inputs (`transactions.csv`, `users.csv`, `cards.csv`, `mcc_codes.json`)
  - `processed/` — generated CSV outputs (enriched tables, analytics, predictions, recommendations, alerts)
  - `artifacts/` — caches and optional persisted artifacts (e.g., categorization cache)
- `scripts/` — runnable entrypoints for each pipeline stage
- `src/` — implementation packages
  - `ingestion/`, `processing/`, `categorization/`, `analytics/`, `prediction/`, `recommendation/`, `notification/`, `coach/`, `ui/`
- `tests/` — unit tests (`python -m unittest -v`)

## Execution Steps

Run commands from the repo root.

### 0) Install dependencies

- Core (should already be available in most Python environments):
  - `python -m pip install pandas numpy scikit-learn`
- UI:
  - `python -m pip install streamlit`
- Optional (for labeled trend chart axes/titles):
  - `python -m pip install altair`

### 1) Ingest (sanity checks)

- Fast demo for one user:
  - `python scripts/ingest.py --client-id 1807`
- Full ingestion report:
  - `python scripts/ingest.py`

### 2) Process (clean + enrich)

- Fast demo for one user:
  - `python scripts/process.py --client-id 1807`
- Full processing for all users (slower / more memory):
  - `python scripts/process.py`

### 3) Categorize (MCC-first taxonomy mapping)

- `python scripts/categorize.py`

### 4) Analytics

- `python scripts/analyze.py`
- Optional anomaly flags:
  - `python scripts/analyze.py --include-anomalies`

### 5) Prediction (days remaining)

- `python scripts/predict.py`

### 6) Recommendations (top 3, percentage cuts)

- Default 10% cut:
  - `python scripts/recommend.py`
- Custom cut percent (example 15%):
  - `python scripts/recommend.py --cut-pct 0.15`

### 7) Notifications (threshold alerts)

- `python scripts/notify.py`

### 8) Run tests

- `python -m unittest -v`

### 9) Run the UIs

- Dashboard:
  - `python -m streamlit run src/ui/app.py`
- Real-Time Chat Coach:
  - `python -m streamlit run src/ui/chat_coach.py`

## Output Files

Generated outputs (paths are relative to repo root):

- Processing
  - `data/processed/transactions_enriched.csv`
  - `data/processed/daily_spend.csv` (daily **discretionary** spend; MCC allowlist + `amount > 0`)
- Categorization
  - `data/processed/transactions_categorized.csv` (adds `taxonomy_category`, `category_source`, `category_rationale`)
  - `data/artifacts/categorization_cache.json` (only used when LLM fallback is enabled)
- Analytics
  - `data/processed/analytics/budget_utilization_monthly.csv`
  - `data/processed/analytics/category_spend_monthly.csv` (MCC-level)
  - `data/processed/analytics/merchant_spend_monthly.csv`
  - `data/processed/analytics/anomalies.csv` (only if `--include-anomalies`)
- Prediction
  - `data/processed/prediction/days_remaining_predictions.csv`
- Recommendations
  - `data/processed/recommendations/top3_recommendations.csv`
- Notifications
  - `data/processed/notifications/alerts.csv`

## Guardrails

- **Privacy / PII:** avoid logging or persisting raw sensitive fields unnecessarily; keep caches minimal.
- **Explainability:** prefer deterministic, auditable rules (MCC descriptions + taxonomy mapping) and simple regression models.
- **Consistency:** use the same discretionary definition across processing, prediction, recommendations, notifications, and UI.
- **Reproducibility:** keep outputs deterministic by default; any optional LLM fallback should be cached and easy to disable.
- **Secrets management (if/when LLM is enabled):** never hardcode API keys; use environment variables (e.g., `LLM_API_KEY`).

