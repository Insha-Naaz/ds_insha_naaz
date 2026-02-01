# Trader Behavior Insights in Web3 Trading

## Project Overview
This project analyzes the relationship between trader behavior — profitability, leverage, and trade volume — and Bitcoin market sentiment (Fear, Greed, Extreme Fear, Extreme Greed). By merging historical trader data with the Crypto Fear & Greed Index, the analysis uncovers sentiment-driven trading patterns that can support smarter, data-driven trading strategies in Web3 markets.

---

## Datasets Used
- **Historical Trader Data (Hyperliquid)**  
  Contains trader-level transactions including execution price, trade size, side, PnL, leverage, and timestamps.

- **Bitcoin Market Sentiment Data (Fear & Greed Index)**  
  Daily sentiment classification indicating overall market psychology.

Both datasets are merged into a single file:

---

## Folder Structure
Volume serial number is 32EA-CE9F
C:.
│   ds_report.pdf
│   notebook_1.ipynb
│   notebook_2.ipynb
│   README.md
│   
├───csv_files
│       processed_data.csv
│       
└───outputs
        sentiment_pnl.png
        
---

## Google Colab Notebook
All analysis was performed in Google Colab.

🔗 **Colab Link (View Access):**  
👉 https://colab.research.google.com/drive/1nuAuW7aOyP7UtU-uYeN8rHZ7MHxp1Gwl?usp=sharing


## How to Reproduce
1. Open `notebook_1.ipynb` in Google Colab.
2. Ensure the dataset files are available.
3. Run all cells to reproduce data cleaning, EDA, visualizations, and saved outputs.

---

## Dependencies
- pandas
- numpy
- matplotlib
- seaborn
- os
## Submission Notes
- All analysis performed in Google Colab
- Notebook included with executed outputs
- Plots saved under outputs/
- Final report provided as ds_report.pdf

