# 02 - MEE2003 syllabus map

Audit pass: 2026-09-25
Controlling source: `scope/MEE2003-MTE-SCOPE.md`

## 1. Map at syllabus-block level

| User block | Core operations | Main local sources | Direct MTE evidence | Status |
|---|---|---|---|---|
| Demand and Supply | Law of demand, law of supply, determinants, equilibrium, tax wedge, seller price, tax revenue | `lecture-2.md`, `lecture-3-pdf.md`, `lecture-4-5-pdf.md`, `lecture-7-pdf.md`, assignment Q2 and Q8 | D1 B2, D2 A1 and B2, D3 B5(i) | Strong |
| Elasticity of Demand | Definition, point or arc formula, price, income, cross elasticity, interpretation | `lecture-6-1-pdf.md`, `elasticity-of-demand.md`, `lecture-7-pdf.md`, assignment Q4 | D1 B1 and B3, D3 B5(ii) | Strong, with one source equation warning |
| Economic Decision Making | Scarcity, opportunity cost, marginal analysis, incentives, trade-offs, rationality, decision models, process, programmed and non-programmed decisions | `decision-making-ppt-economics-l8-9.md`, `lecture-8-9-pdf.md`, assignment Q5, D2 and D3 papers | D2 B1, D3 A1 and A3 | Strong for short answers |
| Estimation Types | ROM, budget, definitive, analogous, parametric, bottom-up, accuracy and information level | `estimation-and-its-types-l10-12-aug-2025.md`, `lecture-10-12-new-pdf.md`, assignment Q3 | D3 B4 | Syllabus-protected, one direct MTE instance |
| EOQ | Assumptions, ordering and holding cost, optimal Q, orders per year, cycle time, annual cost, discount check | `lecture-13-pdf.md`, `inventory-eoq-31-08-26.md`, assignment Q6 and Q7, three EOQ problem scans | D1 C1, D2 C2, D3 Q6 | Strongest long numerical family |
| Simple Payback | Even and uneven cash flows, cutoff, accept or reject, advantages and limits | `lecture-payback-npv-and-irr-sep-2025.md`, `lecture-npv-l14-17-pdf.md` | D2 A2 | Core, paper-light |
| Rate of Return | Simple annual return or reciprocal payback when taught, cash-flow return | `lecture-payback-npv-and-irr-sep-2025.md`, `lecture-npv-l14-17-pdf.md` | D3 Q8 and D2 B3 use IRR family | Core, exact definition needs care |
| NPV | Time value, discounted inflows, positive and negative NPV, project comparison | `lecture-payback-npv-and-irr-sep-2025.md`, `lecture-npv-l14-17-pdf.md` | No exact direct-MTE NPV item found | Core, syllabus-protected |
| IRR | NPV equals zero, interpolation between trial rates, accept or reject, project comparison | `lecture-payback-npv-and-irr-sep-2025.md`, `lecture-npv-l14-17-pdf.md` | D2 B3, D3 Q8 | Strong |

## 2. Atomic operation map

### Demand and Supply

1. State the law of demand and the law of supply.
2. List demand determinants: own price, income, related-good prices, tastes, population, income distribution.
3. List supply determinants: own price, factor prices, related-good prices, technology, producer goals.
4. Convert demand and supply equations to a common form.
5. Set quantity demanded equal to quantity supplied.
6. For a tax, distinguish consumer price, seller price, and quantity after tax.
7. Compute tax revenue as per-unit tax multiplied by post-tax quantity.
8. Interpret a price or quantity change using the graph and the relevant law.

### Elasticity

1. Write the percentage-change definition.
2. For a demand equation, use the point form when the stem gives a price.
3. For a table or two points, use the arc form and state the base choice.
4. Classify demand as perfectly elastic, unitary, highly elastic, inelastic, or perfectly inelastic.
5. Compute income elasticity and classify normal, necessary, luxury, and inferior goods.
6. Compute cross elasticity and distinguish substitutes, complements, and unrelated goods.
7. Interpret the sign and magnitude in one sentence.

### Economic Decision Making

1. Define scarcity.
2. Define opportunity cost as the value of the next best alternative forgone.
3. Explain marginal benefit versus marginal cost.
4. Name incentives and trade-offs.
5. Explain rationality as an economic assumption.
6. Name decision models such as cost-benefit analysis or utility comparison.
7. Write the decision process: problem, objective, data, alternatives, criterion, model, outcomes, choice, audit.
8. Distinguish programmed from non-programmed decisions.

