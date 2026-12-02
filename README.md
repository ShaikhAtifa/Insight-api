# insight-api

A small Python REST API that takes a **messy CSV file**, **cleans it**, **stores it in SQLite**,
and returns **summaries, plain-English insights and a markdown report**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688)
![Tests](https://img.shields.io/badge/tests-8%20passing-brightgreen)

Built as a learning project to practise Python backend skills used in data and research
work: REST APIs, SQL, data pipelines, automation, testing and documentation.
---

## Features

- **Upload a CSV** and get it cleaned automatically
- **Cleaning log:** every change is reported back, nothing changes silently
- **SQL-backed analysis:** summary stats, group-by, top categories
- **Insights in plain English:** strong correlations, outliers (IQR rule), dominant categories
- **Markdown report** for any dataset
- **Batch script** that writes reports for a whole folder of CSVs
- **Input checks:** file type, size limit, empty files, unknown columns, SQL-injection safe
- **8 automated tests** with pytest

### Cleaning steps

1. Tidy column names (`" Unit Price "` becomes `unit_price`)
2. Trim extra spaces in text
3. Convert text columns that are mostly numbers into numbers
4. Remove exact duplicate rows
5. Fill missing values: median for numbers, most common value for text

## Tech stack

Python 3, FastAPI, pandas, SQLite (plain `sqlite3`), pytest, uvicorn

## Getting started

```bash
git clone <your-repo-url>
cd insight-api

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

uvicorn app.main:app --reload
```

Open **http://127.0.0.1:8000/docs** for the interactive API page.

## Example

Upload the sample file:

```bash
curl -F "file=@data/sample_sales.csv" http://127.0.0.1:8000/datasets
```

Response (shortened):

```json
{
  "id": 1,
  "name": "sample_sales.csv",
  "rows_raw": 62,
  "rows_clean": 61,
  "cleaning_log": {
    "duplicate_rows_removed": 1,
    "missing_values_filled": {
      "product":    { "count": 3, "filled_with": "most common='Laptop'" },
      "units_sold": { "count": 5, "filled_with": "median=11" }
    }
  }
}
```

Group total units by region:

```bash
curl "http://127.0.0.1:8000/datasets/1/groupby?by=region&col=units_sold&agg=sum"
```

```json
[
  {"group": "North", "value": 798.0},
  {"group": "East",  "value": 180.0},
  {"group": "West",  "value": 108.0},
  {"group": "South", "value": 89.0}
]
```

Get insights:

```bash
curl http://127.0.0.1:8000/datasets/1/insights
```

```json
{"insights": ["'units_sold' has 1 outlier value(s) by the IQR rule; check them."]}
```

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Check the server is running |
| POST | `/datasets` | Upload and clean a CSV (max 5 MB) |
| GET | `/datasets` | List uploaded datasets |
| GET | `/datasets/{id}` | Metadata and cleaning log |
| GET | `/datasets/{id}/summary` | Rows, columns, numeric stats, top categories |
| GET | `/datasets/{id}/insights` | Plain-English findings |
| GET | `/datasets/{id}/groupby?by=&col=&agg=` | Group and aggregate (`mean`, `sum`, `min`, `max`, `count`) |
| GET | `/datasets/{id}/report` | Markdown report |
| DELETE | `/datasets/{id}` | Delete a dataset |

Errors: `400` bad input (wrong file type, empty file, unknown column), `404` dataset not found,
`413` file too large.

## Batch reports

Clean every CSV in a folder and write one markdown report per file:

```bash
python -m scripts.batch_report data reports
```

## Run the tests

```bash
pytest -q
```

Tests use a temporary database, so your real data is never touched.

## Project structure

```
insight-api/
├── app/
│   ├── main.py        # API routes and input checks
│   ├── cleaning.py    # cleaning steps + cleaning log
│   ├── insights.py    # summaries, insights, markdown report
│   └── db.py          # SQLite connection helper
├── scripts/
│   └── batch_report.py
├── data/
│   ├── sample_sales.csv   # synthetic demo data
│   └── make_sample.py
├── tests/
│   └── test_api.py
└── requirements.txt
```

## Design choices

- **Plain `sqlite3`, no ORM:** keeps the SQL visible and easy to explain.
- **One table per dataset** (`data_<id>`) plus a `datasets` metadata table.
- **Safe SQL:** values use `?` placeholders. Column names cannot be placeholders, so the
  group-by only accepts names that exist in the table, and `agg` must be from a fixed list.
- **Transparent cleaning:** the log is saved and returned with every upload.

## Known limitations

- No login or user accounts
- Median / most-common filling is simple and can hide bias
- ID columns are skipped in insights by name only (`id`, `*_id`)
- Whole dataset is loaded into memory, so it suits small files
- No pagination and no Docker file yet

## Roadmap

- [ ] Pagination and API-key authentication
- [ ] Dockerfile
- [ ] Excel files and date columns
- [ ] Missing-values endpoint and charts

## Author

Atifa Tanveer Shaikh, Computer Science and Engineering, Vishwakarma Institute of Technology, Pune
