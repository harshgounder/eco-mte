# MEE2003 MTE high-yield source bank

Status: 36-question audit source containing prompts, cues, and source-backed variants.
Questions-only release: `banks/MTE-HIGH-YIELD-30-QUESTIONS-ONLY.md`.
Use: closed book, show the formula, write the decision line, then compare with the cue.
Tags: `D1` March 2024 MTE, `D2` November 2025 MTE, `D3` February 2026 MTE, `L` local teaching source, `A` authored transfer, `T` MTE-observed tail.

## 1. Demand, supply, and elasticity

### ECO-DS-01 `[D1][D2][D3]`

Demand is `Qd = 500 - 4P` and supply is `Qs = 2P + 20`. Find equilibrium price and quantity.

**Cue:** `Qd = Qs`. Answer: `P = 80`, `Q = 180`.

### ECO-DS-02 `[D2][D3]`

Demand is `Qd = 800 - 6P` and supply is `Qs = 2P + 20`. A tax of ₹8 per unit is imposed on suppliers. Find post-tax consumer price, seller price, quantity, and tax revenue.

**Cue:** `Pc - Ps = 8`. Answer: `Pc = 99.5`, `Ps = 91.5`, `Q = 203`, revenue `₹1624`.

### ECO-DS-03 `[A]`

Repeat ECO-DS-02 with a subsidy of ₹10 instead of a tax. State the subsidy expenditure.

**Cue:** buyer effective price is lower than seller price by the subsidy. Use one equation for quantity and one for the price wedge.

### ECO-EL-01 `[D1][L]`

For `Q = 1000 - 5P`, find the absolute price elasticity at `P = 100`.

**Cue:** point form `|dQ/dP x P/Q|`. Answer: `1`.

### ECO-EL-02 `[D1][D3]`

Income rises from ₹20,000 to ₹24,000 and quantity demanded rises from 100 to 120. Find income elasticity using the initial-value method and classify the good.

**Cue:** `20/100` divided by `4000/20000`. Answer: `1`, unitary income elasticity.

### ECO-EL-03 `[L]`

The price of good Y rises 10 percent and quantity demanded of good X falls from 100 to 80. Find cross elasticity and identify the relationship.

**Cue:** `(-20/100)/(10/100)`. Answer: `-2`, complementary goods.

### ECO-EL-04 `[L]`

Explain the difference between price elasticity, income elasticity, and cross elasticity. Give one classification fact for each.

**Cue:** response to own price, income, and related-good price.

### ECO-EL-05 `[D3]`

A commodity has price elasticity `-0.6`. State whether demand is elastic or inelastic and explain the result in one line.

**Cue:** compare absolute value with 1.

## 2. Economic decision making

### ECO-DM-01 `[D2][L]`

List the seven key elements of economic decision making used in the local lecture deck.

**Cue:** scarcity, opportunity cost, marginal analysis, incentives, trade-offs, rationality, decision-making models.

### ECO-DM-02 `[D3]`

Why is economic decision making important in engineering economics? Give two reasons.

**Cue:** feasibility, cost, risk, return, or resource allocation.

### ECO-DM-03 `[L]`

Distinguish programmed and non-programmed decisions with one example of each.

**Cue:** routine and structured versus unique and unstructured.

### ECO-DM-04 `[L]`

Write the first five steps of the rational decision process.

**Cue:** problem, objective, data, alternatives, criterion.

### ECO-DM-05 `[A]`

A firm can either reduce cost or improve product quality, but not both with the same budget. Which decision element is directly visible?

**Cue:** trade-off.

## 3. Estimation types

### ECO-ES-01 `[D3][L]`

Compare ROM, budget, and definitive estimates by information level, accuracy, and project stage.

**Cue:** broad and early, preliminary funding, detailed and late.

### ECO-ES-02 `[L]`

A previous project took 1,000 hours for 10,000 lines of code. A similar project has 15,000 lines. Estimate effort by the analogous method.

**Cue:** `previous effort x new size / previous size`. Answer: `1,500 hours`.

### ECO-ES-03 `[L]`

A reliable relationship gives ₹200 per square foot for a similar house. Estimate the cost of a 2,000-square-foot house by the parametric method.

**Answer:** `₹400,000`.

### ECO-ES-04 `[L]`

List five task estimates of `40, 20, 30, 300, 250, 80, 20` hours. Find the bottom-up total and add a 20 percent contingency.

**Answer:** `740 hours`, then `888 hours` with contingency.

### ECO-ES-05 `[A]`

A project has only a broad cost range and no detailed design. Which estimate type is most suitable, and what is its main weakness?

**Cue:** ROM, with high uncertainty and low detail.

## 4. EOQ

### ECO-EOQ-01 `[D1][D2][D3]`

Annual demand is 10,000 units, ordering cost is ₹500, and holding cost is ₹10 per unit per year. Find EOQ.

**Cue:** `sqrt(2DS/H)`. Answer: `1,000 units`.

### ECO-EOQ-02 `[D1]`