### Estimation Types

1. ROM is an early, broad, ballpark estimate.
2. Budget estimate is more refined but still early and funding oriented.
3. Definitive estimate is detailed, late, and more accurate.
4. Analogous estimate uses a similar past project and an adjustment factor.
5. Parametric estimate uses a measured statistical relationship.
6. Bottom-up estimate breaks the project into work packages and sums them.
7. Compare information level, time, cost, and expected accuracy.

### EOQ

1. Define D, S, H, Q, and the basic EOQ assumptions.
2. Number of orders per year is `D / Q`.
3. Average inventory is `Q / 2`.
4. Ordering cost is `(D / Q) S`.
5. Holding cost is `(Q / 2) H`.
6. Relevant cost is ordering plus holding. Add purchase cost when the question asks for total annual cost.
7. `Q* = sqrt(2DS / H)`.
8. Cycle time is `period length / number of orders`, or `Q / D` of the year.
9. For a discount, recalculate holding cost with the discounted unit price and compare total cost at the feasible quantity.
10. Check units and whether demand is annual or monthly.

### Payback, ROR, NPV, IRR

1. Payback for even cash flow is initial investment divided by annual net cash inflow.
2. Payback for uneven cash flow uses cumulative cash flow and the unrecovered amount.
3. State the cutoff and the decision.
4. Simple ROR is annual return divided by initial investment when that is the course definition.
5. NPV is present value of cash inflows minus present value of cash outflows.
6. NPV greater than zero accepts, less than zero rejects, and zero is the break-even rate.
7. IRR is the discount rate that makes NPV zero.
8. Interpolate IRR between a lower rate with positive NPV and a higher rate with negative NPV.
9. Compare alternatives using the rule stated by the question. Do not compare IRR blindly when project sizes or cash-flow shapes differ.

## 3. Prerequisite order

```text
percent change and graph reading
  -> demand and supply laws
  -> equilibrium and tax wedge
  -> elasticity formulas and interpretation

scarcity and opportunity cost
  -> marginal analysis and trade-offs
  -> rational decision process
  -> estimation-type comparison

units, averages, and cost components
  -> EOQ cost model
  -> EOQ variants and discount check

time value of money
  -> payback
  -> simple ROR
  -> NPV
  -> IRR by interpolation
```

## 4. Source-to-operation map

| Source | Strongest operations |
|---|---|
| `lecture-4-5-pdf.md`, pages 3 to 14 | Equilibrium, tax, subsidy, seller price, tax revenue |
| `lecture-6-1-pdf.md`, pages 2 to 14 | Elasticity definitions and classifications |
| `lecture-7-pdf.md`, pages 2 to 6 | Price, income, and promotional elasticity worked examples |
| `decision-making-ppt-economics-l8-9.md`, slides 2 to 20 | Decision elements, process, programmed decisions, engineering factors |
| `estimation-and-its-types-l10-12-aug-2025.md`, slides 2 to 32 | All six estimate types and worked analogues |
| `lecture-13-pdf.md`, pages 2 to 17 | EOQ assumptions, costs, formula, cycle, reorder point |
| `inventory-eoq-31-08-26.md`, slides 2 to 16 | Inventory terminology, EOQ derivation, cycle diagram, reorder point |
| `lecture-payback-npv-and-irr-sep-2025.md`, slides 2 to 21 | Payback, ROR, NPV, IRR and limits |
| `lecture-npv-l14-17-pdf.md`, pages 3 to 30 | Detailed payback, NPV, IRR, time value, comparison |
| `assignment1-zip.md`, Q1 to Q8 | Current MEE2003 bridge across all five user blocks |

## 5. Coverage gaps

- The current MEE2003 registry only lists three lectures. The older eco material fills the later syllabus blocks, but it is not a current official MEE2003 boundary.
- The exact current MEE2003 MTE paper is not present.
- The direct MTE set has no clean exact NPV item, although NPV is explicitly in the user syllabus.
- Image-only EOQ problem scans are not reliable enough for numerical answer extraction.
- Historical MTE questions include several topics outside the user list. Those topics need a class ruling before promotion.
