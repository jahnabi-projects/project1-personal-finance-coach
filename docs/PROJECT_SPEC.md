# Introduction to Personal Finance Coach & Spending Analyzer

ClearLedger Inc. needs a Python-based Personal Finance Coach that turns raw transaction exports into actionable, personalized guidance in under 5 minutes, without requiring users to manually tag transactions.

## Problem Statement

ClearLedger's current app requires users to manually tag ~60-150 transactions before they see any insights, leading to ~71% churn before a second session. Users explicitly want actionable guidance, not static reports. ClearLedger has a six-week window to ship an AI-powered solution to strengthen its Series A narrative.

This project builds an end-to-end pipeline that:
1. Loads `transactions.csv`, `users.csv`, `cards.csv`, and `mcc_codes.json`
2. Cleans/validates and joins them into an enriched transaction table with engineered time/spend features
3. Categorizes transactions primarily via `mcc` + `mcc_codes.json` (deterministic MCC descriptions) and maps them into a constrained spend taxonomy using rules/lookup tables; optionally uses an LLM fallback for unmapped/ambiguous cases with caching
4. Powers an interactive spending dashboard (recommended: Streamlit) with spend/budget insights
5. Trains a per-user regression model to predict "days remaining until monthly discretionary limit is reached"
6. Generates ranked category-level reduction recommendations with estimated impact (days extended / dollars saved)
7. Feeds those grounded numbers into a multi-turn conversational coach that remembers user preferences (stateful memory)

## Architecture Overview

### High-level flow

Data Ingestion -> Data Processing -> Analytics & Intelligence -> Prediction Engine -> Recommendation Engine -> Notification System -> User Interface (Dashboard + AI Coach) -> Validation & Testing

### Core components

1) Data Ingestion
- Inputs: `transactions.csv`, `users.csv`, `cards.csv`, `mcc_codes.json`
- Output: raw tables loaded into dataframes with basic type parsing (dates, numerics, IDs)

2) Data Processing
- Cleaning: standardize column names/types, parse dates, coerce amounts, handle missing values
- Integrity: de-duplication, primary-key checks, foreign-key consistency (`client_id`, `card_id`)
- Enrichment: attach MCC descriptions, derive time features (day/week/month), merchant/location features

3) Analytics & Intelligence
- Category-level spend summaries, trends, and budget utilization tracking
- Anomaly flags (optional extension): unusually large spend, new merchant, unusual location/time

4) Prediction Engine
- Goal: predict days remaining before the user reaches their *self-set monthly discretionary limit*
- Model: regression trained per user using their historical daily spend features (no global labeled data required)
- Output: numeric forecast and confidence/uncertainty proxy (e.g., error band from validation split)

5) Recommendation Engine
- Generate ranked suggestions at category level (e.g., top 3 categories to reduce)
- Tie recommendations to measurable impact (estimated days extended / dollars saved)
- Keep suggestions explainable and grounded in observed spending patterns

6) Notification System (local prototype)
- Budget threshold alerts (example: 70% / 85% / 95% of monthly discretionary limit)
- Triggers produced from analytics + prediction outputs

7) User Interface
- Interactive dashboard (recommended: Streamlit) showing spend breakdown, trends, and budget progress
- Conversational AI coach that answers questions and recommends actions using:
  - Transaction context (recent + aggregated)
  - Predictions (days remaining)
  - Ranked recommendations
  - Stateful memory (session + user preferences)

8) Validation & Testing
- Data validation: schema checks, ID consistency, missingness reporting
- Model validation: train/test split by time or rolling validation; sanity checks on predictions
- Categorization validation: deterministic tests for MCC->description and taxonomy mapping, plus mocked LLM responses for fallback prompts (where feasible)

## Folder Structure

Recommended repository structure (adjust to match your course scaffolding):

- `data/`
  - `raw/` (original CSV/JSON inputs)
  - `processed/` (cleaned/enriched tables)
  - `artifacts/` (trained model files, cached LLM results, etc.)
