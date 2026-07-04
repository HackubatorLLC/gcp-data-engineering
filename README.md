# gcp-data-engineering

GCP data-engineering skills for Claude, ported from a Gemini/Antigravity
standalone skill set. Works in the Claude desktop app, the VS Code Claude
extension, and the `claude` CLI.

## Skills (19)

| Skill | Domain |
|---|---|
| `developing-with-bigquery` | BigQuery queries, BigFrames, BQML (incl. Gemini models) |
| `dataform-bigquery` | Dataform pipelines for BigQuery |
| `dbt-bigquery` | dbt pipelines for BigQuery |
| `bigquery-data-transfer-service` | BigQuery Data Transfer Service |
| `discovering-gcp-data-assets` | Find/inspect GCP data assets |
| `federate-lakehouse-catalog` | Lakehouse federated catalogs |
| `data-autocleaning` | Dataform/dbt/BQ data quality |
| `gcp-data-pipelines` | Data pipeline entry point / routing |
| `gcp-dataflow` | Apache Beam on Dataflow |
| `gcp-spark` | Spark on Dataproc |
| `gcp-pipeline-orchestration` | Cloud Composer orchestration |
| `gcp-pipeline-resource-provisioning` | Pipeline resource provisioning |
| `gcp-composer-troubleshooting` | Cloud Composer / Airflow debugging |
| `gcloud-auth-verification` | gcloud auth / ADC troubleshooting |
| `building-data-apps` | React/Vite/Streamlit data apps (+ Gemini Data Analytics chat) |
| `ml-best-practices` | ML / data-analysis best practices |
| `notebook-guidance` | Jupyter notebook guidance |
| `managing-python-dependencies` | Python venv / dependency management |
| `accidental-data-loss-prevention` | Safety — prevent irreversible data loss |

## Prerequisites

These skills drive the standard GCP CLIs via the Bash tool. Install and
authenticate as needed:

- `gcloud` (Google Cloud SDK) — `gcloud auth application-default login`
- `bq` (BigQuery CLI)
- `python3` with the relevant client libraries (BigFrames, dbt, Dataform, Beam) per skill

## Install

```bash
claude plugin marketplace add <your-org>/gcp-data-engineering
claude plugin install gcp-data-engineering@gcp-data-engineering-marketplace
```

Or install the delivered `gcp-data-engineering.plugin` bundle from the plugins UI.

## Notes on the port

- Ported from `~/.gemini/config/skills/`. The same Antigravity→Claude tool-name
  remaps were applied (none were actually present — these skills drive CLIs via
  shell, so they were already tool-agnostic).
- `gemini` references are retained where they name real GCP products (the **Gemini
  Data Analytics API**, BigQuery ML **Gemini models**) — these are not tooling.
- Two Antigravity-specific standalone skills were **not** ported: `antigravity-guide`
  (Antigravity IDE usage) and `skill-repair` (Antigravity skill-manifest mechanics),
  as they don't apply to Claude.
