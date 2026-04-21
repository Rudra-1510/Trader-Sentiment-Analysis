# Trader Performance vs Market Sentiment Analysis

## Objective
The objective of this project is to analyze the relationship between Bitcoin market sentiment (Fear vs Greed) and trader performance using Hyperliquid historical trading data.

We aim to understand how trader behavior changes under different market sentiment conditions and how these insights can help create better trading strategies.

---

## Datasets Used

### 1. Bitcoin Market Sentiment Dataset
Contains daily sentiment classification:
- Fear
- Greed

Columns:
- Date
- Classification

---

### 2. Historical Trader Data (Hyperliquid)
Contains trader activity details such as:
- Account (Trader ID)
- Coin traded
- Execution price
- Trade size (USD)
- Direction (Long/Short)
- Timestamp
- Closed Profit and Loss (Closed PnL)
- Trading Fee

---

## Methodology

### Step 1 — Data Cleaning
- Loaded both datasets using pandas
- Checked missing values and duplicates
- Converted timestamp into date format
- Standardized column names

### Step 2 — Data Merging
- Merged trader dataset with sentiment dataset using Date column
- Ensured proper alignment of daily trading activity with market sentiment

### Step 3 — Feature Engineering
Created key metrics:

1. Daily PnL per trader
2. Win Rate (percentage of profitable trades)
3. Average trade size
4. Number of trades per day
5. Long vs Short ratio
6. Trader segments based on:
   - High trade size vs Low trade size traders
   - Frequent vs Infrequent traders

---

## Analysis Performed

We analyzed how market sentiment (Fear vs Greed) affects:

- Trader profitability
- Trading frequency
- Risk-taking behaviour
- Trade direction bias (Long vs Short)
- Trader performance segments

Visualizations were created using matplotlib and seaborn.

---

## Key Insights

### Insight 1 — Sentiment impacts profitability
Average profit (Closed PnL) differs between Fear and Greed days, indicating that market sentiment influences trading performance.

### Insight 2 — Traders are more active during Greed sentiment
Number of trades increases during Greed sentiment days, suggesting higher confidence and participation in bullish market conditions.

### Insight 3 — Risk-taking behaviour increases during Greed
Trade sizes (Size USD) are generally higher during Greed sentiment, showing traders are willing to take more risk when market outlook is positive.

### Insight 4 — Behaviour differences across trader segments
High trade size traders show larger variation in PnL compared to low trade size traders, indicating higher risk and reward potential.

---

## Strategy Recommendations

### Strategy 1 — Risk Control during Fear sentiment
During Fear market conditions:
- Traders should reduce trade size
- Avoid high leverage positions
- Focus on capital preservation strategies

### Strategy 2 — Opportunity Maximization during Greed sentiment
During Greed market conditions:
- Experienced traders may increase trade frequency
- Moderate increase in position size may improve returns
- Trend-following strategies may perform better

---

## Project Structure

Trader-Sentiment-Analysis
│
├── data
│ ├── fear_greed_index.csv
│ └── historical_data.csv
│
├── notebooks
│ └── analysis.ipynb
│
├── outputs
│ ├── pnl_vs_sentiment.png
│ ├── trade_frequency.png
│ ├── leverage_distribution.png
│ └── long_short_ratio.png
│
├── README.md
└── requirements.txt


---

## How to Run the Project

### Step 1 — Install dependencies


### Step 2 — Open notebook

Open:
notebooks/analysis.ipynb


### Step 3 — Run all cells

The notebook will:
- clean the data
- merge datasets
- perform analysis
- generate charts in outputs folder

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Conclusion

This project demonstrates how market sentiment plays an important role in trader decision-making and performance. Understanding these behavioural patterns can help traders design more effective strategies and manage risk better.