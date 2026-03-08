# Analysis Write-Up
## Trader Performance vs Market Sentiment — Primetrade.ai

---

## Methodology

**Datasets:** Bitcoin Fear/Greed Index (daily, 2018–present) merged with Hyperliquid trader execution data (~480 days of overlap, 2023–2025).

**Preparation:** Timestamps in `Timestamp IST` were parsed with `dayfirst=True`. Leverage was extracted from the `Account` field (`0xabc@10` → 10x). PnL was adjusted for fees (`net_pnl = Closed PnL − |Fee|`). Direction was mapped to a binary `is_long` flag. The five-class sentiment was binned into Fear / Neutral / Greed for statistical power.

**Alignment:** Inner join on date produced a merged dataset covering April 2023 – May 2025. Daily aggregates (PnL, win rate, trade count, long ratio, active accounts) were computed alongside per-trader summaries used for segmentation and clustering.

**Analysis approach:** Distributional comparison (box plots) across sentiment regimes; behavioural metric comparison; win-rate heatmap by coin; time-series overlay of sentiment vs rolling metrics; K-Means clustering (k=4) on trader behavioural features; Random Forest classifier for next-day profitability prediction.

---

## Insights

**Insight 1 — Fear days generate higher median PnL than Greed days.**
Median daily closed PnL on Fear days (~$1,877) exceeds Greed days (~$1,009). This is counter-intuitive but consistent: Fear creates larger intraday price dislocations that produce asymmetric payoffs for directional traders.

**Insight 2 — Win rates are below 50% across all sentiment regimes (33–42%).**
This is not a data quality issue — it is a structural characteristic. These traders run a momentum/swing book: they lose small frequently, and win large rarely. Profitability is driven by the magnitude of wins, not their frequency. This means risk-reward ratio, not win rate, is the correct performance metric for this cohort.

**Insight 3 — Traders are predominantly short-biased and act as contrarians.**
Long ratios are 5–14% across all regimes, peaking on Fear days (14.3%) and falling on Greed days (5.1%). Traders go *more long* when the market is fearful and *more short* when the market is greedy — the opposite of sentiment-following behaviour. They use the Fear/Greed index as a contrarian signal.

**Insight 4 — Fear drives higher activity, not paralysis.**
Average trades per day on Fear days (793) is 2.7× higher than on Greed days (294). Fear creates more high-quality setups for this short-biased cohort. Greed (calm, trending markets) produces fewer dislocations and thus fewer entry points.

**Insight 5 — ENA on Fear days is the single highest avg PnL per trade (+$757).**
ZRO on Neutral days shows the highest avg ($1,450) but with very low trade count — likely a few large lucky trades. TRUMP on Greed days is the worst performer (−$470 avg per trade), suggesting meme coin momentum-chasing on euphoria days destroys value.

---

## Strategy Recommendations

**Rule 1 — "Fear Is Opportunity: Scale Up Selectively"**

On Fear days (Fear/Greed index < 40):
- Increase position size by up to 50% for accounts with a rolling 10-day win rate above 40%
- Bias entries toward long positions — historical data shows this cohort goes more long during Fear and generates higher PnL
- Rationale: Fear-driven dislocations create better risk/reward. Larger moves mean bigger wins even with a sub-50% win rate

On Greed days (Fear/Greed index > 60):
- Reduce trade frequency by ~30% — fewer quality setups exist in calm, trending markets
- Maintain position size for setups that qualify; do not reduce size out of complacency
- Lean short (contrarian) — this cohort's best-performing regime historically involves shorting into euphoria

**Rule 2 — "Coin-Specific Regime Filters"**

Not all coins respond equally to sentiment:
- **ENA** — trade aggressively on Fear days only (avg +$757/trade on Fear vs losses on Greed)
- **TRUMP / meme coins** — avoid on Greed days entirely (avg −$470/trade); these attract the worst sentiment-chasing behaviour
- **BTC, ETH** — relatively sentiment-stable; suitable as baseline positions across regimes
- **ZRO, SOL** — higher edge on Neutral days; reduce sizing on Fear/Greed extremes

---

*Analysis conducted using Python (pandas, scikit-learn, matplotlib, seaborn). All charts reproducible via `jupyter notebook trader_sentiment_analysis.ipynb`.*