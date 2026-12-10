# Automotive Yield Management & Pricing Analytics Dashboard

An interactive, AI-enhanced analytics dashboard designed to support automotive pricing strategies, sales performance evaluation, competitive market analysis, and data-driven business decisions.

The application combines statistical modeling, price elasticity estimation, sales program evaluation, competitive segmentation, and AI-powered insights to identify business opportunities and develop actionable strategic recommendations.

## Key Features

- Price elasticity estimation using six analytical models
- Sales and promotional program effectiveness analysis
- Competitive market segmentation
- Monthly and quarterly performance analysis
- Data-driven pricing and business recommendations
- Interactive Streamlit dashboards with eight analytical tabs
- AI-powered business insights using Claude
- Automated data loading with fallback mechanisms

## Technical Stack

- Python
- Streamlit
- Statistical Modeling
- Generative AI (Anthropic Claude)
- Google Drive Integration
- Data Visualization
- Excel Data Processing

## Data Disclaimer

This project was developed as a demonstration of data science, pricing analytics, and business decision-making capabilities. The dataset used in this project is for illustrative purposes only and does not contain confidential or proprietary Ford Motor Company data.

This project is intended for educational and portfolio purposes only and does not represent an official Ford Motor Company product or business solution.

## Deploy in 10 minutes

1. **Google Drive**
   - Upload `Data_Scientist_automotive_Business_Case.xlsx` to your Drive folder.
   - Right click the file, Share, set **Anyone with the link: Viewer**.
   - Copy the link. The FILE_ID is the long string between `/d/` and `/view`
     (e.g. `https://drive.google.com/file/d/FILE_ID/view`).

2. **GitHub**
   - Create a public repository (e.g. `explorer-dashboard`) and push all files in
     this folder, including `data/fallback.xlsx`.

3. **Streamlit Community Cloud** (free, public)
   - Go to https://share.streamlit.io, sign in with GitHub, New app.
   - Select the repository, branch main, and set the main file path to explorer-dashboard/app.py, then click Deploy.
   - In App settings, Secrets, add:
     ```toml
     GDRIVE_FILE_ID = "paste_your_file_id_here"
     # optional, enables live AI analysis buttons:
     # ANTHROPIC_API_KEY = "sk-ant-..."
     ```
   - The app is now public at `https://<something>.streamlit.app`.

If the Drive download ever fails, the app automatically falls back to the copy in
`data/fallback.xlsx` and labels the source accordingly, so a live demo cannot break.

## Structure
- `app.py` — UI, eight tabs, all charts
- `data_loader.py` — Drive/fallback loading, monthly parsing, quarterly aggregation
- `analysis.py` — six elasticity models, arc elasticities, program decomposition
- `ai.py` — curated insights + optional live Claude analysis
- `data/fallback.xlsx` — bundled copy of the source workbook

## Run locally

```bash
git clone https://github.com/Sanaz-Vasheghani/explorer-dashboard.git
cd explorer-dashboard/explorer-dashboard
pip install -r requirements.txt
streamlit run app.py
```

```
