# 11 - Post-exam outcome template

Use this after the MEE2003 MTE is released and checked. This is the local equivalent of a prediction outcome record. It closes the loop without pretending that the current small sample can be scored automatically.

## Paper record

```text
paper_id:
release_date:
course_code:
semester:
marks:
duration:
source_file:
source_hash:
scope_file_version:
```

## Prediction ledger

| Slot | Predicted family | Evidence tag | Direct MTE count | Expected marks shape | Fresh mock item | Actual family | Match status |
|---|---|---|---:|---:|---|---|---|
| A1 |  |  |  |  |  |  |  |
| A2 |  |  |  |  |  |  |  |
| B1 |  |  |  |  |  |  |  |
| C1 |  |  |  |  |  |  |  |

## Family outcomes

| Family | Predicted before paper | Seen in paper | Marks | New operation? | Scope match | Source family? | Action |
|---|---|---:|---:|---|---|---|---|
| Demand and supply |  |  |  |  |  |  |  |
| Elasticity |  |  |  |  |  |  |  |
| Decision making |  |  |  |  |  |  |  |
| Estimation types |  |  |  |  |  |  |  |
| EOQ |  |  |  |  |  |  |  |
| Payback |  |  |  |  |  |  |  |
| ROR |  |  |  |  |  |  |  |
| NPV |  |  |  |  |  |  |  |
| IRR |  |  |  |  |  |  |  |

## Miss and correction record

```text
missed question:
missed family:
was it in scope:
was it in a prior paper:
was it in the current assignment:
was it a new representation:
was it a source or OCR failure:
corrected source:
corrected operation:
files changed:
remaining uncertainty:
```

## Post-paper rules

1. Compare the actual paper with the prediction before changing the recurrence table.
2. Update the source ledger and paper map first.
3. Add a new family only when the actual operation is genuinely new.
4. Do not count a new value set as a new family.
5. Record whether the miss came from scope, source, family extraction, or study allocation.
6. Keep the old forecast visible. Corrections belong beside the original claim.
7. Do not rewrite history to make the forecast look better.
8. Update the ROI order only after the next paper is checked.
