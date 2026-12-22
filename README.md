# OrderFlow Lakehouse

## Project Overview
A Modern Data Engineering project developed during the Madad training program at SDAIA Academy.

The project builds a reliable Mini-Lakehouse for processing order and shipment events using Apache Spark and Delta Lake.

## Business Question
How can we provide reliable shipment indicators using only the information available at a specific point in time?

## Data Architecture

```text
Raw JSON Files
      ↓
Bronze Layer
      ↓
Validation and Deduplication
      ├──→ Quarantine and Replay Audit
      ↓
Silver Layer
      ↓
Gold Layer
      ↓
Shipment Indicators
```
## Technologies
- Python
- Apache Spark
- Delta Lake
- Spark Structured Streaming
- Google Colab
- GitHub

## Project Implementation

### Day 1 - Data Ingestion
- Ingested raw order events into the Bronze layer.
- Preserved source information for traceability.
- Applied ETL and ELT concepts.

### Day 2 - Data Validation and Transformation
- Validated incoming events.
- Separated invalid records and duplicate events.
- Built Silver and Gold layers.
- Applied data quality checks and version control.

### Day 3 - Streaming and Reconciliation
- Processed new arrivals using Structured Streaming.
- Used checkpoints to prevent reprocessing.
- Verified consistency between batch and streaming results.

## Snapshot Cutoff
The Gold snapshot uses a strict 09:00 UTC cutoff. Both event time and arrival time must be before the cutoff to prevent future information from affecting historical indicators.

## Data Quality Results

| Metric | Result |
|---|---:|
| Total arrivals | 17 |
| Unique Silver events | 12 |
| Quarantined records | 3 |
| Exact replays | 2 |
| Gold snapshots | 5 |
| Automated technical self-check | 65/65 |

The automated self-check is not the final workshop grade.

## Key Design Decisions
- A16 is an exact replay and is retained for audit without creating a duplicate Silver event.
- E15 is valid in Silver but arrived too late for the 09:00 UTC Gold snapshot.

## How to Run
1. Open Madad.ipynb in Google Colab
2. Select a fresh CPU runtime.
3. Run the Setup cell.
4. Execute Day 1, Day 2 and Day 3 in order.
5. Run the technical self-check.
6. Review the quality report and validation results.

## Limitations
- The project uses synthetic data.
- Streaming uses a local JSON file source.
- The project is an educational implementation, not a production system.
- No machine learning model is trained or deployed.

## Acknowledgments
Developed as part of the Madad Modern Data Engineering training program at SDAIA Academy.

[SDAIA Academy GitHub](https://github.com/SDAIAAcademy)
