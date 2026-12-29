<<<<<<< HEAD
# Retail Sales Data Analysis

## Project summary
Analyze 5,000 retail transaction rows (2024-01-01 to 2025-12-30) to understand sales, profit, products, regions, channels and customer segments.

## Key results
- Revenue: ₹63,211,116.65
- Profit: ₹17,155,238.73
- Orders: 2,756
- Customers: 1,454
- Units sold: 9,501
- Average order value: ₹22,935.82
- Profit margin: 27.14%

## Project structure
- `data/`: source and cleaned CSV datasets
- `src/`: reproducible Python analysis
- `sql/`: SQLite-compatible business queries
- `powerbi/`: DAX measures and dashboard build guide
- `dashboard/`: Excel dashboard workbook
- `reports/`: final report
- `presentation/`: six-slide presentation

## Run locally
```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python src/retail_analysis.py
```

## Important Power BI note
The package includes a Power BI-ready CSV, DAX measures and dashboard instructions. A native `.pbix` must be created and saved from Power BI Desktop; it is not included because no existing PBIX was supplied.

## Suggested GitHub upload
Review all files, then:
```bash
git init
git add .
git commit -m "Finalize Retail Sales Analysis project"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```
=======
# Retail_Analysis_Project
Retail Sales Data Analytics Project using Python, Pandas, SQL and Visualization.
>>>>>>> 496986b7d1177b915a2ce6de8f9e8ed4fdb17fe7
