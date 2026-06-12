# Intelligent Sales
Live Link: https://project2-intelligent-sales.onrender.com

A Streamlit-based sales intelligence system for forecasting demand, optimizing inventory, and generating business reports.

## Features

- Data upload for CSV and Excel files
- Data preprocessing and storage of raw/clean datasets
- EDA with sales, revenue, product, and correlation charts
- ML model training for monthly demand forecasting
- Sales forecasting with actual vs predicted analysis
- Inventory optimization with reorder points and stockout estimates
- Monthly revenue, yearly revenue, profit, and loss reporting
- Downloadable reports and dashboards

## Run Locally

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Start the app:

```bash
streamlit run app.py
```

## Notes

- The app generates a demo retail dataset on first launch so the dashboard is usable immediately.
- Uploaded files are stored in `data/raw`.
- Cleaned outputs are saved in `data/processed`.
- Forecast and inventory reports are saved in `reports`.
- Trained model artifacts are saved in `models`.
