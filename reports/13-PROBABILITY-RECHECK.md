# 13 - Probability and expected-marks recheck

Audit pass: 2026-09-25
Question: how much of the next MTE can be predicted, and with what probability?

## 1. The honest answer

The forecast can predict operation families and paper shape. It cannot predict the exact wording or constants with useful confidence.

The best current statement is:

- The MEE2003 paper is likely to use the same broad 30-mark, compulsory, A/B/C shape, but the current official notice has not been added.
- If the older Engineering Economics MTE family transfers, the bank covers roughly 20 to 26 marks of operation families, with a planning midpoint near 22 to 23 marks.
- The family-presence midpoint for the strongest core families is 0.80 after weak-prior smoothing, but the interval is very wide because only three direct papers exist.
- Exact question text or exact numerical values: below 0.05 as a planning estimate. This is not a measured probability.

These are preparation estimates, not promises.

## 2. What was rechecked

- All 25 direct MTE question blocks: D1 8, D2 9, D3 8.
- Re-sessional duplicate R1 was not counted as an independent event.
- ETE and make-up papers were not used for direct MTE frequencies.
- The current user syllabus remained the scope authority.
- The source audit and adversarial report were checked for known OCR and code-identity conflicts.
- The authored mock and bank arithmetic were recomputed locally.

## 3. Small-sample family probability method

For a family seen in `k` of `n = 3` direct MTEs, use a weak Laplace-smoothed planning estimate:

```text
p_plan = (k + 1) / (n + 2)
```

This prevents 3 of 3 from becoming a fake 100 percent. The intervals below are approximate 90 percent intervals from the corresponding small-sample posterior. They are intentionally wide.

| Family | Direct count | Planning midpoint | Approx. 90 percent interval | Current treatment |
|---|---:|---:|---:|---|
| Demand and supply equilibrium and tax | 3/3 | 0.80 | 0.47 to 0.99 | Core priority |
| EOQ | 3/3 | 0.80 | 0.47 to 0.99 | Core priority |
| Elasticity | 2/3 | 0.60 | 0.25 to 0.90 | Core priority |
| Economic decision making | 2/3 | 0.60 | 0.25 to 0.90 | Core priority |
| IRR | 2/3 | 0.60 | 0.25 to 0.90 | Core priority |
| Complementary goods recall | 2/3 | 0.60 | 0.25 to 0.90 | Core recall |
| Estimation types | 1/3 | 0.40 | 0.10 to 0.75 | Syllabus closure |
| Payback | 1/3 | 0.40 | 0.10 to 0.75 | Syllabus closure |
| Exact NPV item | 0/3 | 0.20 | 0.01 to 0.53 | Required, paper weight unknown |
| Break-even and margin | 2/3 | 0.60 | 0.25 to 0.90 | Tail, current-scope risk |
| PERT | 1/3 | 0.40 | 0.10 to 0.75 | Tail, current-scope risk |

The tail rows describe historical MTE evidence. They do not mean the topics belong in the current MEE2003 syllabus.

## 4. Expected marks covered by the core bank

For each direct paper, count only marks belonging to the user syllabus, not the historical tail:

| Paper | Core marks in the paper | Core operation families |
|---|---:|---|
| D1 March 2024 | 22 | Related goods, elasticity, demand and tax, EOQ |
| D2 November 2025 | 20 | Equilibrium, payback, decision elements, demand and tax, IRR, EOQ |
| D3 February 2026 | 26 | Scarcity, related goods, decision, estimation, demand and tax, elasticity, EOQ, IRR |
| Mean | 22.7 | Direct-paper average |

This is the cleanest empirical statement available. The direct papers have a core-mark range of 20 to 26. A current MEE2003 paper may differ because of the code mismatch, the current syllabus, or a new examiner.

### Planning range

- Similar-paper case: 20 to 26 core marks covered.
- Conservative transfer case: 16 to 20.
- Higher-coverage case if the current paper resembles D3: 24 to 27.
- Full 30-mark family coverage: possible in the upper case, but not a base forecast.

The earlier 20 to 26 statement is therefore supported by the direct-paper core-mark calculation. It should not be read as a claim that 20 to 26 marks are guaranteed.

## 5. Probability of a score threshold

There is no student response data, solve-time data, or current MEE2003 mock result. A score probability would mostly reflect assumptions about your execution, not paper prediction.

If the priority bank is mastered and execution is clean, a planning distribution is:

| Conditional outcome | Planning range | Why |
|---|---:|---|
| Cover or solve at least 20 marks | 55 to 75 percent | Core family floor is strong, but code and source transfer risk remain |
| Cover or solve at least 24 marks | 30 to 50 percent | Requires a D3-like mix or strong execution |
| Reach 27 or more | 10 to 25 percent | Needs multiple strong families and little time loss |
| Reach a perfect 30 | 2 to 8 percent | Exact coverage, clean arithmetic, and timing all have to align |

These ranges are conditional planning bands, not measured exam probabilities. A timed closed-book mock should replace them after one attempt.

## 6. Full-paper family-set probability

Do not multiply the family midpoints. The topics compete for a fixed number of marks, and a paper can include a new mutation inside a known family.

Planning judgment for the full family set:

- Full core family set appearing together: roughly 10 to 20 percent.
- Most of the core floor appearing, with one or two families missing: roughly 45 to 65 percent.
- A paper dominated by the syllabus but with a different section layout: still possible.

These are scenario ranges, not fitted probabilities.

## 7. Exact-question prediction

The current corpus gives no defensible exact-question probability.

- Exact wording: effectively unknown.
- Exact constants: unknown.
- Same equation family with changed values: high transfer value, but not a repeat probability.
- Same operation, new representation: useful preparation, not a prediction guarantee.

A generated mock should be used for timing and retrieval practice, not as evidence of a leaked paper.

## 8. Main probability reducers

1. Current MEE2003 scope notice is missing.
2. The direct papers use older course codes.
3. D2 has source-value conflicts.
4. D1 has damaged equations in the conversion.
5. Three EOQ scans are image-only.
6. NPV has syllabus support but no clean direct-MTE example.
7. Historical MTE tail topics show that the older paper scope was broader than the current user list.
8. No student performance or timing data exists.

## 9. Final forecast

If the question is, “Which operation families should I prepare first?”, the answer is clear:

1. EOQ.
2. Demand and supply with tax, consumer price, seller price, and revenue.
3. IRR interpolation and decision.
4. Elasticity.
5. Economic decision elements.
6. Estimation types, payback, and NPV as syllabus closure.
7. Break-even, financing, PERT, sinking fund, and risk only as tail insurance.

If the question is, “What exact questions will appear?”, the honest answer is that the current evidence does not support a useful exact-question probability.
