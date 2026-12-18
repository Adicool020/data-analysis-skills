---
name: reproducible-notebooks
description: "Make notebooks another person can rerun and trust."
---

# Reproducible Notebooks

Make notebooks another person can rerun and trust.

## Workflow

1. Run all cells top to bottom before sharing; no hidden state.
2. Pin library versions and note the data snapshot date.
3. Separate loading, cleaning, analysis, and plotting sections.
4. Seed randomness so results repeat exactly.
5. State conclusions and limitations in plain language at the end.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Handle personal data with care: minimize, anonymize before sharing, and never publish raw records you do not have rights to share.
- Document what was actually done, with dates and versions, so results stay reproducible.
