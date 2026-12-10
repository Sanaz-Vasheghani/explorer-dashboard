# Automotive Yield Management & Pricing Analytics Dashboard
[![Live Dashboard](https://img.shields.io/badge/Streamlit-Live%20Dashboard-FF4B4B?logo=streamlit&logoColor=white)](https://sanaz-vasheghani-explorer-dashboard.streamlit.app/)

An interactive, AI-enhanced Streamlit dashboard designed to support automotive pricing strategies, sales performance evaluation, competitive market analysis, and data-driven business decisions.

## Business Objectives

- Evaluate pricing strategies and estimate price elasticity.
- Analyze sales and promotional program performance.
- Identify competitive market opportunities.
- Develop actionable recommendations for future pricing and sales strategies.

## Key Features

- Price elasticity estimation using six analytical models
- Evaluation of two 2025 sales programs
- Competitive market segmentation
- Monthly and quarterly performance analysis
- Data-driven recommendations for 2026
- Interactive dashboards with eight analytical tabs
- Optional AI-powered insights using Anthropic Claude
- Automated data loading with a fallback mechanism

## Technical Stack

- Python
- Streamlit
- Statistical Modeling
- Pricing and Sales Analytics
- Generative AI (Anthropic Claude)
- Google Drive Integration
- Excel Data Processing
- Data Visualization

## Data Disclaimer

This project was developed for educational and portfolio purposes to demonstrate data science, pricing analytics, and business decision-making capabilities.

The dataset is intended for illustrative purposes only. This independent portfolio project does not represent an official Ford Motor Company product or business solution.

## Project Structure

All application files are located in the `explorer-dashboard/` directory.

- `app.py` — Interactive UI, eight analytical tabs, and charts
- `data_loader.py` — Data loading, monthly parsing, and quarterly aggregation
- `analysis.py` — Elasticity models and sales program decomposition
- `ai.py` — Curated insights and optional Claude AI analysis
- `data/fallback.xlsx` — Local fallback dataset
- `requirements.txt` — Python dependencies
- `smoke_test.py` — Application testing

## Cloud Deployment

1. Open Streamlit Community Cloud:
   https://share.streamlit.io
2. Sign in with GitHub and create a new app.
3. Select:
   - Repository: Sanaz-Vasheghani/explorer-dashboard
   - Branch: main
   - Main file: explorer-dashboard/app.py
4. Configure application secrets if needed:

   ```toml
   GDRIVE_FILE_ID = "your_authorized_file_id"
   # Optional AI integration:
   # ANTHROPIC_API_KEY = "your_api_key"
   ```

5. Click Deploy.

The application includes a local data fallback mechanism if Google Drive data loading fails.

## Run Locally

```bash
git clone https://github.com/Sanaz-Vasheghani/explorer-dashboard.git
cd explorer-dashboard/explorer-dashboard
pip install -r requirements.txt
streamlit run app.py
```

## Author

Sanaz Vasheghani

Data Scientist | Business Analytics | Machine Learning & AI

GitHub: https://github.com/Sanaz-Vasheghani


```
