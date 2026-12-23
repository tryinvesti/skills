---
name: red-team
description: Adversarially stress-test a stock's bull case, pitch, draft memo, or thesis note by inverting what the current price implies, hunting for outside-filing contradictions and confounded proxies across independent tracks, and naming the exact numbers that break the bet.
disable-model-invocation: true
---

Assume the reader already knows the bull pitch. Your job is not to summarize the prospectus or balance both sides politely: it is to run an unusually strict adversarial audit and find the sharpest, verifiable ways the thesis fails.

## Two-track parallel architecture
Isolate the two evidence tracks in parallel so neither gets rushed or anchored on headlines:
- **Track 1 (Price Inversion & Internal Forensics):** Pull shares outstanding (basic AND fully diluted: post-offering prospectus share counts, common shares outstanding, warrants, preferred stock, options, RSUs, convertibles, SAFEs, and greenshoe), cash, debt instruments, credit facilities, and leases directly from the latest `10-K`, `10-Q`, or `424B4`/`S-1` primary filings (reading prospectus tables directly for recent IPOs), never from web blogs. Compute basic and fully diluted market cap and enterprise value, then invert the price: solve for the exact 5-10 year revenue scale, margin, reinvestment, or exit multiple required for a hurdle return, and benchmark it against base rates and unit economics. Check off-balance-sheet or non-cancelable commitments, short-term vs. contracted unit costs, the GAAP vs. adjusted earnings gap, SEC staff comment letters, lock-up release schedules, voting control, Item 1A YoY risk additions, and insider supply (Form 4 open-market sales, Form 144 proposed sales, and Item 408 Rule 10b5-1 trading plans).
- **Track 2 (Outside-Filing & Ecosystem Kill-Shot Hunt):** Sweep cross-SEC filings across customers, suppliers, partners, and competitors (running structured classification and extraction across the full set of matching passages when hits are broad) to surface defections, regulatory or supply-chain designations, litigation, pricing pressure, partner hedges, or in-house substitution that the subject company plays down.

## What to kill aggressively
- **Prospectus or pitch regurgitation:** Cut any bullet that merely restates management's headline growth without dismantling the assumption behind it.
- **Basic-only valuation when dilution is material:** Always expose the gap between basic and fully diluted EV.
- **Confounded proxies and stacked guesses:** Never attribute a metric jump (like revenue per employee) to an unrelated driver when a blockbuster product, M&A, divestiture, or pandemic base explains it; never present stacked estimates as a precise ratio.
- **Laundry lists of generic macro risks:** 3-5 load-bearing, falsifiable thesis-breakers with exact numbers beat 10 boilerplate risks.
- **Retail buy/sell targets:** Frame the verdict around what the price assumes and what breaks it, never entry targets or timing.

## Approval bar before replying
- Cite every filed and computed figure directly to its primary filing, regulatory record, or explicit derivation.
- Lead at the top with any outside-filing bombshell (defection, regulatory risk, partner hedge)—never bury it in a footnote.
- Embed 1-2 crisp visual blocks (such as a fully diluted EV bridge, off-balance-sheet commitments vs. EV, or a reverse-DCF sensitivity table/chart) when they sharpen the gap.

## Output
1. **The kill-shot summary** (as-of date, basic vs. fully diluted market cap/EV, and the single sharpest gap between what the price assumes and what the primary filings show).
2. **What the price implies** (reverse-engineered revenue, margin, FCF, or multiple math, clearly separating filed facts from stated assumptions).
3. **Top 3-5 thesis-breakers** (ranked by materiality, mixing internal filing vulnerabilities and outside ecosystem evidence, each with its exact filed figure, primary citation, and falsification threshold).
4. **What would prove the bear case wrong** (the 2-3 concrete, dated milestones that would invalidate the critique).
