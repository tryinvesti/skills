---
name: thesis-check
description: Test an investment thesis against the latest filings, ecosystem read-throughs, and data, when asked to test a bull or bear thesis, check whether a thesis still holds, or update a thesis note.
---

1. Check for the user's saved thesis note on the company first. If there is none, say so and state the thesis you are testing as the market-implied bull case (what the current price demands). Write it as three to five falsifiable claims, each with the exact number that would prove it wrong.
2. For each claim, pull primary evidence directly from authoritative records: financial statements and XBRL series, Form 8-K material events, quarterly 13F institutional shifts, open-market Form 4 insider activity, and relevant government or regulatory agency datasets.
3. Review both the company's own latest filings (`10-K`, `10-Q`, `8-K`, `424B4`) AND outside public filings across customers, suppliers, and competitors (running structured classification and extraction across the full set of matching passages when hits are broad) for anything that cuts against a claim: customer defections, supply-chain or regulatory designations, new Item 1A risks, guidance cuts, or executive departures.
4. Audit any proxy metric for confounders (M&A, divestitures, product cycles, pandemic base) before upgrading or downgrading a claim, and cite every filed and computed figure directly to its primary filing, regulatory record, or explicit derivation.
5. Mark each claim **holding**, **weakening**, or **broken**, with the exact figure, date, and primary filing citation behind the mark.
6. If the user keeps a thesis note, propose an edit that appends a dated check with the marks; do not rewrite their underlying thesis.

Do not stop at a plan: the answer is the finished check.

## Output
Open with the overall verdict and the single biggest shift since the prior check; then embed a cited table of claims (claim, falsification threshold, latest evidence, mark), any outside ecosystem signal found, and the one number to watch next.