- `src/`
  - `ingestion/` (loaders and schema/type handling)
  - `processing/` (cleaning, joins, feature engineering)
  - `categorization/` (MCC mapping, taxonomy rules, optional LLM fallback + caching)
  - `analytics/` (aggregations, KPIs, anomaly heuristics)
  - `prediction/` (regression pipeline, evaluation)
  - `recommendation/` (ranked actions + impact estimates)
  - `coach/` (system prompt, tools/functions, memory store)
  - `ui/` (Streamlit pages/components)
  - `config/` (settings, env loading)
- `tests/` (unit tests for data processing, feature engineering, prompt parsing)
- `PROJECT_SPEC.md` (this spec)
- `README.md` (run instructions, demo script)

## Dataset Specification

This project uses four provided files.

### `transactions.csv`
- Purpose: core ledger of user spending behavior
- Columns:
  - `id`: transaction identifier
  - `date`: transaction timestamp/date (parseable string)
  - `client_id`: user/customer identifier
  - `card_id`: card identifier
  - `amount`: transaction amount (numeric)
  - `use_chip`: indicator of chip usage
  - `merchant_id`: merchant identifier
  - `merchant_city`, `merchant_state`, `zip`: merchant location fields
  - `mcc`: merchant category code (links to `mcc_codes.json`)
  - `errors`: error/flag field (may be empty)
- Typical joins:
  - `transactions.client_id` -> `users.id`
  - `transactions.card_id` -> `cards.id`
  - `transactions.mcc` -> `mcc_codes.json` key (string/integer coercion required)

### `users.csv`
- Purpose: user profile and budgeting target
- Columns:
  - `id`: user/customer identifier (join key to `transactions.client_id` and `cards.client_id`)
  - `monthly_discretionary_limits`: user's monthly discretionary limit (target for prediction)
  - Additional demographic/financial context fields (age, income, debt, credit score, etc.)

### `cards.csv`
- Purpose: card/account context used to interpret spending behavior and limits
- Columns include:
  - `id`: card identifier (join key to `transactions.card_id`)
  - `client_id`: user/customer identifier (join key to `users.id`)
  - `card_type`, `card_brand`, `has_chip`, `credit_limit`, and other card attributes

### `mcc_codes.json`
- Purpose: MCC -> human-readable description mapping used for categorization and spend grouping
- Structure: JSON object mapping MCC code strings (e.g., `"5812"`) to descriptions (e.g., `"Eating Places and Restaurants"`)

### Derived datasets (recommended)
- `transactions_enriched`: transactions joined with MCC description + card/user context + engineered time features
- `daily_spend`: per-user, per-day discretionary spend used by the regression model (see "Discretionary Spend Definition" under Prediction)

## Module Specifications

### 1) Ingestion
- Load raw files, enforce schemas, and report basic stats (row counts, missingness)
- Provide filtering by a selected `client_id` for demos

### 2) Processing & Feature Engineering
- Normalize datatypes (dates, numeric amounts, IDs)
- Join reference data (MCC descriptions, card attributes, user limits)
- Create features used by analytics + prediction:
  - Time: day-of-week, month, days-into-month
  - Spend: rolling 7/14/30 day averages, category shares
  - Behavior: merchant diversity, transaction frequency

### 3) MCC-First Transaction Categorization (Optional LLM Fallback)
- Primary approach (systematic + consistent):
  - Join `transactions.mcc` to `mcc_codes.json` to derive a deterministic MCC description for each transaction
  - Map MCC descriptions into a constrained spend taxonomy (small, stable set) using rules/lookup tables
- Optional fallback (only when needed):
  - Use an off-the-shelf LLM API to map *unmapped or ambiguous* MCC descriptions / merchant patterns into the same taxonomy
  - Outputs: category + short rationale
- Cost and reproducibility requirements:
  - Cache results to avoid re-categorizing identical merchant/MCC patterns
  - Keep outputs constrained to the taxonomy for consistency

