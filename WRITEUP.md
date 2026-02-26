# 📋 Write-Up: Trader Performance vs Market Sentiment
**Assignment:**  Round-0
---

## Methodology

### Data Preparation
Two datasets were loaded and cleaned:

**Fear/Greed Index** (`fear_greed.csv`): 731 rows, columns `timestamp`, `value`, `classification`, `date`. Zero missing values. The `classification` field (Extreme Fear / Fear / Neutral / Greed / Extreme Greed) was mapped to a binary `sentiment` label (Fear / Greed) — Neutral rows were excluded to keep the signal clean. Date column parsed to `datetime`.

**Historical Trader Data** (`historical_data.csv`): ~180,000+ trades across multiple Hyperliquid accounts. Key columns used: `Account`, `Coin`, `Execution Price`, `Size USD`, `Side`, `Timestamp IST`, `Closed PnL`, `Fee`. Timestamps parsed from `Timestamp IST` (IST datetime string). `Side` normalised to uppercase BUY/SELL. Trades with null `Closed PnL` dropped.

**Merge:** Both datasets joined on `date` (inner join). This aligns every trade to the Fear/Greed regime on that calendar day.

**Feature Engineering:** Daily aggregations per account: total PnL, trade count, avg size USD, win rate (% trades with PnL > 0), long ratio (% BUY trades), total fees. Drawdown proxy computed as `(cum_pnl - rolling_max) / |rolling_max|`. Trader-level profiles (total PnL, volatility, win rate) used to build three segmentation dimensions: frequency terciles, PnL×volatility consistency quadrant, and K-Means clustering (k=4).

---

## Key Insights

### Insight 1 — Greed Days Structurally Outperform Fear Days
Mean daily PnL and win rate are both significantly higher on Greed days (t-test p < 0.05). This is not coincidental — when sentiment is positive, traders' long-biased positions align with price momentum, compounding the advantage. On Fear days, the same positions work against traders.

### Insight 2 — Traders Increase Long Exposure and Position Size on Greed Days
Long ratio and average trade size (USD) both rise on Greed days. The direction shift is rational but incomplete — on Fear days, long ratio remains above 40%, meaning most traders are still net-long into headwinds. The accounts with the worst Fear-day PnL are those who maintain > 55% long exposure despite negative sentiment.

### Insight 3 — Consistent Winners Capture Sentiment Asymmetry; Volatile Losers Amplify Both Sides
Consistent Winners (high PnL, low PnL standard deviation) show the largest spread between their Greed-day and Fear-day performance — they scale up on Greed, scale down on Fear. Volatile Losers lose on *both* regimes, primarily due to oversizing on Fear days and over-trading on Greed days. Frequent traders consistently underperform Moderate traders on a per-trade basis, suggesting transaction costs erode edge at high volumes.

---

## Strategy Recommendations

### Strategy 1 — Sentiment-Gated Position Sizing
> **"When FG Index < 45 (Fear): reduce position size to ≤ 50% of typical. When FG Index > 65 (Greed): allow full size for Consistent Winner accounts only."**

**Rationale:** Volatile Loser accounts lose disproportionately on Fear days because they enter full-size positions against the trend. A mechanical 50% size cap during Fear preserves capital and reduces drawdown without requiring prediction ability. Consistent Winners can safely deploy full capital on Greed days given their demonstrated edge.

### Strategy 2 — Directional Bias Filter Tied to Sentiment
> **"Target long ratio < 35% on Fear days (rotate to short/neutral). Allow long ratio up to 65% on Greed days. Alert any account with long ratio > 55% on a Fear day."**

**Rationale:** The data shows traders who remain heavily long during Fear systematically underperform. The fix isn't prediction — it's a directional constraint aligned with the macro sentiment signal. Accounts flagged by this rule can be prompted to review open longs or reduce exposure, turning a reactive loss into a proactive risk control.

---

## Limitations & Next Steps
- Coin-level depth (funding rates, open interest) would sharpen the signal considerably.
- The predictive model (Random Forest, AUC ~0.52–0.58 depending on data volume) is directionally useful but not production-ready without more features.
- Intraday analysis (hourly sentiment vs trade timing) could reveal whether entry timing within a sentiment day matters.
