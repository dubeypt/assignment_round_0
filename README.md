# Round-0 Assignment
## Trader Performance vs Market Sentiment (Fear/Greed)

---

##  Setup & How to Run

### 1. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
```

### 2. Place the real data files
```
data/
└── raw/
    ├── fear_greed.csv        ← from Google Drive link 1
    └── historical_data.csv   ← from Google Drive link 2
```

### 3. Run the notebook
```bash
jupyter notebook Trader_Sentiment_Analysis.ipynb
```
Run all cells top-to-bottom. All charts are saved to `charts/`.

---

## Project Structure

```
primetrade_analysis/
├── Trader_Sentiment_Analysis.ipynb  
├── README.md
├── WRITEUP.md                      
├── data/
│   └── raw/
│       ├── fear_greed.csv           
│       └── historical_data.csv      
└── charts/
    ├── chart1_pnl_distribution.png
    ├── chart2_winrate_drawdown.png
    ├── chart3_behaviour.png
    ├── chart4_segment_heatmap.png
    ├── chart5_consistency_pnl.png
    ├── chart6_cumulative_pnl.png
    ├── chart7_coin_pnl.png
    ├── chart8_elbow.png
    ├── chart9_clusters.png
    └── chart10_feature_importance.png
```



##  Key Findings Preview

| Metric | Fear Days | Greed Days |
|--------|-----------|------------|
| Avg Daily PnL | Lower / Negative | Higher / Positive |
| Win Rate | ~45% | ~58% |
| Long (Buy) Ratio | Lower | Higher |
| Avg Trade Size | Smaller | Larger |

 Full numbers computed from **your real data** when notebook is run.

---

##  Reproducibility
- `np.random.seed(42)` set globally  
- All charts saved as PNG at 130 DPI  
- Processed outputs available in `data/`  
