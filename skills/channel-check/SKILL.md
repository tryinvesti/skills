---
name: channel-check
description: Run a cross-SEC ecosystem channel check across all public filers mentioning a company, product, or theme, separating actual customers, suppliers, partners, investors, competitors, and generic risk mentions, and surfacing defections, dependencies, or supply constraints.
---

A channel check earns its keep by enumerating the public record, not guessing a shortlist of famous tickers from memory.

## Non-negotiable standards
- **Enumerate, never hand-pick.** Search across all relevant SEC filings (Form 10-K, 10-Q, 8-K, 20-F, 6-K, S-1, and 424B4) over a meaningful window (at least 18–24 months unless asked narrower). Search both the company name and key product or brand names so disclosures that name only the product are not missed.
- **Two-tier triangulation (Confirmed vs. Inferred).** Keep hard disclosures strictly separate from probabilistic inference:
  - **Tier 1 (Confirmed):** Public filers explicitly naming the target or product, classified into operational customer/integrator, commercial partner/reseller/infrastructure supplier, investor/strategic holder, competitor, generic risk/litigation mention, or false positive (for example, an individual sharing a product's first name).
  - **Tier 2 (Indirect / Probabilistic, when direct disclosures are sparse):** When the target does not disclose customers or suppliers (private companies, recent IPOs, B2B software, upstream components), also sweep indirect ecosystem signals—host/marketplace platforms, upstream dependencies, and vertical buyers—scoring likely indirect counterparties with an explicit confidence level and supporting passage evidence. Label Tier 2 explicitly as inferred probability and never mix it into Tier 1 confirmed counts.
- **Verify the sharp hits.** Read the full filing passage on every high-signal disclosure—customer defections, regulatory or supply-chain designations, contract sizes, seat or rollout counts, custom-silicon substitution, or single-source dependencies—and never bury a material defection or risk at the bottom.
- **Join to financials where it sharpens the point.** For verified customers, suppliers, or competitors, pull standardized financial metrics (such as capital expenditures, revenue, or R&D expense) and market scale to contextualize spend and exposure. Deduplicate per reporting entity and flag obvious confounders before comparing metrics across counterparties.
- **Cite every filing passage and derived calculation** to its primary source.

## Output
1. **Bottom line first** (as-of date, exact filing corpus and date range searched, total distinct public filers found, role breakdown, and the 1–3 sharpest non-obvious signals).
2. **Material signals & red flags** (defections, supply-chain/regulatory risks, concentration, substitution, or major confirmed rollouts—each with the exact filing passage cited).
3. **Ecosystem visuals**: embed a horizontal bar breakdown chart and a cited sortable summary table of verified counterparties, their role, filing date, and exact disclosure.
4. **Scope & gaps**: what the search covered, false positives excluded, and what public filings do not disclose (such as private customers or undisclosed contract spend).
