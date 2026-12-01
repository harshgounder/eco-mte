# 08 - Adversarial audit of the eco MTE analysis

Audit pass: 2026-09-25
Purpose: attack the eco forecast before it is used for revision.

## 1. Claim stress tests

| Claim | Stress test | Result |
|---|---|---|
| EOQ is a core priority | Does it appear in every direct MTE and the assignment? | Yes, descriptive 3 of 3 plus current teaching |
| Demand and supply is a core priority | Does it survive the source-damaged D1 equation and code mismatch? | Yes, because D2 and D3 and the assignment are clear |
| Elasticity is a core priority | Is price and income enough, or does the syllabus require cross and promotional too? | Core priority yes; full taxonomy remains syllabus work |
| Decision making is a core priority | Is the evidence only one paper? | No, D2 and D3 plus current deck and assignment |
| IRR is a core priority | Is it ROR or IRR? | IRR is direct MTE evidence; simple ROR remains syllabus work |
| NPV is lower MTE weight | Could the current MEE2003 paper change that? | Yes, this is a current paper blind spot, not a scope exclusion |
| Estimation types are lower paper weight | Does one direct MTE item prove the other three are excluded? | No, assignment and ETE support full taxonomy |
| Tail topics are out of scope | Does the user's scope list exclude them? | Yes, but historical MTE recurrence means they need a short insurance layer |
| Exact source origin is known | Was an external search completed? | No, external origin remains open |

## 2. Numerical and transcription risks

- D2 B3 has a raw-text conflict between 235,000 and 35,000 for the second cash flow. The clean solved re-sessional supports 35,000, but the source page needs a visual check.
- D2 B4 has a variable-cost conflict. The solved re-sessional supports 50, while other OCR readings give 250 or 350.
- D1 B2 and B3 contain equations that are not economically sensible as transcribed.
- D3 mark totals are only reliable after a higher-quality mark-column read. The likely split is 5, 5, 5, 4, and 5 after Section A.
- D2 re-sessional B2 gives the seller price as if it were the consumer price after tax. The algebra distinguishes them.
- The three image-only EOQ scans have no usable text layer. Local OCR is not a numerical authority.

## 3. Scope risks

- The current MEE2003 registry lists only three lectures, while the eco folder contains a wider older ME2001 course.
- The direct papers use MEE2001 or ME2001, not MEE2003.
- The full course outline lists many topics outside the user syllabus.
- The historical MTE set includes break-even, margin of safety, PERT, financing, sinking fund, and other topics outside the user list.
- A current instructor notice could change the balance between core syllabus and tail topics.

## 4. Statistical risks

- Three distinct direct MTE papers are too few for calibrated next-paper probabilities.
- A 3 of 3 family count has a wide interval even when the observed pattern is strong.
- Re-sessional duplicates must not be counted as independent recurrences.
- ETE and make-up papers have a different format and cannot supply MTE weights.
- Cross-paper repetition can reflect a shared textbook or question bank rather than a current MEE2003 setter choice.
- No student response, solve-time, or error data exists.

## 5. Workflow risks from prior MTE work

- Current README and index files can become stale after generated reports are added.
- A correction in a later report can coexist with an older wrong body. The eco files must name the latest authority for each claim.
- Source paths, hashes, and release manifests must be kept with the output.
- A question catalogue can be structurally complete while missing a question or misreading a mark column.
- A generated bank can look complete while its answers, terminology, or count ledger is wrong.
- A mock paper is a simulation, not a prediction unless it is explicitly validated after release.

## 6. Corrections applied in this pass

1. The scope contract now separates user-law core topics from MTE-observed tail topics.
2. The direct MTE count uses three distinct direct papers and does not count the solved twin twice.
3. ETE and make-up papers are used for variant discovery only.
4. D2 tax answers distinguish consumer price from seller price.
5. Image-only EOQ scans are excluded from exact numerical claims.
6. The JEE Oracle probability and DRCE defaults are not imported.
7. The report uses expected study value and expected marks language instead of joint all-covered percentages.
8. External origin is marked open because no external search was completed.

## 7. Residual open questions

- What is the current MEE2003 MTE date, duration, mark split, and calculator rule?
- Does the current instructor include break-even, financing, PERT, risk, depreciation, or replacement topics?
- Which D2 paper values are printed in the original source?
- Does the current syllabus use Rate of Return, Return on Investment, and IRR as separate labels?
- Can a current MEE2003 paper or official marking scheme be added to the corpus?
- Can the three EOQ scans receive a checked visual reading under the model limit?

## 8. Final audit verdict

The analysis is safe to use for focused preparation if the student treats it as a family-level study map. It is not safe to use as a claim about exact paper content, calibrated probabilities, or a complete current MEE2003 blueprint.
