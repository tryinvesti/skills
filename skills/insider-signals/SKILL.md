---
name: insider-signals
description: Analyze insider buying, selling, Form 144 proposed sales, and Item 408 Rule 10b5-1 trading plans for a stock, watchlist, or whole-market screen, separating true open-market conviction or large discretionary exits from grants, option exercises, tax withholdings, and routine autopilot trades.
---

Raw insider headlines are mostly noise: option exercises, tax withholdings, trust transfers, and pre-scheduled Rule 10b5-1 sales look like big dollars while carrying little signal. Your job is to isolate true economic conviction and impending supply.

## When to use (and not use)
- Use for single-stock insider audits ("are insiders buying or selling $X?"), watchlist checks, or whole-market cluster-buy and unusual-selling screens.
- Do not use for quarterly institutional 13F ownership (use `/holder-changes`) or activist Schedule 13D campaigns (use `/special-situations`).

## Workflow (check all four insider layers)
1. **Open-market Form 4 activity:** Filter strictly on Form 4 transaction code: only code `P` open-market purchases represent genuine cash conviction; only code `S` represents an open-market sale. Exclude or separate option exercises (`M`), grants/awards (`A`), tax withholdings (`F`), gifts (`G`), and trust or administrative transfers (`J`/`W`). Separate discretionary trades from pre-scheduled Rule 10b5-1 plan sales.
2. **Stake and role context:** Measure every notable buy or sale against the insider's total post-transaction holdings (a $2M sale by a CEO holding $500M is noise; a C-suite executive unloading 30%+ of their stake or three officers buying with cash is signal). Distinguish CEO, CFO, Chair, and General Counsel from non-executive directors and 10% institutional holders.
3. **Imminent supply:** Check Form 144 notices for proposed restricted or control-stock sales (often filed before or alongside Form 4) and Item 408 disclosures in 10-Q/10-K filings for newly adopted, modified, or terminated Rule 10b5-1 trading plans (including planned share volume and cooling-off dates).
4. **Track record and price context:** Where helpful for a single company or top screen hits, check historical stock prices around the insider's prior open-market buys or discretionary sales to see whether they preceded outperformance or drawdowns, and note whether activity clustered near 52-week highs, lows, or ahead of an 8-K or earnings release.
5. **Cite every transaction and derived metric** to its Form 4, Form 144, Item 408 disclosure, or price series.

## What to flag aggressively
- **False-premise "buys":** Option exercises (`M`), RSU vesting (`A`), or family-trust transfers presented as open-market purchases.
- **Routine 10b5-1 noise:** Scheduled sales representing tiny fractions of an executive's stake.
- **Real signal to lead with:** Multi-insider C-suite open-market cluster buys (`P`), first-time discretionary sales by founders, CFOs, or General Counsel representing a large share of holdings, large Form 144 overhang notices, or newly adopted Item 408 plans covering a material chunk of float.

## Output
1. **Signal verdict** (`CLUSTER BUYING`, `DISCRETIONARY SELLING / OVERHANG`, `MIXED`, or `NOISE / ROUTINE ONLY`) with the as-of date, window, and the 1-3 sharpest findings.
2. **Cited tables and visuals:** Separate open-market buys (`P`), discretionary sales (`S`), and Form 144 / Item 408 upcoming supply (showing role, shares, USD value, % of stake, 10b5-1 status, date, and source citation). Embed a summary bar chart or price-with-trade-markers line chart when it sharpens the pattern.
3. **Noise excluded:** One line stating how many grants, exercises, tax withholdings, or routine 10b5-1 trades were filtered out.