### 4) Analytics & Dashboard
- Interactive charts (category spend, budget utilization, trend over time)
- Drilldowns by category and merchant
- "Time-to-first-insight": compute quickly from processed data (avoid heavy offline preprocessing)

### 5) Regression-based Prediction (Days Remaining)
- Target: days remaining until user hits monthly discretionary limit
- Discretionary Spend Definition (project-specific):
  - Treat a transaction as discretionary if `amount > 0` and `mcc` is in: `5812, 7996, 5814, 5813, 7832, 5815, 5921, 7922, 7995, 3504, 5816, 3260, 5947`
  - Daily discretionary spend is the per-user, per-day sum of discretionary transaction amounts
- Calendar Month Forecasting (project-specific):
  - Forecast from day 1 of each calendar month
  - Use the calendar month end (max date of that month) to compute total days in month
  - Convert the forecast into a "days remaining" value relative to that month end (i.e., position of the predicted limit-hit date within the month)
- Suggested framing:
  - Estimate remaining discretionary budget for current month
  - Predict future daily spend rate using regression on historical daily spend features
  - Convert to days remaining (remaining_budget / predicted_daily_spend)
- Must train on the user's own history (no labeled dataset required)

### 6) Recommendations
- Ranked category-level reduction suggestions:
  - Identify top discretionary categories
  - Propose reductions (e.g., % or $) and estimate impact on days remaining
  - Keep suggestions feasible and grounded in the user's observed behavior

### 7) Conversational Coach (Stateful Memory)
- Multi-turn assistant that can:
  - Answer "Where am I overspending?" and "How long until I hit my limit?"
  - Explain predictions and recommendations with supporting aggregates
  - Remember user preferences (e.g., "don't suggest cutting groceries") and apply them
- Grounding context injection:
  - Summary stats + prediction + top recommendations injected into the system/tool context
  - Coach should cite numbers from analytics rather than hallucinating

## Environment & Configuration

### Runtime
- Python 3.10+ (recommended)

### Suggested libraries
- Data: `pandas`, `numpy`
- Modeling: `scikit-learn`
- Visualization/UI: `streamlit` (optionally `plotly`/`altair`)
- LLM: vendor SDK (e.g., OpenAI-compatible client), plus `python-dotenv` for secrets
- Validation: `pydantic` or lightweight schema checks (optional), `pytest` for tests

### Configuration
- Use environment variables for any API keys (never hardcode):
  - `LLM_API_KEY`
  - `LLM_MODEL` (optional)
- Provide a config layer to control:
  - Selected `client_id` for demo
  - Category taxonomy
  - Caching on/off and cache location

## Known Constraints & Limitations

- No labeled training data and limited ML expertise: prefer simple, explainable models and features.
- Cost constraints: minimize LLM calls via caching, batching, and constrained outputs.
- Personal finance data is sensitive: avoid logging raw PII; use minimal retention for cached prompts/responses.
- Dataset era: transactions cover the 2010s; patterns may not reflect current merchant ecosystems.
- "Notification system" is a local prototype; production delivery channels are out of scope for this build.

## Out of Scope

- Production-grade mobile app, authentication, and backend infrastructure
- Real bank integrations (Plaid, etc.) and real-time streaming updates
- Full fraud detection; only lightweight anomaly indicators are expected (if included)
- Human-in-the-loop labeling workflows (the system must work without manual tagging)

## Evaluation Checklist

- CSV ingestion works for a chosen `client_id` and produces a clean, joined dataset.
- All transactions are categorized without manual tagging; results are cached and reproducible.
- Dashboard is interactive and communicates key spend/budget insights.
- Regression model trains on user history and outputs "days remaining" to limit for the current month.
- Recommendation engine produces ranked, category-level suggestions with estimated impact.
- Conversational coach supports multi-turn Q&A, uses grounded context (numbers), and retains session memory.
- Each major design choice is explainable in terms of the business constraints (time-to-value, cost, lack of labels).
