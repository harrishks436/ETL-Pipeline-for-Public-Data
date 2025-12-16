# COVID-19 ETL Pipeline (Python)

This project implements a complete **ETL (Extract, Transform, Load) pipeline** for COVID-19 data using Python.  
It fetches raw COVID-19 statistics, cleans and aggregates the data, stores it in a database, and exports final analytical outputs to CSV, with full execution logging.

---

## Pipeline Overview

The pipeline follows standard ETL architecture:

### 1. Extract
- Fetches live or remote COVID-19 data
- Stores raw data locally for backup and traceability

### 2. Transform
- Cleans invalid and missing values
- Normalizes column formats
- Aggregates statistics by continent
- Exports intermediate CSV files

### 3. Load
- Creates database tables if not present
- Loads country-level and continent-level data
- Queries top affected countries
- Exports final dataset from the database

---

## Key Features

- Modular ETL design (`extract`, `transform`, `load`)
- UUID-based execution tracking
- Structured logging with CSV log export
- Automatic database table creation
- Final analytics export to CSV
- Log analysis and summary generation

---

## Tech Stack

| Component | Technology |
|---------|-----------|
| Language | Python 3 |
| ETL | Custom Python Modules |
| Data Handling | Pandas |
| Database | SQLite |
| Logging | Python logging + CSV |
| Architecture | Modular ETL |

---

## Project Structure

├── main.py
├── etl/
│ ├── extract.py
│ ├── transform.py
│ └── load.py
├── config/
│ └── logging_config.py
├── data/
│ ├── raw/
│ ├── processed/
│ └── final/
├── logs/
├── README.md
├── LICENSE
└── .gitignore


---

## How to Run

### 1. Clone the Repository
```bash
git clonehttps://github.com/harrishks436/ETL-Pipeline-for-Public-Data.git
cd ETL-Pipeline-for-Public-Data.git

pip install pandas

python main.py

Output

Cleaned COVID-19 dataset (CSV)
Aggregated continent-level data (CSV)
Final database export (CSV)
Execution logs (text + CSV)
Console summary of top affected countries

Logging & Monitoring

Each run generates a unique execution ID
Logs are saved under logs/
CSV-based logs enable automated analysis
Failure cases also trigger log analysis