# 15 - Thirty-question selection audit

Audit pass: 2026-09-25
Purpose: convert the existing source bank into an exact 30-question questions-only release.

## 1. Count correction

`banks/MTE-HIGH-YIELD-30.md` actually contains 36 prompts, not 30:

- Demand, supply, and elasticity: 8
- Economic decision making: 5
- Estimation types: 5
- EOQ: 6
- Payback, ROR, NPV, and IRR: 8
- Integration drills: 4

Total: 36.

The new questions-only file selects exactly 30 of these prompts. The six omitted prompts remain in the source bank and notes, but they do not enter the first 30-question set.

## 2. Selection rule

A prompt enters the 30-question set when it does at least one of these:

1. maps to a direct MTE family;
2. protects a required user-syllabus block;
3. represents a distinct operation or meaningful mutation;
4. repairs a known high-cost error;
5. tests a likely fused question shape.

A prompt is omitted when it is mostly a repeat, a simple wording swap, or a low-MTE concept already covered by a stronger prompt.

## 3. Selected distribution

| Block | Selected count | Coverage |
|---|---:|---|
| Demand and supply | 3 | Equilibrium, tax, subsidy |
| Elasticity | 5 | Definition, price, income, cross, interpretation |
| Economic decision making | 3 | Seven elements, engineering importance, programmed versus non-programmed |
| Estimation types | 4 | ROM, budget, definitive, analogous, parametric, bottom-up |
| EOQ | 6 | Formula, current policy, cycle time, discount, reorder point |
| Capital budgeting | 7 | Payback, ROR, NPV, IRR, comparison, NPV versus IRR |
| Integration | 2 | Demand-supply plus tax, and tax plus income elasticity |
| **Total** | **30** | All currently named core shape IDs represented |

## 4. Six omitted prompts and reasons

| Omitted prompt | Reason |
|---|---|
| DM-04 rational nine-step process | Covered conceptually by DM-01 and DM-02; lower direct-MTE weight |
| DM-05 trade-off identification | Very short concept, already inside DM-01 and DM-02 |
| ES-05 ROM selection | Repeats the ROM part of ES-01 without a new operation |
| CAP-07 even-flow IRR | CAP-04 already tests IRR interpolation and decision |
| INT-02 EOQ discount integration | Repeats EOQ-04 and EOQ-05 |
| INT-04 marginal-analysis explanation | Covered by decision elements and the assignment source |

## 5. Coverage check against the 18 named shapes

| Shape family | Covered by selected questions |
|---|---|
| DS-01, DS-02 | Q01, Q02, Q29 |
| EL-01 to EL-03 | Q04 to Q06 |
| DM-01, DM-02 | Q09, Q10, Q11 |
| ES-01, ES-02 | Q12 to Q15 |
| EOQ-01 to EOQ-04 | Q16 to Q21 |
| CAP-01 to CAP-03 | Q22 to Q24 |
| CAP-04 | Q25 |
| CAP-05 | Q26, Q27 |
| Integration mutations | Q29, Q30 |

## 6. What remains outside the 30

- Full rational decision process, kept in the source notes.
- EOQ discount integration duplicate, kept as optional speed practice.
- Even-flow IRR variant, kept for extra arithmetic practice.
- Historical MTE tail questions, kept outside the questions-only core.
- Image-only EOQ questions, still unresolved and not invented.

## 7. Release rule

The questions-only file is a study instrument, not an answer source. It must contain no solution cues, answer values, source explanations, or confidence labels inside the prompt list.
