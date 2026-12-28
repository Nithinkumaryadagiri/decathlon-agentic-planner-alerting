# Agentic Alerting for Supply Planners

Synthetic-data learning project built for interview preparation. Industry-style pipeline with validation, KPI computation, forecasting, anomaly detection and drift monitoring. No production or employer data is used.

## Architecture
```mermaid
flowchart LR
 A[Synthetic source] --> B[Validation gate] --> C[KPI computation] --> D[Forecast and anomalies] --> E[Drift monitoring] --> F[Reporting]
```

## What it does
- Generated planner alerts when forecast error, stock cover or demand shifted sharply.
- Ranked recommendations by expected stockout and excess inventory impact.
- Logged alert precision feedback for continuous threshold tuning.

## Technologies
Python, Airflow, AWS, Tableau

## Run
```bash
python3 main.py
python3 -m unittest test_main.py
```
