# Changelog — Solana Long Tail Screener

Built for the CoinGecko Long Tail hackathon (Superteam x CoinGecko API), track Analytics/Data/Media, by team @stoploss44 (Lukman Hakim).

## v10 — 14 Dec 2026
- Snapshot fallback refreshed with fresh data fetched 2026-12-14T02:39:41Z (09:39 WIB) from the same endpoints the app uses: CoinGecko `/coins/markets` (solana-ecosystem) + `/coins/list` mint map + GeckoTerminal pool data, 60/60 tokens matched. Only the snapshot block and its date labels changed; app logic unchanged.
- 14 Dec snapshot: Tail Heat Index 40 Cool, 51 of 60 tokens shown, Top 1 SPCX 84/100 with $1K exit cost 0.08%; trap split 13 red, 6 yellow, 37 below 2%, 4 exit unknown.
- Final demo video re-recorded 14 Dec 2026 (2:11) with generic narration and a recorded-date overlay.

## v1 — 8 Dec 2026
- Small-cap Solana screener, market cap at most $100M, stablecoins excluded.
- CoinGecko `/coins/markets` (solana-ecosystem) joined to GeckoTerminal DEX data by mint.
- Transparent score 0-100: 35 volume growth, 30 liquidity, 20 turnover, 15 momentum.
- Search, filters, sorting, live refresh, CSV export, optional API-key field (tab memory only).

## v2 — 8 Dec 2026
- Tail Heat Index, top-3 podium with 7-day sparkline, Tail Radar bubble map.
- Automatic insights, 6 signal archetypes, presets, pin up to 3 tokens to compare.
- Liquidity grade A-D, buy-pressure meter, per-token audit with exit cost $100/$1K/$10K.

## v3 — 8 Dec 2026
- Request queue concurrency 1, exponential backoff + jitter on 429, cache TTL.
- Data age + stale/partial/snapshot banners, dated snapshot fallback (60 tokens, fetched 2026-12-07T19:07Z).
- CoinGecko aggregate volume and DEX pool volume labelled separately, never summed.
- Attribution "Data by CoinGecko API" in footer and every data panel.
- Default narrative: Top 10 today + why + $1K exit cost; radar/archetypes/presets behind Advanced tab.

## v4 — 8 Dec 2026
- Red Liquidity Trap tokens (exit $1K 5%+) and tokens without verified exit estimate excluded from Top 10/podium.
- Trap tiers: yellow 2% to under 5%, red 5% or more. Snapshot distribution 7 Dec: 5 yellow, 11 red, 36 below 2%, 8 exit unknown.
- Data coverage panel (mint-join success / dropped / GeckoTerminal match).
- Scorecard/Receipts tracking the 7 Dec 2026 cohort against live data, including disappeared tokens and bad results.

## v5 — 8 Dec 2026
- Tentang / Metodologi section in the main flow, before Top 10: what was built, what long-tail tokens are, how the app works, purpose, and honest risks.

## v6 — 8 Dec 2026
- Stablecoin filter, second layer: JupUSD ($0.9989) reached #1 live on 8 Dec 2026 (score 84/100) because the old symbol list did not include it. New `isStable()` excludes known stablecoin symbols, any name/symbol ending in USD, and any token priced $0.98-$1.02 with near-zero 7d/24h change. Verified: JupUSD and USDC excluded, ARC and STONK kept.
- Score note: scores are absolute (0-100 from fixed component weights), not re-normalised per universe, so a token's score is comparable across days; the universe count shown (e.g. 44/60) is the number passing the cap/volume/stablecoin filters with a DEX pool join.

## v9 — 8 Dec 2026
- Claude round 7 fixes (README only, no app code): added "How CoinGecko API is used" (endpoint table + no-key-shipped note) and "How Solana is used" (mint join, Solana pools, Jupiter/Solscan links, Analytics angle), plus why the ranked count is below 60. Mint/freeze authority + holders + GT Score checked against the keyless GeckoTerminal token-info endpoint on 8 Dec 2026 and NOT added: that endpoint does not return those fields.

## v8 — 8 Dec 2026
- Brief-compliance fix (found on full re-check 14:17 WIB): README now references `.env.example` in How to run, Provenance updated to v1-v7, and a Screenshots section added with 2 frames from the demo-video recording of the live app. No app code changed.

## v7 — 8 Dec 2026
- Attribution, exact per CoinGecko Attribution Guide: visible text changed from "Data by CoinGecko API" to "Data powered by CoinGecko API" with hyperlink to https://www.coingecko.com/en/api, and DEX data credited as "On-chain data powered by GeckoTerminal". Attribution already sat next to the data in header, Top 10, Scorecard and footer.

## Repo note — 8 Dec 2026
- Original repo under Stoploss44 became inaccessible to the public due to an account restriction (public 404, verified via web logout and GitHub API).
- Repository recreated under Stoploss45407 from the same source files on 8 Dec 2026, commit c0285ec, then updated with Provenance, this CHANGELOG, and .env.example.
- Live demo: https://solana-long-tail-screener.netlify.app/
