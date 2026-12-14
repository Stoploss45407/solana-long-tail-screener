# Solana Long Tail Screener

A screener for small Solana tokens, ranked by volume growth and liquidity, built for the CoinGecko Long Tail hackathon (Superteam x CoinGecko API), track Analytics/Data/Media.

Live data powered by CoinGecko API. This is not financial advice.

## Provenance

Built by team @stoploss44 (Lukman Hakim). v1-v9 all built 8 Dec 2026; snapshot fallback refreshed 14 Dec 2026 (v10) — see CHANGELOG.md for dates. Our original GitHub account (Stoploss44) became inaccessible to the public due to an account restriction, so the repository was recreated under Stoploss45407 from the same source files. Same team, same builder. Live demo: https://solana-long-tail-screener.netlify.app/

## Problem

Long-tail Solana tokens move fast and die fast. Most screeners only show what is already up. The question that matters for a trader is different: which small token is growing in volume, still has healthy liquidity, and can actually be exited at a fair price?

This screener answers that, with the evidence shown next to every rank.

## What it does

- Ranks Solana-ecosystem tokens with market cap at most $100M (stablecoins excluded).
- Default view: Top 10 today, with the reason each token made the list and its $1K exit cost.
- Transparent score 0-100: 35 volume growth, 30 liquidity, 20 turnover, 15 momentum. These weights are a heuristic, chosen to favour growing volume backed by real liquidity, not a proven formula.
- Tail Radar: a bubble map of liquidity vs volume growth, click a bubble to inspect.
- Podium top-3 with 7-day sparkline, Tail Heat Index, 6 signal archetypes, presets, and pin up to 3 tokens to compare head-to-head.
- Per-token audit: integrity checks, volume pace per window, pool structure, market structure, and estimated exit cost for $100 / $1K / $10K.
- Liquidity Trap badge, two tiers: yellow for $1K exit cost 2% to under 5%, red for 5% or more. Red-trap tokens and tokens with unverified exit cost do not enter the Top 10 or podium.
- Scorecard / Receipts: tracks the 14 Dec 2026 snapshot cohort against the median of the full 60-token universe, including tokens that disappeared. Small cohorts are not statistical proof, and bad results are shown as they are.
- Search, filters, sorting, live refresh, CSV export, and Copy top 10.

## How CoinGecko API is used

| Feature | Endpoint | Source |
|---|---|---|
| Universe, price, market cap, FDV, 24h volume, changes, ATH, supply, sparkline | `/coins/markets` (category `solana-ecosystem`) | CoinGecko API |
| Coin-to-Solana-mint mapping | `/coins/list` (with `include_platform=true`) | CoinGecko API |
| Top DEX pools, volume windows, buys/sells, liquidity, pool age | `/networks/solana/tokens/{mint}` + pool endpoints | GeckoTerminal (CoinGecko on-chain data) |

The app calls the keyless public API by default. No API key is shipped with the app and no key is ever put in front-end code: the optional key field in the app is purely user input, kept in tab memory only, and is never committed to this repo. A leaked key can disqualify the entry, so the key stays with the user.

Note, checked 8 Dec 2026: the keyless GeckoTerminal token-info endpoint returns name, symbol, decimals, supply, price, FDV, reserve and volume, but NOT mint authority, freeze authority, holder count or GT Score, so those fields cannot be added without a paid key or another data source.

## How Solana is used

Solana is the whole universe of this screener, not a label on top:

- Only Solana-ecosystem tokens with market cap at most $100M are ranked; stablecoins are excluded in two layers (known stablecoin symbols, plus any name/symbol ending in USD or a price in the $0.98-$1.02 peg band with near-zero 7d change).
- CoinGecko and GeckoTerminal data are joined by Solana mint address, not by symbol, because duplicate tickers are common on Solana.
- DEX data comes from Solana pools (Raydium, Orca and others via GeckoTerminal): top pool, volume windows, liquidity/reserve, pool age, DEX id.
- Every token links out to trade on Jupiter and to its Solscan page, and the mint address can be copied from the audit panel.
- This is an Analytics (reading and assessing) tool: it reads and scores the market, it does not trade, hold funds or execute swaps. The Jupiter button is only a link out.

