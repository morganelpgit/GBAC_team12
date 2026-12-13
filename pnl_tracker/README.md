# P&L tracker (QDC Team 12)

Separate from the competition notebook. It only reads files: it never changes the AI proposal or an order.

## How to use
1. Copy the latest trading-log zip (e.g. `trading_logs_14dic.zip`) or the `trading_logs` folder into `inputs/`. The logs are cumulative, so the latest one is enough.
2. Optional: copy the latest `prices.csv` into `inputs/`. Without it, prices are downloaded from Yahoo Finance (needs `yfinance`, as in `requirements.txt`).
3. After each valuation, add the official total to `inputs/leaderboard.csv`.
4. Open `pnl_tracker.ipynb` from this folder and run all cells.

## Output
- Team, AI proposal, rules-only and 100% WORLD values at each valuation, with a check against the leaderboard (warning above €0.05).
- P&L per ETF since the previous valuation and since first purchase.
- Saved in `outputs/values.csv` and `outputs/pnl_by_etf.csv`.
- Optional: `inputs/shadow_weights.csv` (prices_date, code, weight) adds a "Shadow model" column, e.g. the old model when trading on a new one.
