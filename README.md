*** Market Sentiment vs Trader Behavior Analysis:
🔹Objective:
1) The objective of this project is to analyze how Bitcoin market sentiment (Fear / Greed regimes) influences trader behavior and performance on Hyperliquid.
The goal is to uncover actionable patterns that can inform smarter trading strategies by examining performance, risk, and behavioral shifts across sentiment regimes.
>Datasets Used:
>Fear_Greed_ndex
1) Columns: date, value, classification
Sentiment categories:
Extreme Fear
Fear
Neutral
Greed
Extreme Greed

🔹Historical Trader Data:
1) Includes trade-level information such as:
Account
Closed PnL
Size USD
Side (Long/Short)
Timestamp IST
Execution details

🔹Data Preparation:
1) Converted timestamps to datetime format
2) Aligned both datasets at daily granularity
3) Merged trade data with daily sentiment classification
>Checked for:
1) Missing values
2) Duplicate records
3) Data consistency

🔹Key Metrics Created:
1) Daily PnL per trader
2) Win rate per trader
3) Average trade size
4) Trade frequency per sentiment regime
5) Long vs Short ratio
6) PnL volatility by sentiment

🔹Key Insights:
1) Sentiment Intensity Impacts Profitability and Risk-Extreme Greed regimes show the highest average PnL and win rate, but also higher volatility and extreme outcomes, indicating a risk-return tradeoff.

2) Performance Dispersion Widens During Extreme Sentiment-High-performing traders consistently generate positive returns, while low-performing traders experience amplified losses during Extreme Fear and Greed regimes.

3) Trader Behavior Shifts Across Regimes-Trading activity, win rates, and performance vary across sentiment regimes, suggesting that market mood influences participation and decision-making.

🔹Tools & Technologies Used:
1) Python
2) Pandas
3) NumPy
4) Matplotlib
5) Seaborn
6) Jupyter Notebook

🔹Potential Extensions:
1) Build predictive model to forecast next-day trader profitability
2) Cluster traders into behavioral archetypes
3) Deploy Streamlit dashboard for interactive exploration

🔹Setup & How to Run
1)Requirements
Make sure the following are installed:
Python 3.9+
Jupyter Notebook (or VS Code)
🔹Required Python libraries:
pandas
NumPy
Matplotlib
Seaborn

🔹 Project Structure:
├── data/
│   ├── fear_greed_index.csv
│   ├── historical_data.csv
├── Sentiment_Analysis.ipynb
├── README.md

🔹 Steps to Run:
1) Clone the repository:
git clone <your-repo-link>
cd <repo-name>

2) Install dependencies:
pip install -r requirements.txt

3) Launch Jupyter Notebook.

4) Open the notebook:
Sentiment_Analysis.ipynb

5) Run all cells sequentially to reproduce analysis and charts.

