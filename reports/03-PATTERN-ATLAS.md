# 03 - MTE pattern and shape atlas

Audit pass: 2026-09-25
Direct evidence set: D1, D2, and D3 from `01-PAPER-ANALYSIS.md`.

## 1. Counting rule

A question is counted by its operation, not its wording. A new value set with the same formula is a surface reskin. A new operation, direction, condition, representation, or decision target is a meaningful transfer.

## 2. Core shape table

| Shape ID | Canonical shape | Direct MTE evidence | Source depth | Priority |
|---|---|---:|---|---|
| DS-01 | Set demand equal to supply | D1 B2, D2 B2, D3 B5 | High | S |
| DS-02 | Tax wedge, consumer price, seller price, tax revenue | D1 B2, D2 B2, D3 B5(i) | High | S |
| EL-01 | Elasticity definition and classification | D1 B1 | High | S |
| EL-02 | Point or arc elasticity calculation | D1 B3, D3 B5(ii) | Medium, one source equation warning | S |
| EL-03 | Income, cross, or promotional elasticity | D3 B5(ii), lecture 7 | Medium | A |
| DM-01 | Key elements of decision making | D2 B1, D3 A1 and A3 | High | S |
| DM-02 | Decision process or programmed versus non-programmed | Lecture 8-9 and deck | Medium | A |
| ES-01 | ROM, budget, and definitive comparison | D3 B4 | High | A |
| ES-02 | Analogous, parametric, and bottom-up comparison | ETE and lecture deck, no direct MTE count | Medium | B |
| EOQ-01 | Basic EOQ formula | D1 C1, D2 C2, D3 Q6 | High | S |
| EOQ-02 | EOQ with current-policy cost comparison | D1 C1 | High | S |
| EOQ-03 | Orders per year and cycle time | D3 Q6, D1 family | High | S |
| EOQ-04 | Discount feasibility and total annual cost | D2 C2 | High | S |
| CAP-01 | Simple payback, even cash flow | Current deck, no direct MTE count | High syllabus, lower paper evidence | A |
| CAP-02 | Uneven payback by cumulative cash flow | Current deck, assignment | High syllabus, lower paper evidence | A |
| CAP-03 | NPV calculation and decision | NPV deck and ETE, no direct MTE count | High syllabus, lower direct paper evidence | A |
| CAP-04 | IRR interpolation and decision | D2 B3, D3 Q8 | High | S |
| CAP-05 | ROR or return comparison | D3 Q8 and current deck | Medium | A |

## 3. Tail shape table

These shapes have direct MTE evidence but fail the current user scope contract. Keep them visible and short.

| Shape ID | Tail shape | Direct evidence | Treatment |
|---|---|---|---|
| T-01 | Break-even point, contribution, margin of safety | D1 B4, D2 B4 | Insurance sheet |
| T-02 | Sinking fund and useful life | D2 C1 | Insurance sheet |
| T-03 | Installment versus full payment | D3 Q7 | Insurance sheet |
| T-04 | PERT reason or network time | D2 A3, R2 Q7 | Insurance sheet |
| T-05 | Risk types, depreciation, LCCA, SEZ | D1 A3, ETE and re-sessional items | Optional only |

## 4. Skeleton grammar

### DS-01 and DS-02

```text
Given demand equation and supply equation
1. Rewrite both as quantity functions or both as price functions.
2. Set Qd = Qs before tax.
3. Solve Q and P.
4. For a tax, write consumer price minus seller price = tax.
5. Solve the post-tax quantity and consumer price.
6. Seller price = consumer price minus tax.
7. Tax revenue = tax per unit times post-tax quantity.
8. State the interpretation.
```

### EOQ-01 to EOQ-04

```text
Given D, S, H, and sometimes C
1. State D in the same time unit as H.
2. Write ordering cost = (D/Q)S.
3. Write holding cost = (Q/2)H.
4. Write relevant cost = ordering plus holding.
5. Derive or substitute Q* = sqrt(2DS/H).
6. Compute orders per year = D/Q*.
7. Compute cycle time from the period length.
8. If asked, add purchase cost = D C.
9. If a discount exists, recalculate H using the discounted price.
10. Compare total costs only at feasible order quantities.
```

### CAP-01 and CAP-02

```text
Even cash flow:
payback = initial investment / annual net cash flow

Uneven cash flow:
1. Make a year, cash-flow, cumulative-cash-flow table.
2. Find the first year in which cumulative cash flow covers the investment.
3. Unrecovered amount = investment minus cumulative inflow before the recovery year.
4. Fraction = unrecovered amount divided by the cash flow in the recovery year.
5. State the cutoff and decision.
```

### CAP-03 and CAP-04

```text
NPV:
1. Write the cash-flow time line.
2. Discount each future cash flow at the required rate.
3. Subtract the initial investment.
4. Decide from the sign.

IRR:
1. Choose a low trial rate with positive NPV.
2. Choose a high trial rate with negative NPV.
3. Interpolate between the two rates.
4. Compare IRR with the required return.
5. State the decision.
```

## 5. Mark-bearing response shapes

- Definition: one or two precise lines, no essay.
- List: clear numbered items, one mark per requested element where the paper indicates that style.
- Comparison: paired headings and the same axes on both sides.
- Numerical: formula, substitution, result, and a short interpretation.
- Multi-part EOQ: show the cost components, not only the final EOQ.
- Capital budgeting: show the cash-flow line or cumulative table, then the decision.
- Demand and supply: label consumer price and seller price after tax.

## 6. Mutation algebra

| Code | Mutation | Example in eco | Keep as a new bank item? |
|---|---|---|---|
| M0 | Fresh values or names | New EOQ values, new tax rate | Only if needed for speed |
| M1 | Reverse direction | Consumer price versus seller price, NPV versus IRR | Yes |
| M2 | Change condition | Linear versus discount EOQ, even versus uneven payback | Yes |
| M3 | Change response form | Calculate versus explain, definition versus diagnosis | Yes when marks change |
| M4 | Fuse concepts | Tax plus equilibrium, estimation plus decision, EOQ plus discount | Yes, strong MTE shape |

## 7. Evidence-weighted priority

### S band

- EOQ basic, current-policy comparison, cycle time, and discount check.
- Demand and supply equilibrium and tax wedge.
- IRR interpolation and decision.
- Elasticity formula and interpretation.
- Key elements and process of economic decision making.

### A band

- Estimation-type comparison, especially ROM, budget, and definitive.
- Uneven payback.
- NPV calculation and project comparison.
- Income, cross, and promotional elasticity.
- Decision-making process and programmed versus non-programmed decisions.

### B band

- Analogous, parametric, and bottom-up estimates.
- Reorder point and inventory-cycle diagrams.
- Long illustrative cases that do not add a new operation.
- Tail topics outside the user syllabus.

## 8. Hard stop rule

Do not add another item when it only changes numbers, currency symbols, or names. Add a new item only when it changes the operation, direction, condition, representation, or a known error trap. This is the JEE Oracle DRCE idea adapted as a small-sample stopping rule, not a fitted saturation curve.
