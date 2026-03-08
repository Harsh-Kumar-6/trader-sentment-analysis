# Primetrade.ai — Trader Performance vs Market Sentiment
### Data Science Intern — Round-0 Submission

---

## Setup & Run

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Place your datasets in this folder:
#   fear_greed.csv
#   trader_data.csv

# Option A — Run the notebook
jupyter notebook trader_sentiment_analysis.ipynb

# Option B — Run the script directly
python analysis.py
```

Charts are saved to `./charts/`. Summary table is saved to `summary_stats.csv`.

---

## File Structure

```
primetrade_submission/
├── trader_sentiment_analysis.ipynb   ← Main notebook (recommended)
├── analysis.py                       ← Standalone script (same code)
├── README.md                         ← This file
├── writeup.md                        ← 1-page methodology + insights
├── summary_stats.csv                 ← Auto-generated output table
└── charts/
    ├── daily_pnl_dist.png
    ├── chart2_behaviour_by_sentiment.png
    ├── chart3_winrate_heatmap.png
    ├── chart4_coin_pnl_by_sentiment.png
    ├── chart5_trader_segments.png
    ├── chart6_timeseries.png
    ├── chart7_archetypes.png
    └── chart8_feature_importance.png
```

---

## Dataset Column Reference

| File | Key Columns Used |
|------|-----------------|
| `fear_greed.csv` | `date`, `value` (1–100), `classification` (5 categories) |
| `trader_data.csv` | `Account` (leverage embedded as `@Nx`), `Coin`, `Direction`, `Timestamp IST`, `Closed PnL`, `Size USD`, `Fee` |

**Note on leverage:** The `Account` field encodes leverage (e.g. `0xabc@10` = 10x). Where this is missing for a row, the dataset median is used as a fallback.

---

## Reproducibility

- All random seeds fixed (`random_state=42`)
- No internet access required after package install
- Tested on Python 3.10+