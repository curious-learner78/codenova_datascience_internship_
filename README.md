# CodeNova Virtual Internship — Data Science (Month 1)

End-to-end data cleaning, statistical hypothesis testing, interactive storytelling, and stakeholder predictive modeling workflow using the Kaggle **Retail Store Sales: Dirty for Data Cleaning** dataset (`retail_store_sales.csv`, 12,575 rows × 11 raw columns).

## Repository Structure
- `README.md` — Project overview, audit metrics, statistical takeaways, story link, and predictive summary
- `task1_cleaning/task1_cleaning.py` — Data audit, cleaning, math reconciliation, and export script
- `task1_cleaning/cleaning_summary.json` — Before/after counts and cleaning decision logs
- `task1_cleaning/cleaned_data.csv` — Cleaned dataset (12,575 rows × 13 columns)
- `task2_hypothesis/task2_hypothesis_test.py` — Welch's t-test, Mann-Whitney U, and Chi-square script
- `task2_hypothesis/hypothesis_results.json` — Exported hypothesis testing results
- `task3_story/build_story.py` — Interactive Plotly story generator script
- `task3_story/retail_data_story.html` — Standalone interactive story with Location & Discount filters
- `task4_predictive_report/predict_spend.py` — Random Forest baseline training & evaluation script
- `task4_predictive_report/metrics.json` — Exported MAE, RMSE, R², and feature list
- `task4_predictive_report/stakeholder_report.md` — Executive summary, implications, and recommendations

## Task 1: Data Cleaning Case Study
| Metric | Before | After |
| :--- | :---: | :---: |
| Rows | 12,575 | 12,575 |
| Columns | 11 | 13 |
| Exact Duplicates | 0 | 0 |
| Missing Cells | 7,229 | 0 |

- **Missing cells before cleaning:** `Discount Applied` (4,199), `Item` (1,213), `Price Per Unit` (609), `Quantity` (604), `Total Spent` (604).
- **Key decisions:** Standardized column names, trimmed sentinel strings (`None`, `NA`, blanks), parsed numeric/date types, logged `price_per_unit` recoveries (609), added `flag_math_mismatch` and `flag_non_positive` audit columns, and applied median/category fallbacks so zero missing cells remained.

## Task 2: Statistical Analysis & Hypothesis Testing
1. **Spending by Location ($H_0$: equal mean `total_spent` for In-Store vs. Online)**
   - **Tests:** Welch's two-sample t-test and Mann-Whitney U test.
   - **Results:** In-Store (`n=6,221`, mean `127.82`, median `108.50`) vs. Online (`n=6,354`, mean `129.44`, median `108.50`); Welch `t = -0.978`, `p = 0.328`, Cohen's `d = -0.017`; Mann-Whitney `U = 19,529,430`, `p = 0.249`.
   - **Takeaway:** Fail to reject $H_0$ — no statistically significant difference in spending between store channels.

2. **Discount Independence ($H_0$: `discount_applied` is independent of `location`)**
   - **Test:** Chi-square test of independence (`dof = 2`, min expected count `2,056.5`).
   - **Results:** `chi2 = 0.616`, `p = 0.735`.
   - **Takeaway:** Fail to reject $H_0$ — discount usage does not show a statistically significant association with location.

## Task 3: Interactive Data Story (Optional — Letter of Recognition)
- **Deliverables:** `task3_story/build_story.py` and `task3_story/retail_data_story.html`.
- **Controls & Narrative:** Interactive **Location** buttons (`All`, `In-Store`, `Online`) and **Discount** dropdown filter paired with a guided narrative on channel parity and discount usage.
- **Live URL (if GitHub Pages enabled):** `https://<your-username>.github.io/<repo-name>/task3_story/retail_data_story.html`

## Task 4: Predictive Report for a Stakeholder (Optional — Letter of Recognition)
- **Deliverables:** `task4_predictive_report/predict_spend.py`, `task4_predictive_report/metrics.json`, and `task4_predictive_report/stakeholder_report.md`.
- **Summary:** Random Forest baseline predicting `total_spent` with logged MAE, RMSE, and R², plus business implications and recommendations (replace `<MAE>`, `<RMSE>`, and `<R²>` with your run's values from `metrics.json` once executed).
