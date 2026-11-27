# openrouter-tokenomics

Standalone home of the OpenRouter tokenomics collectors and their data history.

This repo was seeded on 2026-11-27 from the `tokenomics_data/` folder and the four
tokenomics workflows in [kwartler/Harvard_DataMining_Business_Student](https://github.com/kwartler/Harvard_DataMining_Business_Student),
where the collection ran until the move. The teaching repo keeps its own frozen copy
of the data; this repo is the live series going forward.

## What runs here

- **Tokenomics Daily Collection** (`tokenomics_daily.yml`): broad daily snapshot of the OpenRouter rankings, appending to `tokenomics_data/model_tokens.csv`. Cron `0 8 * * *` (3am ET).
- **Tokenomics Broad Collection Retry** (`tokenomics_retry.yml`): reruns the broad collector automatically if the daily run fails.
- **Tokenomics Hourly Day-View Snapshot** (`tokenomics_hourly.yml`): top-50 snapshot 4x/day (midnight, 6am, noon, 6pm ET), appending to `tokenomics_data/hourly_top50.csv`, rotating rows older than 28 days into monthly archives, then building the rolling-24h daily top 50.
- **ARCHIVED - Tokenomics Actual Daily Top 50** (`tokenomics_daily_top50.yml`): schedule disabled; kept as a manual canary in case OpenRouter restores true calendar-day data.

## The data

All series live in `tokenomics_data/`. Start with the READMEs there:

- `README.md`, `SESSION_NOTES.md`: the broad series.
- `HOURLY_TOP50_README.md`: the 6-hour top-50 series.
- `DAILY_TOP50_README.md`: the original calendar-day top-50 series (ended 2026-11-22 when OpenRouter changed its endpoint).
- `DAILY_TOP50_ROLLING_README.md`: the current daily top-50 series (`daily_top50_rolling24h.csv`), a trailing-24h window per day.

Read any CSV directly by raw URL, e.g.:

```r
tokens <- read.csv("https://raw.githubusercontent.com/kwartler/openrouter-tokenomics/main/tokenomics_data/model_tokens.csv")
```
