# 📊 Trader Behaviour vs Market Sentiment Analysis  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)  
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange)  
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow)  
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)  
![Seaborn](https://img.shields.io/badge/Seaborn-EDA-green)  
![License](https://img.shields.io/badge/License-MIT-lightgrey)  

---

## 📌 Overview  
This project analyzes the relationship between **trader behaviour** and the **Bitcoin Fear & Greed Index** to understand how market sentiment influences trading performance.  

It combines historical trading data with daily sentiment classifications to identify patterns in profitability, trade sizes, buy/sell decisions, and overall risk-taking under different market conditions.  

---

## 📂 Repository Structure  
```bash
├── Task.ipynb                               # Jupyter Notebook with full analysis  
├── historical_data.csv                      # Raw trading dataset  
├── fear_greed_index.csv                     # Raw sentiment dataset  
├── merged_data.csv                          # Cleaned + merged dataset  
└── Trader_Behavior_vs_Market_Sentiment_Report.pdf   # Final report (summary & findings)
```

---

## 🗂️ Data Description  

### 1. Historical Trading Data  
Includes:  
- Execution price  
- Trade size  
- Side (Buy/Sell)  
- Closed PnL  
- Timestamps  

### 2. Fear & Greed Index  
Provides daily sentiment classification:  
- Extreme Fear 😨  
- Fear 😟  
- Neutral 😐  
- Greed 😃  
- Extreme Greed 🤩  

### 3. Merged Dataset  
- Combines both datasets on **trade date** for aligned analysis  

---

## 🔎 Workflow  

1. **Data Cleaning & Preparation**  
   - Converted timestamps to datetime format  
   - Removed missing and duplicate values  
   - Merged datasets by trade date  

2. **Exploratory Data Analysis (EDA)**  
   - Analyzed profitability trends under different sentiments  
   - Trade size distributions  
   - Buy vs Sell behaviours  
   - Risk-taking patterns across Greed vs Fear days  

3. **Visualizations**  
   - 📈 Line plots: cumulative PnL trends by sentiment  
   - 📊 Boxplots: profit distributions under different sentiments  
   - 📉 Barplots: average trade sizes per sentiment  
   - ⚡ Scatterplots: trade size vs PnL  

---

## 📈 Key Findings  

1. **Profitability**: Highest during Extreme Greed days, lowest during Neutral days.  
2. **Risk-Taking**: Greed days saw more aggressive strategies, while Fear days had more defensive trading.  
3. **Trade Volumes**: Fear days had the highest number of trades; Extreme Greed days had the smallest average trade size.  
4. **Buy vs Sell**: Buy trades dominated Greed days; Fear days showed a balanced mix of Buy and Sell.  
5. **Psychological Impact**: Strong correlation between sentiment shifts and trading performance.  

---

## 🛠️ Tools & Technologies  
- **Python**: pandas, numpy, matplotlib, seaborn  
- **Jupyter Notebook**  
- **CSV Datasets** (historical + sentiment + merged)  
- **PDF Report** (insights & findings)  

---

## 📑 Report  
The detailed report with insights and visualizations is available here:  
👉 **[Trader_Behavior_vs_Market_Sentiment_Report.pdf](./Trader_Behavior_vs_Market_Sentiment_Report.pdf)**  

---
## 👨‍💻 Author  
- Ajay Kumar  
- NIT Durgapur | Mechanical Engineering | Data Enthusiast  
- 📧 ajaykmr7150@gmail.com
- 🔗 [LinkedIn](www.linkedin.com/in/ajay-kumar-a2526b257) | [GitHub](https://github.com/ajay7150)

---

## 📜 License  
Distributed under the MIT License. See `LICENSE` for details.  

---

✨ *This project demonstrates how trader psychology interacts with market sentiment, providing valuable insights into behavioural finance.*  
