---
name: spreadsheet-formula-audit
description: "Audit a spreadsheet before trusting its totals."
---

# Spreadsheet Formula Audit

Audit a spreadsheet before trusting its totals.

## Workflow

1. Trace precedents for every headline number.
2. Search for hard-coded values hiding inside formulas.
3. Check ranges after sorting or inserting rows.
4. Test edge cases: zero, blank, and negative inputs.
5. Lock formula cells and leave input cells clearly marked.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Handle personal data with care: minimize, anonymize before sharing, and never publish raw records you do not have rights to share.
- Document what was actually done, with dates and versions, so results stay reproducible.
