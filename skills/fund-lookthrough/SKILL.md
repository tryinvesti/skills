---
name: fund-lookthrough
description: Look through ETFs, mutual funds, 13F hedge funds, BDCs, or money market funds to analyze what their actual underlying holdings earn, disclose, and risk in primary SEC filings, separating true fundamental exposure from fund labels or marketing themes.
---

A fund's name and fact sheet describe its marketing; its holdings joined to the underlying issuers' SEC filings reveal what investors actually own.

## Non-negotiable standards
- **Pull the real holdings first.** Use Form N-PORT monthly/quarterly portfolio holdings for ETFs and mutual funds, Form 13F institutional holdings (from the latest complete reporting quarter) for institutional managers, Form N-MFP holdings (deduplicating feeder/master fund double-counting) for money market funds, or the latest Schedule of Investments for BDCs. State the exact holdings as-of date and total portfolio weight covered.
- **Map holdings cleanly to issuers.** Resolve security identifiers (CUSIPs/ISINs) to underlying issuer entities so financial statements and filings join cleanly without dropping share classes or double-counting.
- **Evaluate the underlying companies' primary evidence, not just tickers.** Combine portfolio weights with:
  - Underlying standardized financial statements and market prices for weight-adjusted valuation, revenue growth, margins, leverage, and profitability.
  - Underlying qualitative disclosures from each holding's latest 10-K, 10-Q, or 20-F to evaluate *true* exposure to the theme in question (for example, actual AI revenue and monetization vs. boilerplate mentions, China or tariff exposure, single-source supply risk, or pricing power).
- **Surface concentration, overlap, and label-vs-reality gaps.** Report top-10 concentration, cross-fund overlap when comparing multiple funds, and the share of portfolio weight sitting in holdings that genuinely match the stated theme versus tangential or hype-only names.
- **Cite every holding, filing passage, and derived metric** to its primary source.

## Output
1. **Bottom line first** (as-of holdings date, funds covered, and the sharpest gap between the fund's label and what its underlying holdings actually earn or disclose).
2. **Look-through breakdown**: weight-adjusted exposure tiers (confirmed core exposure vs. indirect/partial vs. non-core/hype), weighted fundamentals, and cross-fund overlap where comparing funds.
3. **Visuals**: embed a look-through comparison chart and a cited sortable summary table of the largest underlying positions with portfolio weight, calibrated exposure tier/classification, key financial metric, and primary filing evidence.
4. **Scope & gaps**: holdings coverage percentage, foreign or private positions outside SEC filings, and the reporting lag between the holdings date and today.
