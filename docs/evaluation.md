# Measuring material change detection

[Implementation plan](implementation-plan.md) · [Architecture and workflow](architecture.md)

Measure whether TenderLens catches changes that affect supplier action. All counts below are collection targets or examples. No benchmark has been run yet.

## Build a reference dataset

1. Find 10–15 original and amendment pairs through [GeM bid listings](https://bidplus-global.gem.gov.in/). Aim for 40–75 material changes within the selected category. Report actual coverage if fewer pairs are available.
2. Record bid ID, source URLs, retrieval date, document hashes and amendment order. Verify that each amendment belongs to the original. Keep private uploads out of the dataset and check redistribution rights before committing PDFs.
3. Group related documents by bid and assign about 60% of bids to development and 40% to held-out testing. Keep near-duplicate bid families together.
4. Read both PDFs before viewing system predictions. Label one row per independent obligation change. Record unchanged examples and unclear cases separately. Recheck labels against the cited pages.
5. Keep 15–20 synthetic edge cases in a separate regression suite. Never combine their scores with public-document results.

## Label format

Illustrative row for a changed deadline. Use null for the absent side of an addition. For a withdrawal retain the original requirement and the amendment quote explicitly withdrawing it.

```json
{
  "pairId": "example-01",
  "scope": "whole-bid",
  "key": "submission_deadline",
  "type": "MODIFIED",
  "oldValue": "2027-01-15",
  "newValue": "2027-01-22",
  "original": { "page": 1, "quote": "Bid end date 15-01-2027" },
  "amendment": { "page": 2, "quote": "Bid end date extended to 22-01-2027" },
  "expectedAction": "UPDATE_DUE_DATE"
}
```

## Scoring rules

Freeze the engine configuration, model version and matching thresholds before testing. Compare a text-diff baseline, rule-only extraction and the hybrid engine on the same pairs. Convert baseline edits into candidate obligation changes using a documented fixed mapping. Report raw text edits separately if that mapping is unavailable.

- Match predictions one-to-one by pair, scope, obligation key, change type and applicable normalized values. Include operators, units and time periods where material.
- A correct prediction counts as a true positive (TP). An unmatched or duplicate prediction counts as a false positive (FP). An unmatched labelled change counts as a false negative (FN).
- Score automatic results before reviewer corrections. A deferred true change remains a miss for automatic recall. Report review volume and post-review results separately. Include failed analyses in coverage and count their missed labels.
- Report precision as TP / (TP + FP), recall as TP / (TP + FN) and F1 as 2TP / (2TP + FP + FN). Mark zero denominators as undefined.
- For correctly detected changes, count how often all required page references and quotes are correct. Separately count correct checklist actions against all labelled actions.

Report counts by category, high-priority misses, failed documents and processing time. Include the commit and dataset version. Avoid generalizing from a small sample to all GeM tenders.

## Minimum regression cases

| Input | Expected result |
| --- | --- |
| INR 10 lakh rewritten as INR 10,00,000 | No material change |
| Only the submission deadline changes | Other original requirements remain active |
| New mandatory OEM authorization | One new task with amendment evidence |
| ISO requirement explicitly waived | Withdraw task and preserve its history |
| RAM increased for lot 2 only | Reopen only the affected completed task |
| Ambiguous clause reference | Require review before applying |
| Unsupported quote or unreadable page | Flag missing evidence and avoid a clean result |
