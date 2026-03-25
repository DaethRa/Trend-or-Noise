# 📈 Trend or Noise? Data Analytics Job Market Analysis (2022-2026)

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-orange.svg)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-47C28B.svg)
![Gemini](https://img.shields.io/badge/Google_Gemini-1.5_Flash-blueviolet.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458.svg)

## 📌 The Problem
The Data Analytics job market is flooded with new tools and buzzwords every month. As a data professional, it's hard to know what to learn next. Is the demand for `dbt` a real paradigm shift, or just a temporary hype? Are companies really looking for AI skills, or is it just noise?

**Goal:** Build an End-to-End data pipeline to scrape, parse, and mathematically prove which data skills are genuine trends and which are statistical noise.

## 🏗️ Architecture & Pipeline

This project is not just a Jupyter Notebook. It's a fully automated, idempotent Data Engineering pipeline.

1. **Data Ingestion:** 
   - Historical backfill using Kaggle datasets (2021-2025).
   - Daily incremental scraping of LinkedIn job postings using **Apify** and **n8n**.
2. **AI Entity Extraction (LLM):** 
   - Raw job descriptions are fed into **Google Gemini 1.5 Flash**. The LLM acts as an NER (Named Entity Recognition) agent, outputting strict JSON with normalized `core_skills`, `rare_skills`, and `experience_level`.
3. **Data Warehouse:** 
   - Data is loaded into **Supabase (PostgreSQL)**. 
   - Designed a normalized 3-table relational schema (`vacancies`, `skills`, `vacancy_skills`) with constraints to prevent duplicate URLs and redundant skill entries.
4. **Data Aggregation & EDA:** 
   - Extracted data into **Pandas** via SQLAlchemy. Cleaned tracking parameters from URLs, handled temporal imbalances via smart sampling, and resolved missing periods using linear interpolation.

## 🔬 Statistical Analysis & Insights

Instead of relying on absolute numbers (which are biased by sample sizes), I used **Cohort Analysis** and **Fold Change multipliers** (comparing Era 1: 2022-2023 with Era 2: 2025-2026).

To prove that a skill's growth wasn't just random luck, I applied a **Chi-Square A/B Test**. Only skills with a `p-value < 0.05` were flagged as true trends.

### 💡 Key Findings: The Rise of the Analytics Engineer
- **The Baseline:** `SQL` and `Python` are not trends; they are the foundation, consistently appearing in 70%+ of postings.
- **The True Trends:** The boundaries between Data Analyst and Data Engineer are blurring. Demand for **Data Pipelines** (96x growth), **Data Quality**, and **Data Governance** saw explosive, statistically significant multipliers. 
- **AI is here:** Skills related to **AI** and **Automation** grew by over 20x, proving they have transitioned from "buzzwords" to actual job requirements.

## 🤖 Machine Learning: Forecasting the Future

**The Prophet vs. Holt Dilemma:**
Initially, I implemented **Facebook Prophet** to forecast skill demand into 2027. However, due to the sparse nature of historical job data (monthly gaps), Prophet overfitted on false seasonality, resulting in a linear approximation with impossible negative confidence intervals.

**The Solution:**
As a data professional, I chose statistical reliability over "blind ML". I ditched Prophet and implemented **Holt’s Linear Trend (Exponential Smoothing with a Damped Trend)** using `statsmodels`. 
This prevented mathematical hallucinations and provided a realistic, S-curve-like business forecast: e.g., the demand for *Data Pipelines* will smoothly plateau around 15% of all analytics vacancies by late 2027.

## 🛠️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/trend-or-noise.git
Install requirements:
code
Bash
pip install -r requirements.txt
Create a .env file in the root directory and add your credentials:
code
Text
GEMINI_API_KEY=your_google_key
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_service_role_key
DB_PASSWORD=your_db_password
Explore the data in main.ipynb.
(Note: An exported n8n_pipeline.json is included in the repo if you want to deploy the scraping architecture yourself).
