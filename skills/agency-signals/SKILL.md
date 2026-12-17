---
name: agency-signals
description: Cross-check a company or sector's SEC disclosures against US government agency records (federal contracts, FDA, NHTSA, CFPB, FINRA short data, and SEC comment letters) to surface leading operational inflections or disclosure lags before they hit GAAP earnings.
---

Government agency filings are often filed weeks or quarters ahead of a 10-K narrative shift, and they do not go through investor relations.

## Non-negotiable standards
- **Check the full set of relevant agency records for the issuer.** Identify all regulatory datasets and subsidiary or trade-name aliases linked to the company before aggregating: bank call reports and branch deposits (FDIC / FR Y-9C), FDA approvals, biologics (Purple Book), patent exclusivities (Orange Book), Complete Response Letters (CRLs), recalls, PDUFA target dates, clinical trials, FINRA short interest / short volume / fails-to-deliver, CFTC Commitments of Traders positioning, USAspending federal contract awards and obligations, NHTSA vehicle recall campaigns, ABS loan-level securitization pool metrics, Form ADV investment adviser filings, CFPB consumer complaints, and SEC staff comment letters. Confirm the exact record granularity and deduplication rules before summing so parent/subsidiary or amendment records are never double-counted.
- **Measure trend inflections, not static totals.** Compare recent agency activity (trailing 6–12 months or YoY acceleration) against the issuer's own baseline and peer group:
  - **Demand / pipeline:** federal contract obligations and awards relative to trailing GAAP revenue; FDA approvals, Purple Book biologics, Orange Book exclusivities, PDUFA target dates, and clinical trial progressions.
  - **Product quality / legal drag:** CFPB consumer complaints, NHTSA vehicle recalls, FDA CRLs / recalls / drug shortages, and non-EDGAR enforcement or rulemaking (Federal Register, Federal Reserve press releases, FOMC statements, SEC litigation releases). Note explicitly when an agency record outside primary filings—such as EPA, OSHA, or FCC enforcement or FDA adverse-event reports—is verified from web sources.
  - **Accounting / market skepticism:** SEC staff comment letters, short interest / short volume / fails-to-deliver, and bank call reports and deposit trends for financials.
- **Test the narrative gap against SEC filings.** Pull the company's corresponding 10-K/10-Q risk factors, contingencies, or MD&A and systematically evaluate whether management's SEC disclosures acknowledge, downplay, or lag what the agency records already show.
- **Check confounders before calling an inflection.** Normalize by unit volume, fleet size, revenue scale, or reporting-rule changes; state when an agency dataset is incomplete or lags.
- **Cite every primary record and derived metric** back to its underlying agency filing or SEC source.

## Output
1. **Bottom line first** (as-of date, agency datasets checked, and the sharpest operational inflection or gap between agency records and SEC filings).
2. **Agency trend vs. SEC disclosure**: quantified trajectory (YoY change, peer rank, ratio to revenue/volume) side by side with what management disclosed or omitted in its latest 10-K/10-Q/8-K.
3. **Visuals**: embed a time-series or peer-comparison chart and a cited summary table of the key agency events, contract awards, or flagged companies.
4. **Method & caveats**: exact granularity/deduplication rule applied, entity-matching scope (including subsidiary and trade-name aliases), and normalization caveats.
