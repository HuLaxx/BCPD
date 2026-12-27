# BCPD · Regime Shift Lab

A browser lab for finding regime shifts in market returns with Bayesian online change-point detection (BOCPD). Pick a few stock indices or cryptocurrencies, run the model, and see where the return process most likely changed.

## What you can do

1. Choose from nine national equity indices and five cryptocurrencies, a date range and the model settings.
2. Run the study. The app fetches historical closes, converts them to weekly log returns, and runs a Gaussian mean-shift BOCPD.
3. Look at the posterior reset probabilities, the breaks that hold up across nine hazard/noise settings, before-and-after summaries around each break, pairwise correlations and rolling volatility.
4. Export the results as CSV or a versioned JSON report.
5. If a data provider is down, upload your own `date,close` CSV instead. It never leaves the browser.

You can also save up to 30 named study presets. They're kept in browser storage, and uploaded CSV data isn't included.

## How it's built

- Next.js App Router, React and TypeScript, styled with Tailwind CSS 4
- The model and statistics live in [`lib/analysis.ts`](lib/analysis.ts) and are tested on their own
- Charts use Recharts
- `/api/markets` fetches history from Yahoo Finance, with CoinGecko as a fallback for crypto (one year, needs `COINGECKO_DEMO_API_KEY`). No more than three requests run upstream at once.
- `/methodology` explains the assumptions, and the original lab is still at `/lab.html`
- CI runs the numerical tests, the TypeScript tests, type checks, lint and a production build

More detail is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Run it locally

Needs Node 20.9+.

```bash
npm install
npm run dev        # http://localhost:3000
npm run verify     # tests, type check, lint and build
```

## Things to know

- **The analysis is retrospective.** The noise variance is estimated from the whole series, so the model sees the future, and this isn't a real-time predictor.
- **The probabilities depend on the model.** Agreement across settings shows a break is robust to the settings, not that the model is accurate.
- **The data source is unofficial.** Yahoo Finance data isn't a licensed feed and can be rate-limited.
- **Weeks follow observed closes.** Prices are aligned to UTC weeks using the last observed close, with no filled-in weekends. A study needs at least 20 weeks of returns.
- **Correlation isn't causation,** and historical volatility isn't a forecast.

## Next

- Walk-forward evaluation, so results don't use future data
- Other change-point models to compare against
- Saved source snapshots, so a study can be rerun on exactly the same data

Not financial advice.

---

Built by [Rahul Khanke](https://portfolio.hulax.uk/) · [GitHub](https://github.com/HuLaxx) · [LinkedIn](https://www.linkedin.com/in/rahulkhanke/)
