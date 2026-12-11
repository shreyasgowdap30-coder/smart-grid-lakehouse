# smart-grid-lakehouse
# Smart Grid Lakehouse -- Energy & Utilities

A data engineering project on **AWS** that turns smart-meter, tariff,
feeder, outage, and SCADA data into clean, queryable datasets for
consumption, billing, feeder loading, and reliability (SAIDI / SAIFI).

It follows the **Medallion Architecture**: Bronze (raw) → Silver (clean)
→ Gold (business-ready).

------------------------------------------------------------------------

## 1. Architecture

```text
          Source files in Amazon S3
   (meters, tariffs, feeders, outages,
    interval reads, feeder telemetry)
                   │
                   ▼
          Amazon EventBridge
          (schedule / new file)
                   │
                   ▼
┌───────────── AWS Glue Workflow ─────────────┐
│                                             │
│   BRONZE  ───▶  SILVER  ───▶  GOLD          │
│   raw copy      clean &       KPIs &        │
│   + audit       validate      billing       │
│                                             │
└──────────────┬─────────────────┬────────────┘
               │ success         │ failure
               ▼                 ▼
      Glue Crawler → Athena    SNS email/SMS
```

| Step | What happens |
|------|--------------|
| Trigger | EventBridge starts the Glue Workflow on a schedule or when a new file arrives |
| Bronze | Raw files copied to S3 with ingestion time and filename |
| Silver | Clean, validate, remove duplicates, convert meter registers to interval kWh |
| Gold | Daily consumption, monthly bills, feeder loading, SAIDI/SAIFI |
| Serve | Glue Crawler updates the Data Catalog; query with Athena |
| Alerts | Any failure sends an email/SMS through SNS |

------------------------------------------------------------------------

## 2. Input data

| File | Format | Purpose | Known issues |
|------|--------|---------|--------------|
| `interval_reads.psv` | PSV | Cumulative import/export meter readings | Resets, bad quality flag `X`, unknown meters, duplicates |
| `feeder_telemetry.jsonl` | Nested JSONL | SCADA feeder/transformer load | Negative kW values |
| `outages.parquet` | Parquet | Feeder outage events | End time earlier than start time |
| `meters.xml` | XML | Meter master data | Unknown tariff plan |
| `tariffs.json` | JSON | Time-of-use tariff bands | Validate hour bands |
| `feeders.xlsx` | XLSX | Feeder reference data | -- |

------------------------------------------------------------------------

## 3. Medallion layers

### Bronze -- raw

-   Copy the six files into S3 without changing the content.
-   Add ingestion time, source filename, and batch ID.

### Silver -- clean

-   Parse XML, JSON, XLSX, Parquet, PSV, and nested JSONL.
-   Convert cumulative registers to interval usage:
    `interval_kWh = current_register - previous_register`
-   Rules:
    -   Negative difference = meter reset (flag it, don't count it as usage).
    -   Accept quality flags `A` and `E` only.
    -   Reject unknown meters and duplicate meter/timestamp rows.
    -   Interval difference must be 50 kWh or less.
    -   Reject negative SCADA kW values and outages with end before start.

### Gold -- business-ready

| Dataset | Description |
|---------|-------------|
| `daily_consumption` | Daily import/export and consumption |
| `monthly_bills` | `Fixed charge + import cost - export credit` (time-of-use rates) |
| `load_profile` | Consumption by time period |
| `consumption_anomalies` | Unusual consumption patterns |
| `feeder_daily_loading` | Peak load, loading %, load factor |
| `feeder_reliability` | SAIDI and SAIFI per feeder |
| `system_reliability` | Overall SAIDI and SAIFI |

S3 layout:

```text
s3://<bucket-name>/
├── bronze/
├── silver/
└── gold/
```

------------------------------------------------------------------------

## 4. AWS services used

| Service | Use |
|---------|-----|
| Amazon S3 | Stores Bronze, Silver, and Gold data |
| Amazon EventBridge | Triggers the pipeline |
| AWS Glue (Workflow + PySpark jobs) | Runs the ETL |
| AWS Glue Crawler + Data Catalog | Registers table schemas |
| Amazon Athena | SQL queries on Gold data |
| Amazon SNS | Failure alerts |
| Amazon CloudWatch | Logs and monitoring |
| AWS IAM | Access control |

------------------------------------------------------------------------

## 5. Project structure

```text
smart-grid-lakehouse/
├── data/
│   └── sample/              # small sample files for local testing
├── src/
│   ├── bronze/ingest.py
│   ├── silver/
│   │   ├── register_to_interval.py
│   │   └── data_quality.py
│   └── gold/
│       ├── daily_consumption.py
│       ├── monthly_bills.py
│       ├── feeder_loading.py
│       └── reliability.py
├── tests/
├── .github/workflows/       # GitHub Actions
├── requirements.txt
├── run_pipeline.py
├── .gitignore
└── README.md
```

------------------------------------------------------------------------

## 6. Setup: PyCharm + GitHub

### Step 1 -- Create the GitHub repository

1.  Go to GitHub → **New repository** → name it `smart-grid-lakehouse`.
2.  Add a `.gitignore` (Python) and this README.

### Step 2 -- Open the project in PyCharm

1.  PyCharm → **File → New Project** (or **Get from VCS** and paste the GitHub URL).
2.  Choose **Virtualenv** as the interpreter.
3.  Install packages:

``` bash
pip install -r requirements.txt
```

### Step 3 -- Connect PyCharm to GitHub

1.  **File → Settings → Version Control → GitHub** → add your account (use a Personal Access Token).
2.  If the project is not yet linked: **Git → Manage Remotes** → add the repository URL as `origin`.

### Step 4 -- Daily workflow

1.  Write code in PyCharm.
2.  **Commit** (`Ctrl+K`) and **Push** (`Ctrl+Shift+K`).
3.  GitHub Actions runs the tests automatically.

### Step 5 -- Connect GitHub to AWS (secure)

-   Use **GitHub Actions with AWS OIDC** (an IAM role) to deploy Glue scripts to S3.
-   Do **not** store AWS access keys in the repository.

> Never commit AWS keys, `.env` files, or private customer data.

------------------------------------------------------------------------

## 7. Run locally

``` bash
python run_pipeline.py --sample
pytest tests/ -v
```

Local runs use small sample data. AWS Glue is the real cloud ETL
environment.

------------------------------------------------------------------------

## 8. Implementation plan

1.  Create the S3 bucket with `bronze/`, `silver/`, `gold/` folders.
2.  Upload the six source files.
3.  Build and test the Bronze job.
4.  Build and test the Silver jobs (register conversion, data quality).
5.  Build and test the Gold jobs (consumption, billing, loading, reliability).
6.  Create the Glue Workflow linking the jobs.
7.  Add the Glue Crawler and query results in Athena.
8.  Add the EventBridge trigger and SNS failure alerts.
9.  Set up GitHub Actions for tests and deployment.

------------------------------------------------------------------------

## 9. Future ideas

-   **VEE:** estimate missing intervals instead of dropping them.
-   **Net-metering settlement:** extend export-credit logic.
-   **Feeder peak forecasting:** predict future feeder peaks.