Why the ranked count is lower than 60: the app screens 60 tokens, then drops stablecoins, tokens whose mint cannot be joined, red Liquidity Trap tokens (exit cost $1K at or above 5%) and tokens whose exit cost cannot be verified. The live count (for example 51 shown of 60 screened in the 14 Dec 2026 snapshot) is shown in the Data coverage panel in the app.

## Data and architecture

- CoinGecko API (`/coins/markets`, category `solana-ecosystem`): price, market cap, FDV, 24h volume, 1h / 24h / 7d / 30d change, ATH, supply, 24h range, 7-day sparkline.
- GeckoTerminal DEX data for Solana: top pools, volume windows m5 to h24, buys/sells, buyers/sellers, liquidity/reserve, pool age, DEX id.
- CoinGecko and GeckoTerminal are joined by mint address, not by symbol, because duplicate tickers are common on Solana. A Data coverage panel shows how many tokens were joined by mint and how many were dropped because no mint was found.
- Volume from CoinGecko (aggregate CEX + DEX) and pool volume (DEX only) are always labelled separately and never mixed into one metric without a label.

## Rate-limit handling

The public CoinGecko API is rate-limited per IP, so the app is built to degrade gracefully instead of going blank:

- Request queue with concurrency 1, exponential backoff with jitter on 429.
- Cache with TTL, data age shown, and stale / partial / snapshot banners.
- A dated snapshot fallback loads instantly when the API fails, then fresh data replaces it.
- Auto-refresh pauses when the tab is inactive, and refresh is single-flight.
- The word "real-time" is not used: long-tail data lags and is thin.

With the free Analyst key (Pro API), the app can use `https://pro-api.coingecko.com/api/v3` with the `x-cg-pro-api-key` header. The key is never committed to this repo and never put in front-end code. Enter it only in the app's optional API key field, which keeps it in tab memory only. A leaked key can disqualify the entry.

## How to run

Open `index.html` in a browser. No build step, no server, no install. For live data the browser needs internet access to api.coingecko.com and GeckoTerminal. If the APIs are unreachable, the dated snapshot fallback is shown instead.

Optional API key: copy `.env.example` to `.env` and put your CoinGecko Pro API key there if you have one. The app itself never reads `.env` (it is a static single file) — enter the key only in the app's optional API key field, which keeps it in tab memory only. Leave it empty to use the keyless public API. Never put a real key in this repo.

## Screenshots

![Top 10 today](screenshots/top10.png)
![Per-token audit with exit cost](screenshots/audit.png)

Frames from the demo video recording of the live app (v2 footage; current version is v10, same layout, attribution reads "Data powered by CoinGecko API", snapshot refreshed 14 Dec 2026).

## How this differs from a reference recipe

1. The headline claim is exitability, not just growth: Top 10, Liquidity Trap, and exit cost are the core, not an extra column.
2. Every rank carries its receipts: audit, exit cost, mint-join coverage, and a Scorecard that tracks past picks honestly, including losers and disappeared tokens.
3. Reliability is a feature: queue, backoff, cache, data age, and snapshot fallback are built in so a judge opening the app on a fresh IP still sees something useful.

## Limitations

- Score weights are a heuristic, not backtested proof.
- Exit-cost estimates use a simple AMM model and can be wrong in concentrated-liquidity pools.
- Long-tail tokens are high risk: thin liquidity, fast price moves, wash trading, and single-pool volume spikes happen. Integrity checks exist for that reason.
- Analyst API access ends 31 December 2026; after that the app falls back to the keyless public API and the snapshot.

## Attribution

Data powered by CoinGecko API (https://www.coingecko.com/en/api). On-chain data powered by GeckoTerminal (https://www.geckoterminal.com). Attribution placed next to the data it describes, per the CoinGecko Attribution Guide.

## Submit

Hackathon: Long Tail, Superteam x CoinGecko API, 1-15 December 2026. Submit closes 15 December 2026, 23:59 UTC. Team on X: @stoploss44.
