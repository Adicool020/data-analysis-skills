---
name: data-cleaning-checklist
description: "Clean a dataset without silently changing what it says."
---

# Data Cleaning Checklist

Clean a dataset without silently changing what it says.

## Workflow

1. Profile columns first: types, missing rates, duplicates, outliers.
2. Fix encoding and date formats before any analysis.
3. Document every row you drop and why.
4. Keep the raw file untouched; clean in a separate, repeatable step.
5. Re-run totals before and after cleaning to catch accidental loss.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Handle personal data with care: minimize, anonymize before sharing, and never publish raw records you do not have rights to share.
- Document what was actually done, with dates and versions, so results stay reproducible.
