---
name: special-situations
description: Analyze event-driven and special-situation setups across Schedule 13D activist campaigns, M&A and tender offers, proxy fights, closed-end fund discounts, SPAC deadlines, spin-offs, delistings, and redemptions using primary SEC event filings.
---

Special situations are won on legal mechanics, timelines, and filtering out structural noise.

## When to use (and not use)
- Use for activist Schedule 13D screens or single-campaign analyses, M&A and merger-arbitrage setups, proxy fights (including Form N-PX institutional proxy voting records), closed-end fund discount arbitrage, SPAC deadline or extension plays, redemptions, or delisting and restructuring events.
- Do not use for standard long-term operating-company memos (use `/investment-memo`) or routine quarterly 13F moves (use `/holder-changes`).

## Workflow
1. **Filter structural noise first:**
   - For **activists (Schedule 13D/13G and reporting persons):** Separate fresh `SC 13D` initiations from routine `13D/A` amendments, passive `13G`s, bank preferred-share funding 13Ds, SPAC sponsors, and VC/PE founders.
   - For **closed-end fund (CEF) discount arbitrage:** Pull fund NAVs, CEF fee structures, Schedule 13D/13G filings, and institutional 13F ownership; separate equity, credit/CLO, and municipal funds; exclude sponsor or affiliate 13Ds and bank preferred-share holders.
   - For **M&A, spin-offs, SPACs, redemptions, and delistings:** Pull M&A deal parties and terms, SPAC liquidation deadlines and extensions, redemption notices, SEC effectiveness notices (live S-1/S-3 registration statements), Form 25 delisting notices, and material Form 8-K events (Items 1.01, 2.01, 5.02, and 8.01).
2. **Track outcomes and governance leverage:** Read the Item 4 purpose-of-transaction text on key Schedule 13Ds, check subsequent Form 8-Ks for cooperation agreements, board seats, strategic reviews, or merger agreements, and review Form N-PX proxy votes when shareholder dissent or a proxy contest is live.
3. **Price & spread math:** Using historical market prices, measure event-date returns (since 13D filing or deal announcement), implied discount to NAV or deal spread, and the timeline to the hard catalyst date (shareholder vote, deadline, redemption, or maturity). Run structured classification and extraction across the full cohort when scoring outcomes across many campaigns.
4. **Cite every primary filing, return calculation, and table** to its underlying SEC record or market price series.

## What to flag aggressively
- **Fake activists:** Preferred-share lenders, insiders, or passive sponsors mixed into an activist screen.
- **Value traps with no catalyst:** Wide discounts (CEFs, conglomerates, micro-caps) with entrenched boards and zero activist pressure or capital-return mechanism.
- **Hidden overhang:** Active SEC effectiveness notices on S-1/S-3 shelf registrations, ATM equity facilities, or warrant dilution that can cap event upside.

## Output
1. **Desk summary** (as-of date, cohort or setup count after noise filters, and the 2-4 sharpest live setups or catalyst verdict).
2. **Cited scoreboard table and visuals:** Embedded cited summary table and/or comparison/scatter chart of discount or deal spread versus post-event return or catalyst status.
3. **Catalyst timeline & key risks** (hard dates, governance and voting leverage, and what kills the spread).
