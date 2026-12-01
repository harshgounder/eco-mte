# 14 - Bank saturation recheck

Audit pass: 2026-09-25
Question: after how many questions does prediction improve, plateau, or become mostly cosmetic?

## 1. The key distinction

A larger question bank does not directly raise the probability of an exact paper question. It raises the chance that the learner's bank contains the operation family needed for a question that actually appears.

So there are two different curves:

- **Exact-question prediction:** does not approach 100 percent just because the bank has 50 or 100 prompts.
- **Skeleton or operation coverage:** rises quickly, then plateaus once every known family and meaningful mutation is represented.

## 2. What the current corpus contains

The pattern atlas names 18 core shape IDs:

1. DS-01 demand equal to supply
2. DS-02 tax wedge, consumer price, seller price, tax revenue
3. EL-01 elasticity definition and classification
4. EL-02 point or arc elasticity
5. EL-03 income, cross, or promotional elasticity
6. DM-01 decision elements
7. DM-02 decision process and programmed versus non-programmed decisions
8. ES-01 ROM, budget, and definitive estimates
9. ES-02 analogous, parametric, and bottom-up estimates
10. EOQ-01 basic EOQ
11. EOQ-02 current-policy comparison
12. EOQ-03 orders per year and cycle time
13. EOQ-04 discount feasibility
14. CAP-01 simple payback
15. CAP-02 uneven payback
16. CAP-03 NPV
17. CAP-04 IRR
18. CAP-05 ROR or return comparison

The questions-only release contains representatives for all 18, plus extra mutations, integration items, and error traps. That is why 30 is already a practical plateau for the currently known source families. The older source bank contains 36 prompts because it also holds six optional variants.

## 3. Coverage curve

The percentages below mean coverage of identified operation families, not exact-question probability.

| Bank size | What it can reasonably cover | Planning family coverage | Marginal value |
|---:|---|---:|---|
| 0 to 5 | A few recall and numerical skeletons | 15 to 30 percent | Very high, but narrow |
| 6 to 10 | EOQ, equilibrium, elasticity, and basic decision items | 40 to 60 percent | High |
| 11 to 18 | All 18 named core shape IDs if selected deliberately | 75 to 90 percent | High, this is the main build |
| 19 to 24 | Adds uneven payback, NPV, full estimation, cross elasticity, and decision process | 85 to 95 percent | Medium to high |
| 25 to 30 | Adds fusions, reverse directions, discount checks, and known traps | 90 to 97 percent of the known operation space | Low to medium, mostly execution value |
| 31 to 50 | More constants, more wording, more arithmetic, and tail insurance | 91 to 98 percent | Low for prediction, useful for speed |
| 51 to 100 | Mostly additional representations and secondary-paper variants | 92 to 99 percent | Very low unless a new family appears |

The upper percentages are planning bands. They are not measured next-paper probabilities and do not include the unresolved image-only sources.

## 4. The practical answer

- **Near 100 percent exact questions:** no defensible bank size. Even 50 questions should be treated as below 5 percent exact-question prediction with the current data.
- **All currently identified core skeletons:** about 18 deliberately chosen questions can represent the 18 named shape IDs.
- **Safe, exam-ready syllabus closure:** about 24 to 30 meaningful questions, because one question cannot always test every condition or marking form.
- **Useful plateau:** 30 questions for family coverage, then add items only for traps, timing, or a newly observed mutation.
- **50 questions:** useful as speed and error insurance, not as a meaningful jump in family prediction.

## 5. Which items should remain in the core bank

The highest-value core set is:

### EOQ

- Basic EOQ.
- Current-policy versus EOQ cost.
- Orders per year and cycle time.
- Quantity discount feasibility.
- Reorder point and inventory-cycle interpretation.

### Demand and supply

- Original equilibrium.
- Tax wedge.
- Consumer price versus seller price.
- Tax revenue.
- Subsidy mutation.
- Fused income-elasticity item.

### Elasticity

- Price elasticity definition.
- Point or arc calculation.
- Elastic and inelastic classification.
- Income elasticity.
- Cross elasticity and substitute or complement interpretation.
- Promotional elasticity as syllabus breadth.

### Decision making

- Seven key elements.
- Scarcity and opportunity cost.
- Marginal analysis.
- Rational process.
- Programmed versus non-programmed decisions.

### Estimation

- ROM, budget, and definitive.
- Analogous.
- Parametric.
- Bottom-up.
- Accuracy, information level, and project stage.

### Capital budgeting

- Even payback.
- Uneven payback with cumulative table.
- Simple ROR.
- NPV sign and project comparison.
- IRR interpolation and decision.
- NPV versus IRR interpretation.
- Capital-budgeting fusion.

## 6. What should not drive bank growth

Do not add an item merely because it changes:

- ₹100 to ₹120;
- year 1 to year 2;
- a product name;
- a register or variable name;
- wording without changing the operation;
- an answer value without changing the method.

Those are speed drills. They belong in a practice bank, not in a prediction ledger.

## 7. What would move the plateau

The bank plateau can move only when new evidence changes the operation map:

1. A current MEE2003 MTE paper appears.
2. A current marking scheme reveals a new section slot.
3. A source check reveals a new family inside an existing shape.
4. A visual slide or image-only problem reveals a different operation.
5. The instructor expands or narrows the syllabus.
6. A new paper shows a meaningful mutation, not just fresh constants.

Without one of these changes, going from 30 to 50 questions mostly improves execution confidence, not prediction confidence.

## 8. Final saturation verdict

- **18 questions:** minimum representative coverage of the 18 currently named core skeletons.
- **24 to 30 questions:** practical syllabus and MTE-family plateau.
- **50 questions:** speed, trap, and error-repair bank, not a new prediction tier.
- **Exact-question probability:** remains low and does not become near 100 percent through bank size alone.
