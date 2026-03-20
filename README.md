# Stock Sentiment Analysis Pipeline

Scrapes Reddit (r/wallstreetbets) + financial news and runs sentiment analysis with LLM integration. 

The results are streamed back into MySQL alongside ticker data.

---

A real-time equity sentiment pipeline that ingests Reddit (r/wallstreetbets) and SEC EDGAR filings, scores them using FinBERT, and correlates sentiment signals against price data for trading research.

## What it does

- **Scrapes** Reddit posts and SEC 8-K/10-K filings on a scheduled cadence via Apache Airflow
- **Scores** raw text using a FinBERT sentiment model (HuggingFace) — positive, negative, neutral
- **Stores** sentiment scores alongside existing equity price data in a partitioned MySQL database
- **Visualizes** sentiment vs. price correlation in Metabase dashboards
- **Exposes** sentiment data via FastAPI endpoints for downstream use in trading algorithms

---

## Architecture

```
Reddit (PRAW)          SEC EDGAR
      │                     │
 Airflow DAG           Airflow DAG
      └──────────┬──────────┘
                 ▼
        HuggingFace FinBERT
         (sentiment scoring)
                 │
    ┌────────────┴─────────────┐
    ▼                          ▼
sentiment_scores          ticker_data
 (MySQL)        JOIN        (MySQL)
    └────────────┬─────────────┘
                 ▼
     Metabase Dashboards + FastAPI
```

---

## Database Schema

### `sentiment_scores`

| Column | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| symbol | VARCHAR(10) | Ticker symbol |
| date | DATE | Score date |
| source | VARCHAR(20) | `reddit` or `sec` |
| score | DECIMAL(5,4) | Sentiment score (-1 to 1) |
| label | VARCHAR(10) | positive / negative / neutral |
| raw_text | TEXT | Source text |
| created_at | TIMESTAMP | Insertion time |

Joined against existing `ticker_data` table on `(symbol, date)`.

---



## Airflow DAGs

| DAG | Schedule | Description |
|---|---|---|
| `reddit_ingest` | Every 6 hours | Scrapes r/wallstreetbets for ticker mentions |
| `sec_ingest` | Daily | Pulls new 8-K and 10-K filings from EDGAR |
| `sentiment_scoring` | Daily | Runs FinBERT on unscored text, writes to MySQL |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | Apache Airflow |
| Sentiment Model | FinBERT (HuggingFace) |
| Reddit Ingestion | PRAW |
| SEC Ingestion | SEC EDGAR REST API |
| Database | MySQL (partitioned) |
| API | FastAPI |
| Dashboards | Metabase |
| Version Control | Git + GitHub Actions (CI/CD) |

---

## Notes

- FinBERT is specifically trained on financial text — significantly outperforms general sentiment models for this use case
- SEC filings are fetched via the [EDGAR full-text search API](https://efts.sec.gov/LATEST/search-index?q=%22AAPL%22&dateRange=custom)
- Reddit rate limits apply — PRAW handles backoff automatically
- All DAGs are idempotent and safe to re-run

---

## License

MIT