---
name: sql-query-safety
description: "Write SQL that answers the question without scanning the world."
---

# Sql Query Safety

Write SQL that answers the question without scanning the world.

## Workflow

1. Filter early and check the execution plan on large tables.
2. Join on keys you have verified are unique where you assume they are.
3. Use explicit column lists instead of SELECT * in shared queries.
4. Wrap exploratory updates in a transaction you can roll back.
5. Compare row counts before and after joins to spot fan-out.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Handle personal data with care: minimize, anonymize before sharing, and never publish raw records you do not have rights to share.
- Document what was actually done, with dates and versions, so results stay reproducible.
