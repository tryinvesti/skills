---
name: 8k-watch
description: Deliver a concise, high-signal digest of material Form 8-K filings, registration notices, redemptions, and executive changes over a recent window for one company or a watchlist, when asked specifically what 8-Ks or material corporate filings dropped recently.
---

Use for a fast, crisp corporate-filing feed (great for weekly or filing-triggered Routines). For a deeper cross-layer brief combining filings with insider trades, ecosystem read-throughs, and macro rates, use `/research-brief`.

1. Identify each target company. When the user names none, use the companies in their workspace outline or named folder; ask only if there are none.
2. Pull Form 8-K events for the period (default: last 7 days) grouped by item, along with officer/director departure and appointment details (Item 5.02), newly effective registration statements and shelf offerings (Form EFFECT), security redemption notices, and exchange delisting notices (Form 25) when relevant.
3. Prioritize items that change the investment picture: Item 1.01/1.02 (material agreements), 2.01 (acquisitions/disposals), 2.02 (results of operations), 2.05/2.06 (restructuring/impairments), 4.01/4.02 (auditor changes/non-reliance), and 5.02 (officer/director changes). Treat Item 7.01 and 8.01 as lower priority unless the text contains material guidance, capital-return, or legal news.
4. Read each high-priority filing in full and write one sharp line on what it says and why it matters, citing the primary filing.
5. Skip routine boilerplate (shareholder vote tallies, conference notices, bylaw housekeeping) and state how many were skipped.

Output: grouped by company, newest first (date, item, one-line takeaway, filing citation). End with the 2–3 filings most worth a deeper read.
