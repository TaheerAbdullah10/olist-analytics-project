# Olist end-to-end analytics project

Individual project for Introduction to Data Science (Assignment 3 + 4).
Author: Taheer Abdullah. Specialization track: ML / DL.

**Business question:** do late deliveries cause bad reviews, and can a late delivery be predicted before it happens?

**Short answer:** 6.77% of delivered orders arrive late. Late orders average 2.27 stars against 4.29 on time (gap 2.02, p < 0.001). A logistic regression using only information known at checkout puts 23% of late orders in its riskiest 10% (ROC-AUC 0.705 on a time-based test).

## Dataset
Brazilian E-Commerce Public Dataset by Olist (Kaggle: `olistbr/brazilian-ecommerce`). The 9 CSV files are loaded into a Fabric Lakehouse. The data is not stored in this repo.

## Environment
- Microsoft Fabric workspace `olist_project_10`, Lakehouse `olist_lakehouse_10`
- Power BI Direct Lake semantic model `olist_model`, report `olist_report`
- Python packages: see `requirements.txt` (PySpark and Delta Lake come with the Fabric runtime)

## Notebooks (run in this order)
| Notebook | What it does |
| --- | --- |
| `01_bronze_load` | Loads the 9 CSVs into Bronze Delta tables |
| `02_silver_clean` | Cleans the data and runs 8 PASS/FAIL quality checks |
| `03_gold_model` | Builds the Gold star schema (dim_customer, dim_seller, dim_product, dim_date, fact_orders, fact_order_items) |
| `04_gold_keys` | Adds integer surrogate keys |
| `05_gold_slim` | Drops the long string ID columns and runs OPTIMIZE VORDER |
| `06_stats_test` | Welch t-test, Cohen's d, Mann-Whitney U with Cliff's delta, Spearman |
| `07_ml_features` | Builds `ml_features` with a leakage audit (features known at purchase only) |
| `08_ml_train` | Baseline, LightGBM, neural net, SHAP, MLflow tracking (experiment `olist_late_delivery`) |

The Fabric pipeline `pl_olist_medallion` runs notebooks 01 to 05 in order.

## Key results
- **Optimization:** model size 47.14 MiB to 14.43 MiB (69% smaller). Heaviest test query 50 ms to 33 ms (cold cache). Best Practice Analyzer 164 to 140 flagged objects.
- **Model (time-based split, test set):** logistic regression ROC-AUC 0.705, PR-AUC 0.083, top-10% capture 0.233. LightGBM 0.632, neural net 0.600.
- **Row-level security:** 5 region roles on `dim_customer[region]`.

## Known limitations
- The review gap is an association, not proof of cause.
- Quality checks are written in plain PySpark, not Great Expectations.
- 11 floating-point columns could be converted to decimals.
- Test-as-role is not supported for this Direct Lake model, so row-level security was validated with a DAX query.

## AI use
Claude (Anthropic) was the only AI tool used. See the AI-use log submitted with the project.
