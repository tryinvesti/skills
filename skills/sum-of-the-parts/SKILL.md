---
name: sum-of-the-parts
description: Value a company segment by segment, when asked for a sum of the parts, a breakup value, a conglomerate discount, or what one segment or stake is worth.
---

1. **Check that it fits.** The method earns its keep when segments have materially different economics or the company holds listed or unlisted stakes with distinct values. A single integrated business is better valued whole; say so and use `/dcf` or `/filed-comps` instead.
2. **Segment financials:** Pull three to five years of segment revenue, operating income, D&A, capex, and assets from XBRL segment disclosures and the primary filing's segment footnote. Reconcile segment totals to consolidated totals, and keep unallocated corporate costs on their own line.
3. **Pure-play peer multiples:** Compute peer multiples for each segment from filed financials and market prices as of one common date (on the latest reported period per peer). Fit the multiple to the economics: EV/EBITDA for mature businesses, EV/revenue for unprofitable high-growth arms, P/E or P/B for financial arms, and NAV for property. Show low, median, and high, and justify where the segment's growth and margin place it.
4. **Stakes and investments:** Value listed stakes at market value (shares held × current price), less estimated tax where a sale would be taxable. Carry unlisted stakes at carrying value or last priced round, explicitly labeled as soft.
5. **Corporate drag & capital-structure bridge:** Capitalize unallocated corporate overhead at the blended multiple as a negative value. Pull debt instruments, preferred stock, minority interests, leases, and cash/investments directly from the latest balance sheet and debt footnotes, treating leases consistently with EBITDA/EBIT.
6. **Sum and reconcile:** Compute equity value per share as a range against the current price and date, state the implied discount or premium, verify that segment EBIT/EBITDA ties to consolidated totals, check the blended implied multiple against the current trading multiple, and name the single segment moving the answer most. Check recent Form 8-K events and Schedule 13D/13G filings for spin-off, divestiture, or activist catalysts that could close the discount.
7. **Cite every segment figure, peer median, and bridge item** directly to its primary filing, market price series, or explicit derivation.

## Output
Open with the SOTP equity value per share range against today's price and date, plus whether the discount is real or justified by stranded costs and corporate drag. Follow with a cited segment valuation table, a waterfall bridge chart from segment enterprise value to equity value, what a breakup would cost (stranded overhead, dis-synergies, tax leakage), and any live catalysts.