With `D = 10,000`, `S = 500`, `H = 10`, and current order quantity `Q0 = 500`, find current ordering cost, current holding cost, current relevant cost, EOQ cost, and savings.

**Answer:** current `10,000 + 2,500 = 12,500`; EOQ relevant cost `5,000 + 5,000 = 10,000`; savings `2,500`.

### ECO-EOQ-03 `[D3]`

For EOQ `Q* = 632.46` units and annual demand `D = 12,000`, find orders per year and time between orders in a 360-day year.

**Answer:** about `18.97` orders and `18.97` days.

### ECO-EOQ-04 `[D2]`

Demand is 6,000 units per year, ordering cost is ₹300, unit price is ₹250, and carrying rate is 12 percent. Find base holding cost and EOQ.

**Answer:** `H = 30`, EOQ about `346.41` units.

### ECO-EOQ-05 `[D2]`

In ECO-EOQ-04, a discount applies only when `Q >= 1,000`. State the two total-cost quantities that must be compared.

**Cue:** base feasible policy and the discounted feasible policy. State the rule rather than stopping at the base EOQ.

### ECO-EOQ-06 `[L]`

Demand rate is 50 units per day and lead time is 4 days. Find the reorder point.

**Answer:** `200 units`.

## 5. Payback, ROR, NPV, and IRR

### ECO-CAP-01 `[L]`

Initial investment is ₹120,000 and annual net cash inflow is ₹30,000 for several years. Find the simple payback period.

**Answer:** `4 years`.

### ECO-CAP-02 `[L]`

Initial investment is ₹200,000. Cash inflows are ₹70,000, ₹60,000, ₹55,000, and ₹40,000. Find payback and state whether it passes a three-year cutoff.

**Cue:** cumulative table. Answer: `3 + 15,000/40,000 = 3.375 years`, so it fails a three-year cutoff.

### ECO-CAP-03 `[L]`

Initial investment is ₹105,000 and annual cash inflow is ₹25,000. Find simple ROR.

**Answer:** `23.81 percent` using the simple return definition in the lecture.

### ECO-CAP-04 `[D2]`

Initial investment is ₹80,000 and cash inflows are ₹30,000, ₹35,000, and ₹40,000. Find IRR by interpolation between 10 and 20 percent and compare with 11 percent.

**Cue:** NPVs are approximately `+6,250.94` and `-7,546.29`; interpolation gives about `14.53 percent`, so accept at 11 percent.

### ECO-CAP-05 `[D3]`

A project costs ₹1,00,000 and gives ₹40,000, ₹45,000, and ₹50,000 at years 1 to 3. Use 10 percent to find NPV and decide.

**Cue:** discount each inflow. NPV is about `₹11,119.46`, so accept.

### ECO-CAP-06 `[A]`

Project A costs ₹100,000 and gives ₹50,000, ₹60,000, and ₹70,000. Project B costs ₹120,000 and gives ₹40,000, ₹70,000, and ₹80,000. Use 10 percent NPV to choose.

**Answer:** A NPV about `₹47,633.36`; B NPV about `₹34,320.06`; choose A under the NPV rule.

### ECO-CAP-07 `[D3]`

A project costs ₹120,000 and gives three equal annual inflows of ₹50,000. Find NPV at 10 and 20 percent, then interpolate IRR.

**Cue:** NPVs about `+₹4,342.60` and `-₹14,675.93`; IRR about `12.28 percent`.

### ECO-CAP-08 `[D3]`

Explain why IRR is a discount rate while NPV is a monetary value. State one situation where comparing projects by IRR alone can mislead.

**Cue:** NPV depends on scale and cash-flow timing; IRR is a percentage rate and can have multiple or competing roots.

## 6. Integration drills

### ECO-INT-01 `[D3]`

A firm has `Qd = 800 - 6P`, `Qs = 2P + 20`, and a tax of ₹10 on suppliers. Find pre-tax equilibrium, post-tax consumer and seller prices, quantity, and tax revenue.

**Cue:** solve the untaxed system first, then use the wedge. This is the same shape as D2 B2 and D3 B5.

### ECO-INT-02 `[D2]`

For `D = 6,000`, `S = 300`, `H = 30`, find EOQ, orders per year, and the correct comparison when a discount requires at least 1,000 units.

**Cue:** base EOQ is below 1,000, so the discount policy must be checked at its minimum feasible quantity.

### ECO-INT-03 `[D3]`

A project has initial cost ₹150,000 and cash inflows ₹60,000, ₹70,000, and ₹80,000. Find payback, NPV at 10 percent, and the accept decision.

**Cue:** cumulative table, discounted inflows, then decision. NPV is positive, about `₹22,501.88`.

### ECO-INT-04 `[A]`

Explain how marginal analysis changes a decision between two engineering alternatives. Use one numerical cost and one numerical benefit.

**Cue:** compare additional benefit with additional cost, not total labels.

## 7. Bank stopping rule

Stop after the first correct cold pass plus one changed-value retry per family. Add another item only when it changes a direction, condition, representation, or error trap. A new currency symbol or a new set of constants is not enough.
