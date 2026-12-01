# 17 - Research-backed MTE selection method

Audit pass: 2026-09-25
Goal: maximize next-MEE2003 skeleton precision with at most 30 questions.

## 1. Research inputs

The web search used Parallel Search after Exa returned a free-tier 429 and the generic web-search backend had no configured key. The research is method evidence, not evidence that a particular MEE2003 question will appear.

### Official examination format

The Manipal University Jaipur examination page links the examination handbook and describes the institution's examination process. The handbook search result states a 1 hour 30 minute MTE duration and a 3 hour ETE duration for the cited academic year. The current MEE2003 course notice is still the controlling source for marks and section split.

Source: [MUJ Examination page](https://jaipur.manipal.edu/examination.php)

### Quality and diversity selection

The MAAT adaptive-testing paper separates question quality, knowledge diversity, and concept importance. It selects a question set by choosing the item with the largest marginal increase in concept coverage. That is a better fit here than frequency-only ranking because the goal is a compact study bank, not a model trained on student responses.

Source: [Quality meets Diversity, arXiv:2101.05986](https://arxiv.org/abs/2101.05986)

### Diminishing returns and submodular selection

The submodular subset-selection literature gives a mathematical reason for a plateau: after a set already covers the important concepts, additional items usually add less marginal value. Greedy selection is the practical method when a full optimizer is unnecessary.

Source: [Submodularity in Data Subset Selection and Active Learning, PMLR](https://proceedings.mlr.press/v37/wei15.html)

### Calibration limits

Calibration research says a probability is reliable only when predicted confidence matches observed outcome frequency. It also warns that low calibration error does not guarantee high accuracy. With only three direct MTE papers and no student response data, a trained or conformal probability model would be false precision.

Source: [Understanding Model Calibration, arXiv:2501.19047](https://arxiv.org/html/2501.19047v1)

## 2. Method applied to MEE2003

The selection method is a weighted greedy set cover with evidence tiers:

```text
score(item) =
  4 x new shape coverage
+ 3 x direct MTE recurrence
+ 2 x mark centrality
+ 2 x source authority
+ 1 x meaningful mutation
+ 1 x concept fusion
- redundancy penalty
```

### Hard constraints

1. Cover all five user syllabus blocks.
2. Cover all 18 currently identified core shape IDs.
3. Keep EOQ, demand and tax, IRR, elasticity, and decision elements.
4. Keep the six estimation families and the five capital-budgeting families.
5. Add fusions only when they match a plausible setter slot.
6. Stop when the next item adds no new shape, mutation, trap, or mark role.

### Evidence weights

- Direct MTE D1, D2, D3: highest assessment weight.
- Current assignment and current lecture: highest scope and method weight.
- ETE, make-up, and re-sessional: variant weight only.
- Authored mutation: useful only when it changes a condition, direction, representation, or fusion.
- Exact wording or constants: not required for a selected skeleton.

## 3. Change made in the 30-question release

The previous Q30 was payback plus NPV, which had no direct MTE family match.

It was replaced with the D3 B5 fusion:

- demand and supply with tax
- consumer price and seller price
- tax revenue
- income elasticity and classification

This is a direct MTE-shaped fusion, not a generic generated item. The change raises direct MTE family coverage from 16 of 30 to 17 of 30, or 56.7 percent.

The individual payback, ROR, NPV, and IRR questions remain in the bank, so removing that integration prompt does not remove any capital-budgeting skeleton.

## 4. New direct-MTE match

- Strong 3/3 families: Q01, Q02, Q16, Q29.
- Moderate 2/3 families: Q09, Q25.
- Single-paper or partial matches: Q04, Q05, Q07, Q08, Q10, Q12, Q17, Q18, Q19, Q20, Q30.
- No direct MTE family: Q03, Q06, Q11, Q13, Q14, Q15, Q21, Q22, Q23, Q24, Q26, Q27, Q28.

The 13 no-direct questions are syllabus and secondary-family closure, not failed predictions.

## 5. Why not use a more complex model

A learned model would need more independent events and preferably student response data. With three direct MTE papers, a neural model, IRT, conformal interval, changepoint detector, or Fourier model would mostly encode assumptions and create a polished but weakly supported output.

The best method for this corpus is therefore:

```text
scope firewall
-> direct-paper event ledger
-> operation-level skeleton extraction
-> M0-M4 mutation map
-> weighted greedy set cover
-> direct-paper recurrence audit
-> expected-mark planning
-> timed mock
-> post-exam outcome update
```

## 6. Final forecast from the optimized 30

- Direct MTE family match: 17 of 30 selected questions.
- Strong repeated families: EOQ and demand-supply with tax.
- Secondary repeated families: decision making, elasticity, estimation, IRR.
- Practical direct-paper core-mark coverage: about 20 to 26 marks if the next paper resembles D1 to D3.
- Exact question-text prediction: no defensible high probability.
- Next-data priority: a current MEE2003 MTE paper or official marking scheme, not more cosmetic M0 questions.

## 7. Research limitation

The public search did not find a direct MEE2003 MTE paper or a current official course-specific blueprint. The public MEE2001 and ME2001 results are secondary course-family evidence. The local direct papers remain the strongest source, and the web research improves the selection method, not the historical sample size.
