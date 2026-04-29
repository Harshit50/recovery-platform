# Personal Recovery & Physiology Anomaly Platform

End-to-end Databricks platform that ingests simulated wearable biosensor streams, learns each user's personal physiological baseline, computes a daily recovery score, and flags anomalies that may indicate illness, overtraining, or sleep disruption.

> **Status:** Phase 1 — Setup & Scaffolding (in progress).

## Stack

- Databricks Free Edition (Unity Catalog, Delta Lake, Delta Live Tables, MLflow, Lakeflow Jobs, AI/BI Dashboards)
- Python 3.11+, PySpark, Delta
- Databricks Asset Bundles (DABs) for deployment
- GitHub Actions for CI

## Architecture (medallion)

| Layer  | Purpose                                                         |
| ------ | --------------------------------------------------------------- |
| Bronze | Raw biosensor streams ingested via Auto Loader into Delta       |
| Silver | Cleaned, physiology-aware features (HRV, motion-rejected HR)    |
| Gold   | Per-user baselines + personalized z-score daily features        |
| ML     | LSTM sleep classifier + hybrid CUSUM/IsolationForest anomaly    |

## Data sources

- **MMASH** (PhysioNet) — primary HRV/sleep cohort
- **PMData** (PhysioNet) — longitudinal Fitbit cohort for baselines
- **PPG-DaLiA** (UCI) — optional, for motion-artifact rejection

## Repo layout

See [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) for the full layout, decisions log, and per-phase prompts.

## License

MIT — see [LICENSE](LICENSE).
