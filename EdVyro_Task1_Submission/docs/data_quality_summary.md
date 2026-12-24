# AirLoop Broadband — Data Quality Summary

**Project:** EdVyro Data Analytics Task 1  
**Dataset:** Synthetic AirLoop Broadband customer export  

## Objective
Audit the supplied customer export, apply documented cleaning rules, validate the resulting file, and identify initial descriptive patterns.

## Dataset profile
- Raw dataset: **3,063 rows × 19 columns**.
- Exact duplicate rows removed: **45**.
- Additional repeated-customer-ID rows removed by keeping the latest `last_updated`: **18**.
- Clean dataset: **3,000 rows × 19 columns**, with **3,000 unique customer IDs**.
- Raw blanks include payment method (**98**) and age band (**120**); missing values were not imputed.

## Cleaning decisions
1. Removed exact duplicate rows.
2. Kept the latest `last_updated` row for each repeated customer ID, following the project-pack instruction.
3. Standardized recognized city aliases and contract labels.
4. Normalized churn indicators to `Yes` / `No`.
5. Converted rupee/currency strings to numeric charge values.
6. Set values outside hard-validity ranges to blank; did not replace them with guessed values.
7. Parsed dates day-first and exported valid dates as `YYYY-MM-DD`.
8. Cleared churn date and churn reason for customers marked `No`.
9. Preserved genuine missing values. IQR outliers are listed for review and were not automatically deleted.

## Initial findings
- Customers marked churned: **864** of **3,000**; churn rate **28.8%**.
- Mean monthly charge: **₹797.06**.
- Median tenure: **11.0 months**.
- Churn rate by contract: month-to-month **37.42%**, one year **20.92%**, two year **13.98%**.
- Most common recorded churn reason: **Price**.

## Interpretation and limitations
Month-to-month customers show a higher observed churn rate than customers on longer contracts in this sample. Price is the most common recorded reason among churned customers. These are descriptive associations, not causal conclusions. The dataset is synthetic and should be treated as practice material rather than real company evidence.

## Validation
The supplied EdVyro `check_clean.py` script was run against `data/processed/airloop_customers_clean.csv`. **All 15 validation rules passed.** Full console output is in `reports/validation_results.txt`.

## Files
- `data/raw/airloop_customers_raw.csv` — original supplied data.
- `data/processed/airloop_customers_clean.csv` — cleaned data.
- `notebooks/01_data_quality_analysis.ipynb` — complete reproducible workflow.
- `docs/data_dictionary.xlsx` — supplied dictionary with observed issues and cleaning rules filled in.
- `docs/cleaning_log.csv` and `docs/cleaning_log.xlsx` — cleaning decisions and counts.
- `reports/charts/` — EDA charts.
- `reports/outlier_review.csv` — IQR review flags.
