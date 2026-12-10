Macro/News Agent + Risk Rules

* `macro_news_risk (revised).ipynb`: news summary with Gemini, risk rules for our balanced profile, and a mini LangGraph agent (macro → portfolio manager placeholder → risk).
* Uses `data/prices.csv` (Morgane's cleaned prices). Starting capital: €10,000.
* Needs your own Gemini key in a `.env` file in the project folder: `LLM_API_KEY=your-key`. Never put the key on GitHub.
* Run the cells from top to bottom. Without a key, everything runs except the AI summary.

Risk rules (balanced profile)

* Competition rules: max 5 orders per day (incl. sells), no borrowing, sells before buys, execution at the previous day's close, only our 50 ETFs.
* Cap per ETF = min(20%, 8% ÷ the ETF's largest observed fall in the last 5 years), so no position should cost the portfolio more than about 8% if that fall repeated (a historical estimate, not a guaranteed worst case). E.g. CRYPTO EQUITY fell 92% → max 8.7%; NASDAQ 3X fell 80% → max 10%. OVERNIGHT CASH is exempt. The notebook prints every ETF with a cap below 20% (`ETF_CAP`, `LARGEST_FALL`).
* Max 10% in leveraged and inverse ETFs, min 20% defensive (OVERNIGHT CASH, EUR GOVT BOND, GLOBAL AGG BOND, cash), max 40% per theme (leveraged ETFs count in the theme they track), min order €500.
* A buy that breaks a limit is reduced to fit, or rejected if less than €500 remains, with the reason.
* Planning buffers for the Portfolio Manager: `PLAN_MIN_DEFENSIVE` = 25%, `PLAN_MAX_THEME` = 35%.

Macro/News

* Headlines from Google News (last 7 days) on interest rates, the ECB and the euro area, geopolitics and commodities. Python drops headlines older than `MAX_NEWS_AGE_DAYS` (7) or without a date, and every fact in the summary shows the date of its sources (e.g. `[IR1 2026-12-08]`), so old news is easy to spot.
* `KEY_DATA` (new): before each run, the team can paste 2–3 already-published figures, e.g. `["Fed raised rates by 25 bp on 9 Dec", "US payrolls -6,000 vs +86,000 expected"]`. They are cited as `K1`, `K2`… and the AI uses the numbers as given, so key releases are not missed. Leave it empty (`[]`) if not needed.
* Prompt rules: use only the headlines and cite them; facts separate from views; one net view per theme, neutral when evidence is mixed; no trading advice. New: never present an earlier event as new, and the reason for each view must follow from what the cited headline says (if it points the other way → neutral).

Interfaces

* `get_macro_news(key_data=None)` -> `{"facts", "theme_views", "overall", "headlines", "summary"}` (uses `KEY_DATA` if `key_data` is not given)
   * `theme_views`: `{theme: {"view": "positive/neutral/negative", "reason", "sources"}}`, one view per theme. Bonds are split into "EUR bonds" and "US bonds"; the old key "Fixed income / Bonds" is kept and copies the EUR bonds view.
* `get_all_headlines(key_data=None)` -> `{id: "title (date)"}`, with the team's key data first as `K1`, `K2`…
* `etf_macro_views(code, theme_views)` -> the macro views that matter for one ETF (inverse ETFs take the opposite view).
* `macro_conflicts(orders, theme_views)` -> orders that go against the macro view.
* `check_risk_rules(orders)`, with orders like `[{"code": "WORLD", "action": "buy", "amount_eur": 2000}]` -> `{"approved", "rejected", "cash_after_eur", "weights_after", "summary", "warnings"}`. Each approved order also has `units` and `price_T-1`; the warnings use each ETF's own cap.
