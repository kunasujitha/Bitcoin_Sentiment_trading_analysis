# Bitcoin Market Sentiment vs Trader Performance

## Objective
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) affects trader performance using historical trading data from Hyperliquid.

The goal is to understand:
- Do traders perform better during fear or greed?
- Are long (BUY) or short (SELL) trades more profitable under different market sentiments?

---

## Datasets Used
1. **Bitcoin Fear & Greed Index**
   - Columns: Date, Classification (Fear, Greed, etc.), Value

2. **Historical Trader Data (Hyperliquid)**
   - Includes execution price, trade size, side (BUY/SELL), closed PnL, timestamp, etc.

---

## Methodology
- Data cleaning and preprocessing
- Filtering BTC trades
- Removing zero and missing PnL values
- Merging sentiment data with trade data by date
- Exploratory Data Analysis (EDA)
- Performance comparison using:
  - Mean PnL
  - Median PnL
  - Win Rate
  - Risk (standard deviation)
- Long vs Short performance analysis under different sentiments

---

## Key Findings
- Traders are **more profitable and consistent during fear-driven markets**
- **Short (SELL) trades perform better during Fear**
- **Long (BUY) trades perform better during Greed**
- Greed-driven markets show **higher volatility and risk**
- Neutral markets are relatively stable but less profitable

---

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook / Google Colab



▶️ How to Run the Notebook
Run on Google Colab 
1.Open the notebook file
Bitcoin_sentiment_trading_analysis.ipynb
2.Click “Open in Colab” (or upload the notebook to Colab)
3.Run all cells from top to bottom

