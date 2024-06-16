# 📊 Trader Behavior & Market Sentiment Analysis

## Overview

This project explores how trader performance aligns with Bitcoin market sentiment (Fear & Greed Index).  
We merge historical trader data with daily sentiment scores, analyze, visualize, and extract insights.

## Steps

- Import libraries
- Load & inspect datasets
- Convert dates to datetime for merging
- Aggregate trader stats daily
- Merge with sentiment data
- Visualize average PnL by sentiment and trends over time
- Compute correlations
- Save merged dataset

## Key Insights

- Highest average closed PnL is on **Neutral** and **Extreme Greed** days; lowest on **Fear** days.
- Daily closed PnL sum is highly volatile, especially in recent months.
- Weak or slightly negative correlation between sentiment value and trader metrics (PnL, trade count, fees).
- Strong positive correlation among trade count, fees, and size USD.

## 📂 Files

- `trader_behavior_sentiment_analysis.ipynb` – full notebook
- `merged_trader_sentiment.csv` – merged dataset

## ✅ Data sources

- [Historical Trader Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)
- [Fear & Greed Index](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)

## 🛠 Setup Instructions

```bash
# Clone the repo
git clone https://github.com/parveenxkashyap/trader-behavior-sentiment-analysis.git
cd trader-behavior-sentiment-analysis

# Create and activate virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook.ipynb
```
