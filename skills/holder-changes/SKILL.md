---
name: holder-changes
description: Analyze institutional ownership, fund flows, and short positioning for a stock or fund across 13F quarters, monthly N-PORT holdings, FINRA short interest and daily short volume, fails-to-deliver, and fresh 13D/13G filings, when asked who is buying, selling, crowding, or shorting.
---

13F alone is a 45-day-lagged long-only snapshot. Pair it with fresher monthly fund data, FINRA short positioning, and timely 13D and Form 4 filings so the reader gets the real positioning picture.

## Workflow
1. **Set direction and resolve the entity:** For a stock, pull institutional holders of that issuer; for a fund manager, pull portfolio moves across that manager's holdings.
2. **Quarterly 13F moves:** Identify the latest complete 13F reporting quarter and compare the two most recent complete quarters (verify filer counts and state the report date). Rank moves by **change in shares** (not USD value, which moves with price). Flag any large long-standing holder appearing as "new" or "exited" by checking the quarter before (usually a missed or amended filing), and list it separately instead of ranking it.
3. **Fresher monthly fund holdings and flows:** For stocks with meaningful mutual fund or ETF ownership, check monthly Form N-PORT filings and fund flows for position changes newer than the last 13F quarter.
4. **Short positioning and crowding (stocks):** Pull twice-monthly FINRA short interest, daily Reg SHO short volume, and SEC fails-to-deliver (FTDs) to compute short interest as a percentage of shares outstanding and float, days to cover against 20-day average daily volume, and the recent trajectory.
5. **Timely post-quarter signals:** Check fresh Schedule 13D (activist) and 13G (5%+ passive) filings since quarter-end alongside open-market Form 4 insider purchases and sales.
6. **Cite every primary record and derived ratio** to its underlying filing or market series.

## Output
1. **Positioning summary first** (as-of date, net institutional share shift, concentration, short interest % of shares and days to cover, and any fresh post-quarter 13D or insider signal).
2. **Cited tables and visuals:** Largest buyers/adds and largest sellers/exits (holder, shares before, shares after, share change, source citation) plus a short-interest trend chart or holder-change bar chart when it sharpens the story.
3. **Data timing note:** State clearly which layer is lagged (13F quarter-end) versus current (FINRA settlement date, recent N-PORT reports, and post-quarter 13Ds).
