# 05 - Local origin and provenance trace

Audit pass: 2026-09-25
Scope: source families already present in `/home/liebert511/eco-mte`.
External web origin search was not used in this pass.

## 1. Verdict classes

| Verdict | Meaning |
|---|---|
| `EXACT-LOCAL` | The same numerical stem or the same distinctive constants appear in a local source |
| `SKELETON-LOCAL` | The same operation and structure appear with different values or wording |
| `COURSE-FAMILY` | The same topic family is supported by current lecture or assignment examples, but the exact paper wording is not found |
| `CROSS-PAPER` | The family repeats in another assessment paper |
| `SECONDARY` | ETE, make-up, or re-sessional evidence |
| `OPEN-EXTERNAL` | No exact external textbook, website, or question-bank origin was established in this pass |
| `SOURCE-DAMAGED` | The available conversion cannot support a reliable origin or answer claim |

`OPEN-EXTERNAL` means not found locally and not searched externally. It never means the question has no external origin.

## 2. Trace table

| Direct paper item | Local origin lead | Verdict | Confidence | Note |
|---|---|---|---:|---|
| D1 A1 complementary and substitute goods | `lecture-2.md` lines 257-267; `lecture-6-1-pdf.md` lines 509-567 | `SKELETON-LOCAL` | 0.85 | Same concept and comparison class |
| D1 A2 contribution and MOS | `lecture-1-pdf.md` lines 69-72; older course outline | `COURSE-FAMILY` | 0.70 | MTE-observed tail |
| D1 A3 SEZ | `lecture-1-pdf.md` lines 73-81 | `COURSE-FAMILY` | 0.65 | MTE-observed tail |
| D1 B1 price elasticity | `lecture-6-1-pdf.md` lines 96-118 and 171-193; `elasticity-of-demand.md` lines 51-136 | `SKELETON-LOCAL` | 0.95 | Formula and classification are direct course content |
| D1 B2 demand, supply, tax | `lecture-4-5-pdf.md` pages 3-14; `lecture-7-pdf.md` | `SOURCE-DAMAGED` | 0.35 | Family is clear, printed equations are not reliable |
| D1 B3 elasticity from demand equation | `lecture-6-1-pdf.md`; `lecture-7-pdf.md` | `SOURCE-DAMAGED` | 0.45 | Family clear, transcribed demand equation is suspect |
| D1 B4 contribution and target profit | `lecture-1-pdf.md` cost and break-even outline | `COURSE-FAMILY` | 0.60 | Exact worked source not located |
| D1 C1 EOQ | `lecture-13-pdf.md` pages 6-17; `inventory-eoq-31-08-26.md` slides 7-15; assignment Q6 and Q7 | `SKELETON-LOCAL` | 0.95 | Same multi-output EOQ structure |
| D2 A1 equilibrium price | `lecture-4-5-pdf.md`; D2 solved re-sessional answer | `EXACT-LOCAL` | 0.95 | Definition and the same family |
| D2 A2 payback and risk | `lecture-payback-npv-and-irr-sep-2025.md` lines 49-68; D2 solved re-sessional answer | `EXACT-LOCAL` | 0.95 | Same short explanation |
| D2 A3 PERT | `lecture-1-pdf.md` lines 79-81; D2 solved answer | `COURSE-FAMILY` | 0.75 | MTE-observed tail |
| D2 B1 decision elements | `decision-making-ppt-economics-l8-9.md` lines 207-225; D2 solved answer | `EXACT-LOCAL` | 0.98 | Same seven-element list |
| D2 B2 demand, supply, tax | `lecture-4-5-pdf.md` lines 443-534 | `EXACT-LOCAL` | 0.99 | Same equations, same tax, same requested outputs |
| D2 B3 IRR | `lecture-payback-npv-and-irr-sep-2025.md` lines 458-541; D2 solved answer | `EXACT-LOCAL` | 0.98 | Same interpolation operation, source values need repair |
| D2 B4 break-even | `lecture-1-pdf.md` lines 69-72; D2 solved answer | `COURSE-FAMILY` | 0.80 | MTE-observed tail |
| D2 C1 sinking fund | `lecture-1-pdf.md` replacement and depreciation outline; D2 solved answer | `COURSE-FAMILY` | 0.65 | Exact local derivation not located in this pass |
| D2 C2 EOQ and discount | `lecture-13-pdf.md`; `inventory-eoq-31-08-26.md`; D2 solved answer | `SKELETON-LOCAL` | 0.95 | Same EOQ and discount family |
| D3 A1 scarcity | `decision-making-ppt-economics-l8-9.md` lines 207-225; D3 paper | `SKELETON-LOCAL` | 0.90 | Short definition family |
| D3 A2 complementary goods | `lecture-2.md`; D1 A1 | `CROSS-PAPER` | 0.95 | Repeats D1 related-goods short family |
| D3 A3 decision importance | decision deck slides 10, 19, and 20 | `SKELETON-LOCAL` | 0.90 | Same decision-value explanation |
| D3 B4 estimation types | `estimation-and-its-types-l10-12-aug-2025.md` slides 2-15; assignment Q3 | `SKELETON-LOCAL` | 0.98 | ROM, budget, and definitive are directly taught |
| D3 B5 tax equilibrium | `lecture-4-5-pdf.md`; D2 B2 | `CROSS-PAPER` | 0.95 | Same tax method with new constants |
| D3 B5 income elasticity | `lecture-6-1-pdf.md` lines 315-390; `lecture-7-pdf.md` pages 3-4; assignment Q4 | `SKELETON-LOCAL` | 0.98 | Same income-elasticity operation |
| D3 Q6 EOQ | `lecture-13-pdf.md`; `inventory-eoq-31-08-26.md`; D1 C1 and D2 C2 | `CROSS-PAPER` | 0.98 | Basic, cycle-time, and annual-cost outputs |
| D3 Q7 installment versus cash | NPV and time-value deck; D2 C1 | `COURSE-FAMILY` | 0.70 | Tail, exact payment ledger not located |
| D3 Q8 IRR comparison | `lecture-payback-npv-and-irr-sep-2025.md`; `lecture-npv-l14-17-pdf.md`; D2 B3 | `CROSS-PAPER` | 0.95 | Same IRR family, comparison form |

