---
name: verify-claim
description: Verify a financial, market, or company claim against primary SEC filings, market prices, and government data by restating it falsifiably, checking definitions and confounders, and returning VERIFIED, REFUTED, PARTIALLY VERIFIED, or UNVERIFIABLE.
---

Verification is not a recap. It proves or disproves a specific claim with primary-source evidence and does not soften a negative result.

## When to use (and not use)
- Use when testing a headline, management assertion, causal claim ("AI raised pharma productivity"), social-media stat, or premise ("why did X cut its dividend?", "did insiders buy $10M?").
- Do not use for broad company valuations or initiation memos (use `/investment-memo`, `/dcf`, or `/red-team`). If a claim is too vague to test, restate the sharpest testable reading up front and say so.

## Workflow
1. **Restate the claim falsifiably:** Name the exact population, metric, time window, and threshold that would prove or disprove it.
2. **Pull the primary record directly:** Check SEC filings (financial statements, footnotes, Form 4 insider transactions, Form 8-K events, and full-text disclosures), market prices, or government agency and macro series before touching web commentary. When the claim spans a population of companies, enumerate the full population and run structured classification and extraction across all matching filings rather than hand-picking examples or counting raw keywords.
3. **Audit definitions and confounders:** Check for the classic finance traps before rendering a verdict:
   - accounting restatements, ticker reuse, stock splits, or share-class differences
   - Form 4 transaction codes (only `P` is an open-market buy; `S` is a sale; `G`/`M`/`A`/trust transfers are not buys)
   - non-GAAP add-backs vs. GAAP, or membership-fee vs. net-sales margin bases
   - confounders that break causality (a blockbuster product like GLP-1s, M&A, divestitures, COVID base effects, survivorship bias, or missing spend disclosures)
4. **Cite every filed number, passage, and calculation** directly to its primary filing, regulatory record, or market series.
5. **Render one verdict:**
   - `VERIFIED`: Primary evidence confirms the claim within its stated scope, with no disqualifying confound.
   - `REFUTED`: Primary evidence contradicts the claim, or the premise is false (e.g., a dividend raise called a cut, or no statistically meaningful effect against controls).
   - `PARTIALLY VERIFIED`: The headline number holds only under narrow definitions, or directionally holds while the causal link fails.
   - `UNVERIFIABLE`: Primary filings and government records do not disclose the required variable (e.g., private customer spend); state the exact missing variable and surface the strongest verifiable evidence that does exist.

## Guardrails
- Never stack unverified guesses into a fake-precision ratio to avoid returning `UNVERIFIABLE`.
- Do not soften `REFUTED` or `UNVERIFIABLE`: a clean negative verdict saves the reader from a bad decision.

## Output
Open with the verdict label (`VERIFIED`, `REFUTED`, `PARTIALLY VERIFIED`, or `UNVERIFIABLE`), the restated falsifiable claim, and the one-paragraph bottom line (as-of date). Follow with a cited evidence table or chart (embedded visual when comparing a distribution or group), the confounders and definitions checked, and what the primary record actually supports.
