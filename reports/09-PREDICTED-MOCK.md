# 09 - Predicted MEE2003 MTE simulation

Status: `SIMULATION`, not a claim about the released paper.
Build date: 2026-09-25
Format target: 30 marks, all compulsory, scientific calculator, Sections A to C.

The direct MTE evidence supports the following family layout:

- short recall and comparison;
- demand and supply plus a second operation;
- EOQ with several outputs;
- one capital-budgeting model;
- a small amount of syllabus-protected estimation and payback work.

The exact section split can change. This mock is a practice instrument, not a leak or a probability claim.

## 1. Paper

### Section A, 3 questions x 2 marks = 6

**A1. [2]** Define scarcity of resources and explain why it creates a need for economic decision making.

**A2. [2]** Distinguish complementary goods from substitute goods with one example of each.

**A3. [2]** Explain how a short payback period reduces risk. State one limitation of the payback method.

### Section B

**B4. [5]** Explain Rough Order of Magnitude, budget, and definitive estimates. State one situation in which each is useful.

**B5. [5]** The demand and supply functions are:

```text
Qd = 900 - 6P
Qs = 2P + 40
```

1. Find the original equilibrium price and quantity.
2. A tax of ₹12 per unit is imposed on suppliers. Find the new consumer price, seller price, quantity, and tax revenue.
3. Income rises from ₹20,000 to ₹24,000 while quantity demanded rises from 100 to 120. Find income elasticity and classify the good.

**B6. [5]** A company has annual demand `D = 12,000` units, ordering cost `S = ₹300` per order, annual holding cost `H = ₹18` per unit, and currently orders `Q0 = 500` units. The unit price is ₹80. Use a 360-day year.

1. Current annual ordering cost.
2. Current annual holding cost.
3. Current total relevant inventory cost.
4. EOQ.
5. Orders per year and time between orders.
6. Total relevant cost at EOQ and savings from switching to EOQ.

### Section C

**C7. [4]** A project costs ₹1,00,000 now and gives cash inflows of ₹40,000, ₹45,000, and ₹50,000 at the end of years 1, 2, and 3. Use a 10 percent cost of capital.

1. Show the discounting formula.
2. Calculate NPV.
3. State the accept or reject decision.
4. State the meaning of a zero NPV.

**C8. [5]** A project costs ₹1,20,000 now and gives three equal annual inflows of ₹50,000 at the end of years 1, 2, and 3.

1. Calculate NPV at 10 percent.
2. Calculate NPV at 20 percent.
3. Interpolate IRR.
4. State whether the project is acceptable if the required return is 12 percent.
5. Explain why the decision line is part of the answer.

## 2. Answer key and marking cues

### A1

- Scarcity means limited resources against unlimited wants.
- It forces choices and creates opportunity cost.
- Expected: two clear ideas, not a long essay.

### A2

- Complementary goods are consumed together, such as cars and fuel.
- Substitute goods can replace one another, such as tea and coffee.
- Expected: relationship plus example for each class.

### A3

- Shorter payback means earlier recovery and less exposure to uncertainty.
- It ignores cash flows after payback and does not use time value fully.
- Expected: one benefit and one limitation.

### B4

- ROM: early, broad, ballpark, low detail, high uncertainty.
- Budget: preliminary funding and resource plan, more refined than ROM.
- Definitive: detailed later-stage estimate based on reliable quantities and current data.
- Expected: purpose, information level, and one use for each.

### B5

Before tax:

```text
900 - 6P = 2P + 40
P = 107.5
Q = 255
```

After tax, let `Pc` be consumer price and `Ps` be seller price:

```text
Pc - Ps = 12
900 - 6Pc = 2Ps + 40
Ps = Pc - 12
900 - 6Pc = 2Pc + 16
Pc = 110.5
Ps = 98.5
Q = 237
Tax revenue = 12 x 237 = 2844
```

Income elasticity using the initial-value form:

```text
Ey = (20 / 100) / (4000 / 20000) = 1
```

The good is unitary income-elastic. The arc form also gives 1 for this symmetric change.

### B6

```text
Current ordering cost = (12000 / 500) x 300 = 7200
Current holding cost = (500 / 2) x 18 = 4500
Current relevant cost = 11700

Q* = sqrt(2 x 12000 x 300 / 18) = 632.46 units
Orders per year = 12000 / 632.46 = 18.97
Time between orders = 360 / 18.97 = 18.97 days

EOQ ordering cost = (12000 / 632.46) x 300 = 5692.10
EOQ holding cost = (632.46 / 2) x 18 = 5692.10
EOQ relevant cost = 11384.20
Savings = 11700 - 11384.20 = 315.80
```

If the question asks for total annual cost, add the same purchase cost `D x C` to both relevant-cost totals. Do not add it to the savings twice.

### C7

```text
NPV = -100000
      + 40000 / 1.10
      + 45000 / 1.10^2
      + 50000 / 1.10^3
     = 11119.46
```

Positive NPV means accept at a 10 percent required return. Zero NPV means the project earns exactly the required return, so it is the financial break-even point.

### C8

```text
NPV at 10% = 50000 x [(1 - 1.10^-3) / 0.10] - 120000
           = 4342.60

NPV at 20% = 50000 x [(1 - 1.20^-3) / 0.20] - 120000
           = -14675.93

IRR = 10% + [4342.60 / (4342.60 + 14675.93)] x 10%
    = 12.28%
```

IRR is greater than 12 percent, so accept. The decision line is part of the answer because a computed rate without the comparison does not finish the capital-budgeting question.

## 3. Prediction ledger

| Slot | Family | Evidence status | What is safe to say |
|---|---|---|---|
| A1 | Scarcity and decision | D3 plus current deck | Strong short-answer family |
| A2 | Related goods | D1 and D3 | Stable comparison family |
| A3 | Payback | D2 plus deck | Core syllabus, light direct numerical evidence |
| B4 | Estimation types | D3 plus assignment | Core syllabus, one direct MTE instance |
| B5 | Equilibrium, tax, income elasticity | D1, D2, D3 plus deck | Strong direct MTE family and meaningful fusion |
| B6 | EOQ | D1, D2, D3 plus assignment | Strongest long numerical family |
| C7 | NPV | Current deck, ETE, make-up, syllabus | Required closure, lower direct MTE weight |
| C8 | IRR | D2 and D3 plus deck | Strong direct MTE family |

## 4. What this mock does not claim

- It does not claim the released paper will use this section split.
- It does not claim the constants match a hidden or leaked paper.
- It does not claim that every family appears together.
- It does not claim a calibrated percentage for any slot.
- It does not include the MTE-observed tail in the core score plan.

## 5. How to use it

1. Attempt the paper closed book in 90 minutes if the current notice confirms that duration.
2. Write formulas before substitutions.
3. Show the decision line for every capital-budgeting question.
4. Mark each response as concept, procedure, arithmetic, interpretation, or time error.
5. Repair the failed operation, then solve a changed version after 24 hours.
6. Compare the result with the recurrence table, not with a guessed answer key from an external site.
