# agk-fintech-data

Live public data feeds for [fintech.agkfire.com](https://fintech.agkfire.com).
No code here — just JSON snapshots the site fetches directly, so panels stay
fresh without a redeploy.

## Files

- `unusual-options.json` — Unusual options activity across 24 AI/SaaS tickers
  (Yahoo Finance chains, vol 5x+ open interest, Jev-scored). Refreshed every
  30 minutes on trading days by `~/workspace/options-watch/publish_snapshot.py`.
  Fields: `generatedAt`, `lastScanAt`, `scanDate`, `status` (`ALERT` /
  `NO_ALERT` / `SCAN_ERROR`), `alerts[]`, `suppressedNoise`, `source`.

## Why a separate public repo

The fintech app repo is private, so its static files only change on the box
when someone pulls in Plesk. This repo is public and served by GitHub Pages,
so the panel can fetch the latest snapshot live:
`https://agk4444.github.io/agk-fintech-data/unusual-options.json`
