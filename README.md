# Silver Layer — Unified Campaign Performance

## Overview

This script consolidates **multi-channel campaign performance data** from five independent bronze sources into a single, analytics-ready silver table in **Google BigQuery**.

It is part of a broader **Bronze → Silver → Gold** medallion architecture built to power CRM and marketing analytics dashboards.

---

## Problem

Each marketing channel (Push, Email, SMS, Web Push, and journey-based automation via Architect) lands in its own bronze table with **inconsistent schemas**:

| Challenge | Detail |
|---|---|
| Different column names | `Campaign_Name` vs `Campaign`, `Total_Opens` vs `Opens` |
| Missing metrics per channel | Push has no `Sent`; SMS and Web Push have no `Opens` |
| Mixed data types | Numeric fields stored as strings across sources |
| Architect classification | Journey names encode the channel via naming conventions (`ps_`, `em_`, `ss_`, `we_`), requiring reclassification logic |

---

## Solution

A single `CREATE OR REPLACE` query that:

1. **Standardizes schema** across all five sources via explicit column aliasing and `SAFE_CAST`
2. **Fills NULL explicitly** where a channel does not produce a given metric — preserving schema consistency for downstream tools
3. **Reclassifies Architect journeys** by inspecting naming convention prefixes, keeping unmatched journeys as `'ARCHITECT'` for traceability
4. **Unions all sources** into `silver.unified_campaign_performance`, refreshed daily via scheduled query

---

## Schema Output

| Column | Type | Description |
|---|---|---|
| `extraction_date` | DATE | Date the data was extracted from the CDP |
| `send_date` | DATE | Campaign send date (NULL for Architect) |
| `channel` | STRING | Standardized channel name |
| `campaign_name` | STRING | Original campaign or journey name |
| `delivered` | FLOAT64 | Number of delivered messages |
| `sent` | FLOAT64 | Number of messages sent (NULL where unavailable) |
| `opens` | FLOAT64 | Total opens (NULL where unavailable) |
| `clicks` | FLOAT64 | Total clicks (NULL where unavailable) |

---

## Stack

- **Platform:** Google BigQuery
- **Architecture:** Medallion (Bronze / Silver / Gold)
- **Scheduling:** BigQuery Scheduled Queries
- **Downstream:** Looker Studio dashboards

---

## Usage

Replace `{project}` with your GCP project ID before running.

```sql
CREATE OR REPLACE TABLE `{project}.silver.unified_campaign_performance` AS
...
```
