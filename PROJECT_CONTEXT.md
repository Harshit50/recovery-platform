# PROJECT_CONTEXT.md

This file is the source of truth for the Personal Recovery & Physiology Anomaly Platform.
Read this first at the start of every Claude session — it contains who I am, what we're
building, how we work together, and the running decisions log.

> **Note:** the canonical master prompt (with the seven phases, learning objectives, and
> collaboration rules) lives in the conversation that bootstrapped this repo. As we make
> decisions, capture them in the **Decisions Log** at the bottom of this file.

## Phase status

| Phase | Description                                              | Status      |
| ----- | -------------------------------------------------------- | ----------- |
| 1     | Setup, repo scaffolding, Databricks workspace            | IN PROGRESS |
| 2     | Bronze ingestion with Auto Loader                        | NOT STARTED |
| 3     | Silver — physiology feature engineering with DLT         | NOT STARTED |
| 4     | Gold — per-user baselines and z-score features           | NOT STARTED |
| 5     | ML — sleep classifier and anomaly detector               | NOT STARTED |
| 6     | Recovery score, dashboard, orchestration, polish         | NOT STARTED |

## Decisions log

<!-- Append entries as `### YYYY-MM-DD — short title` with rationale. -->

### 2026-04-29 — Use AWS 14-day trial over Free Edition
**Why:** Free Edition gates Asset Bundles + scheduled Lakeflow Jobs, which are explicit
learning objectives. AWS trial gives full Unity Catalog metastore configuration.
**Trade-off:** 14-day clock; we front-load Databricks-native work and do local dev first.
*(Pending user confirmation — verify Free Edition feature matrix before activating trial.)*

### 2026-04-29 — Repo init in `Desktop/Personal Recovery & Physiology Anomaly Platform/`
**Why:** Stray `.git` directory exists at `$HOME` (likely accidental). We init a fresh repo
inside the project folder so this project's history isn't mixed with home-folder noise.
**Action item:** investigate the home-level `.git` separately some other day.

## Dataset quirks

<!-- Add as we discover them in Phase 1 / 2. -->

_None yet._
