# MEE2003 Engineering Economics MTE workspace

This directory now contains a source-grounded MTE analysis for MEE2003 Engineering Economics.

## Start here

1. `RELEASE-MANIFEST.md` for the current release authority.
2. `scope/MEE2003-MTE-SCOPE.md` for the controlling syllabus and scope conflicts.
3. `reports/01-PAPER-ANALYSIS.md` for the direct MTE census.
4. `reports/12-QUESTION-COVERAGE-AUDIT.md` for what was and was not fully extracted.
5. `reports/13-PROBABILITY-RECHECK.md` for honest family ranges and expected marks.
6. `reports/14-BANK-SATURATION-RECHECK.md` for the 18-skeleton plateau and bank-size curve.
7. `reports/16-30-QUESTION-REPETITION-AUDIT.md` for the direct-MTE match table.
8. `reports/17-RESEARCHED-MTE-SELECTION.md` for the research-backed selection method.
9. `reports/18-USER-SYLLABUS-CONFORMANCE-AUDIT.md` for exact five-block scope verification.
10. `reports/19-OLD-NEW-30-DIFF.md` for the old source bank versus current 30.
11. `reports/03-PATTERN-ATLAS.md` for the operation families and mutation rules.
12. `reports/04-QUESTION-BONES.md` for question-by-question study bones.
13. `banks/MTE-HIGH-YIELD-30-QUESTIONS-ONLY.md` for the exact 30-question questions-only bank.
14. `banks/MTE-HIGH-YIELD-30.md` for the 36-question source bank with cues and variants.
15. `reports/09-PREDICTED-MOCK.md` for the 30-mark simulation.
16. `reports/10-ROI-AND-STUDY-ORDER.md` for the revision order.

## Main findings

- The strongest direct MTE families are EOQ and demand-supply equilibrium with tax handling.
- Elasticity, decision-making elements, and IRR are strong secondary families.
- The user syllabus is the core authority. Historical MTE topics outside that list are kept in a separate tail.
- The direct MTE evidence is small and partly OCR-damaged. The reports use descriptive family counts, not calibrated probabilities.
- The current MEE2003 registry has a course-code and content-coverage mismatch with the older MEE2001 and ME2001 papers.

## Rules

- Do not count a re-sessional duplicate as a new independent paper.
- Do not use ETE or make-up mark splits as MTE weights.
- Do not call an external source exact unless the external trace was actually completed.
- Keep source conflicts visible and correct them at the claim site.
- Stop adding questions when only numbers, names, or currency symbols change.

## Source files

The raw folder remains in place. The source hash record is `sources.yaml`. The converted corpus is under `converted-md/`, and the original PDFs are under `question-papers/`.

The three EOQ problem PDFs are image-only. They are not used for exact numerical claims in this first pass.
