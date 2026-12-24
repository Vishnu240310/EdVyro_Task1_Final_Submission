# EdVyro Data Analytics Task 1 — Data Quality and Exploratory Analysis

This project audits and cleans the fictional AirLoop Broadband customer churn dataset supplied in the EdVyro task pack.

## Project structure
```text
EdVyro_Task1_Submission/
├── data/
│   ├── raw/airloop_customers_raw.csv
│   └── processed/airloop_customers_clean.csv
├── notebooks/01_data_quality_analysis.ipynb
├── scripts/check_clean.py
├── docs/
│   ├── data_dictionary.xlsx
│   ├── cleaning_log.csv
│   ├── cleaning_log.xlsx
│   └── data_quality_summary.md
└── reports/
    ├── analysis_summary.json
    ├── raw_data_profile.csv
    ├── outlier_review.csv
    ├── validation_results.txt
    └── charts/
```

## Quick start
1. Install Python 3.10+ and the packages below.
2. Open `notebooks/01_data_quality_analysis.ipynb` in Jupyter Notebook, JupyterLab or Google Colab.
3. Run all cells from top to bottom. The notebook reads the raw CSV using the relative project path and recreates the cleaned CSV, validation output, summary and charts.

```bash
pip install pandas numpy matplotlib python-dateutil openpyxl jupyter
```

## Validate the cleaned file
Run from the project root:
```bash
python scripts/check_clean.py data/processed/airloop_customers_clean.csv
```

The expected final line is `All rules pass.`.

## Key results
- Raw records: 3,063
- Clean unique customers: 3,000
- Churn rate: 28.80%
- Most common recorded churn reason: Price

See `docs/data_quality_summary.md` for methods, assumptions, findings and limitations.

## Important note
This is synthetic practice data. Observed relationships are descriptive and do not establish causation. Missing values were not fabricated.
