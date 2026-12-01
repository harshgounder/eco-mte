# 06 - MTE strict filter and prediction contract

Audit pass: 2026-09-25
Purpose: prevent ETE, make-up, older-code, and OCR-derived topics from being presented as current MEE2003 MTE facts.

## 1. Evidence ranking

1. User-supplied MEE2003 syllabus.
2. Current MEE2003 registry and current uploaded material.
3. Direct 30-mark Engineering Economics MTE papers, with the code mismatch stated.
4. Solved re-sessional twin for a direct paper.
5. Other 30-mark re-sessionals.
6. ETE and make-up papers.
7. External textbooks, websites, and question banks.

A lower layer can suggest a variant. It cannot redefine the user scope.

## 2. Direct MTE filter

| Shape | Direct MTE status | Core syllabus status | Treatment |
|---|---|---|---|
| Demand and supply equilibrium | 3 of 3 | In | Core S band |
| Tax wedge and seller price | 3 of 3 | In | Core S band |
| EOQ | 3 of 3 | In | Core S band |
| Elasticity | 2 of 3 | In | Core S band, formula and interpretation |
| Decision elements | 2 of 3 | In | Core S band |
| IRR | 2 of 3 | In | Core S band |
| Complementary goods | 2 of 3 | In, under demand and supply family | Core A or S recall |
| Estimation types | 1 of 3 | In | Core A band, syllabus protection |
| Payback | 1 of 3 | In | Core A band |
| NPV | 0 of 3 exact | In | Core A band, current teaching evidence |
| Break-even and margin | 2 of 3 | Outside user list | Tail insurance |
| Financing or sinking fund | 2 of 3 adjacent | Outside user list | Tail insurance |
| PERT | 1 of 3 | Outside user list | Tail insurance |
| Risk and depreciation detail | Mostly ETE or re-sessional | Outside user list | Optional only |

## 3. What the strict filter changes

- The 80-mark ETE and make-up papers do not define the 30-mark MTE slot structure.
- A topic with high ETE frequency is not automatically an MTE priority.
- A solved re-sessional can validate an answer path, but its duplicate question set is not a new recurrence count.
- Older-code MEE2001 or ME2001 papers are subject analogues, not current MEE2003 authority.
- A historical MTE item outside the user syllabus stays visible as a scope signal, but it does not silently enter the core bank.

## 4. Prediction language

Allowed:

- "Observed in 3 of 3 direct MTE papers."
- "Current syllabus item with one direct MTE instance."
- "MTE-observed tail outside the supplied syllabus."
- "Likely study priority based on recurrence, centrality, and mark shape."
- "Open source conflict."

Not allowed:

- "The question will appear."
- "90 percent likely" from three papers.
- "All 30 marks are covered" from per-family counts.
- "NPV is not in the MTE" merely because it is absent from the three-paper set.
- "No external source exists" when external search was not run.

## 5. Small-sample calibration

The direct MTE set has three distinct papers. A family count of 3 of 3 is a strong descriptive signal, not a calibrated probability. The 95 percent interval for a small binary sample remains wide. Use the counts to order study time, not to promise outcomes.

A practical expected-marks approach is better:

- Core high-return families: EOQ, demand and supply plus tax, elasticity, decision elements, IRR.
- Core syllabus closure: estimation types, payback, NPV.
- Tail: break-even, financing, PERT, sinking fund, risk.

## 6. Falsification tests

The forecast should be downgraded if any of these occur:

1. The current MEE2003 instructor publishes a different scope boundary.
2. A new current MEE2003 MTE uses a different section format.
3. The older-code paper family is not considered by the current examiner.
4. EOQ is removed from the current assignment or lecture sequence.
5. A source check changes a paper value or operation.
6. A new paper shows that a currently tail topic is no longer sampled.

## 7. Final prediction contract

The eco forecast is a preparation intelligence product first:

- protect the five user syllabus blocks;
- drill the direct MTE core operations;
- keep a small, labelled tail for historical MTE spillover;
- generate a fresh mock with a simulation label;
- keep all source conflicts visible;
- do not turn a descriptive count into a percentage.