## 3. Assignment bridge

`assignment1-zip.md` is the clearest bridge between the user syllabus and old course material:

- Q1 covers PPC, opportunity cost, efficiency, and growth. PPC is outside the five user blocks, so it stays contextual rather than a core prediction.
- Q2 covers law of demand and supply and determinants.
- Q3 covers estimation significance and types.
- Q4 covers price elasticity and interpretation.
- Q5 covers marginal analysis and opportunity cost in decision making.
- Q6 and Q7 cover EOQ, cost, orders, and holding cost.
- Q8 covers equilibrium, tax, tax revenue, and seller price.

This assignment confirms that the five user blocks were not invented from old paper files. It also shows that PPC and several wider-course topics sit outside the supplied MTE list.

## 4. Strongest local mutation chains

### Demand and supply plus tax

```text
lecture-4-5 Problem 1
  -> same equations and tax in D2 B2
  -> new equations and tax in D3 B5
  -> assignment Q8 uses another equation set
```

The operation stays stable. Values, tax size, and requested subparts change.

### Elasticity

```text
lecture-6-1 definition and classification
  -> lecture-7 worked price, income, and promotional examples
  -> D1 definition item
  -> D1 point-calculation item
  -> D3 income-elasticity item
```

The representation changes from definition to formula to applied calculation.

### Decision making

```text
decision deck seven elements
  -> D2 B1 list item
  -> D3 A1 scarcity item
  -> D3 A3 importance item
```

The same concept tree supports list, definition, and why-question forms.

### Estimation types

```text
estimation deck six types
  -> assignment Q3 asks for three aspects of each
  -> D3 B4 asks for ROM, budget, and definitive
  -> ETE papers add analogous, parametric, and bottom-up
```

The direct MTE sample is lighter here, but the current teaching source is deep.

### EOQ

```text
lecture-13 and inventory deck
  -> assignment EOQ items
  -> D1 current-policy versus EOQ comparison
  -> D2 discount feasibility
  -> D3 EOQ, orders, cycle time, and annual cost
```

This is the clearest setter-family chain in the eco corpus.

### Capital budgeting

```text
payback, NPV, and IRR deck
  -> D2 payback risk short
  -> D2 IRR interpolation
  -> D3 financing and IRR comparison
  -> ETE and make-up papers add NPV and sensitivity variants
```

NPV is syllabus-protected but not direct-MTE recurrent in the three-paper set.

## 5. External-origin status

No external source claim is made in this pass. The earlier COA workflow showed how to run this safely:

1. Build an exact-string fingerprint from distinctive constants and wording.
2. Search a source family rather than a whole-document phrase.
3. Require a second carrier or a local course match.
4. Separate exact hit, family hit, textbook lead, and open.
5. Quarantine third-party material from the verified recurrence set.
6. Preserve rate limits and negative searches as negative evidence, not proof of absence.

For eco, the next external trace should target the distinctive D2 B2 numerical family and the D1 EOQ current-policy wording, not generic EOQ or elasticity questions.

## 6. Origin verdict

The direct MTE questions are strongly connected to the local lecture and assignment pool. D2 B2 and D2 B1 have exact local teaching-family matches. EOQ has a clear multi-paper local chain. Exact external textbook or website origins remain open in this pass.
