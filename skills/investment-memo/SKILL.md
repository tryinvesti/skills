---
name: investment-memo
description: Write an institutional investment memo on a company covering what the price implies, unit economics, financial record, valuation, outside evidence, and risks, audited by an independent red-team pass, when asked for a memo, a write-up, a pitch, an initiation, or a full view on a stock.
disable-model-invocation: true
---

A memo is read by a decision-maker who already knows the headline and decides in five minutes whether to go deeper. Skip Wikipedia descriptions and retail buy/sell slogans: every section must earn its space with primary-source evidence and survive an adversarial audit.

## Non-negotiable standards
- **Never skip required tracks silently.** Read the primary filing (Item 1, segment note, Item 1A), build filed peer comps, and check the consensus view; if a source genuinely does not exist, say why.
- **No retail buy/sell ratings, entry prices, or timing calls** ("wait for lock-up", "buy in the low $70s") unless explicitly asked for positioning. Frame the conclusion around value against price, what the current price implies, and what breaks the case.
- **Cite every filed and computed figure** directly to its primary filing, regulatory record, or market series: never leave calculated tables or ratios uncited, and base every derived ratio cleanly on underlying filed inputs rather than opaque chained estimates. Label every forecast assumption explicitly as an assumption.
- **Audit proxies for confounders.** Never attribute a metric shift to a thesis driver when M&A, divestitures, a single blockbuster product, or a pandemic base explains it.

## Execution architecture (parallel independent tracks, then red-team audit)
Keep each track focused and disciplined. For a fresh IPO (`424B4` / `S-1`), extract and reuse the core prospectus financial tables across tracks rather than duplicating prospectus parsing.
1. **Check the user's existing view first:** Read any saved thesis note for the ticker; build on it and note plainly where primary evidence disagrees.
2. **Run two parallel independent research tracks:**
   - **Track A (Financials, Implied Expectations & Comps):** Five fiscal years plus latest quarter/TTM of growth, margins (on the filer's own base where membership fees apply), ROIC, cash conversion, leverage (including leases), SBC dilution, and capital allocation; a reverse DCF showing what growth, margin, and exit multiple today's price demands over 5-10 years; filed valuation multiples against 4-6 peers as of one common date (on the latest reported period per peer, reconciling any overlapping period rows instead of dropping peers); plus a DCF/scenario valuation range.
   - **Track B (Unit Economics, Outside Evidence & Consensus):** Read Item 1, the segment note, and company-reported operating KPIs for true unit economics, pricing power, retention, reinvestment runway, and named competitors. Pull at least two outside signals: Item 1A YoY risk-factor changes, SEC staff comment letters, insider activity (Form 4 open-market trades, Form 144 notices, Item 408 Rule 10b5-1 plans), cross-SEC customer/supplier/peer read-throughs, or relevant macro and regulatory agency series. Pull the Wall Street consensus view (named and linked) and explain both where primary evidence differs and why the market may be right.
3. **Independent Red-Team Audit (fresh adversarial pass):** Before writing the final memo, run an independent adversarial review (applying `/red-team` without sunk-cost bias) to check: (a) basic vs. fully diluted share count and lease/debt consistency, (b) whether the reverse-DCF implied scale is plausible against base rates, (c) any confounded proxy or weak claim, and (d) any outside-filing red flag missed. Fold every valid critique straight into the memo before replying.

## Output
Open with a tight **executive verdict** (price and as-of date, valuation vs. implied expectations, and 3-4 falsifiable claims one has to believe with the exact numbers that prove each wrong). Follow with crisp sections covering Unit Economics, Financial Record, Valuation & Peer Comps, Outside Evidence & Variant View, Risks (including the single likeliest thesis-breaker from the audit), and Dated Catalysts. Embed 1-2 high-signal visuals (such as a margin/ROIC trend chart or a cited peer comps table) where they sharpen the point. Offer to save the finished memo as a note for the ticker.
