# 12 - Question and source coverage audit

Audit pass: 2026-09-25
Question: did the analysis capture every question from the papers, assignment, slides, and other files?

## 1. Short answer

- Direct MTE question text: yes, all 25 direct MTE question blocks are present in the converted corpus and mapped in `04-QUESTION-BONES.md`.
- Assignment: yes, all 8 top-level prompts and their subparts are present in `assignment1-zip.md`.
- Slide text: mostly yes for text-layer questions and worked examples, but no for every embedded image, diagram, speaker note, or image-only slide element.
- Re-sessionals, ETE, and make-ups: their readable question blocks were catalogued, but they do not all have a full per-question bone file.
- Image-only EOQ scans: no reliable full question text was recovered.
- Every direct MTE question skeleton: yes, 25 of 25 direct blocks have an operation-level bone.
- Every question from every other source: no. That would overstate the current conversion quality.

## 2. Raw source inventory

The raw folder contains:

- 8 PPTX files.
- 10 lecture PDF files.
- 9 question-paper PDF files.
- 3 one-page EOQ problem PDFs.
- 1 assignment ZIP containing one PDF, `ENGG.ECONOMICS ASSIGNMENT-1.pdf`.

The assignment ZIP has no hidden second assignment or answer file. It contains one PDF.

## 3. Question-paper coverage

| Paper | Visible question blocks | Conversion state | Full per-question bone? |
|---|---:|---|---|
| D1 March 2024 MTE | 8 | Text present, OCR-sensitive equations and marks | Yes |
| D2 November 2025 MTE | 9 | Text present, cash-flow and cost values conflict | Yes |
| D3 February 2026 MTE | 8 | Text present, mark column needs a better read | Yes |
| R1 November 2025 solved twin | 9 | Full answer-bearing text present, duplicate of D2 | Used to check D2, not counted twice |
| R2 April 2026 re-sessional | 7 | Text present, several OCR and table gaps | Family-level only |
| E1 November 2025 ETE | 14 | Text present, equations and tables noisy | Family-level only |
| E2 May 2024 ETE | 14 | Text present, equations and tables noisy | Family-level only |
| M1 January 2025 make-up | 13 | Text present, some answer-table gaps | Family-level only |
| M2 July 2024 make-up | 14 | Text present, some answer-table gaps | Family-level only |

### Counts

- Visible question blocks across the nine paper files: 96.
- Exact D2 and R1 duplicate removed: 87 non-duplicate visible blocks.
- These are visible-block counts, not 87 independently verified questions. OCR labels, mark columns, formulas, and diagrams still need source-level checks.
- The direct recurrence table correctly uses only D1, D2, and D3: 8 + 9 + 8 = 25 direct questions.

## 4. Assignment coverage

`converted-md/assignment1-zip.md` contains all text from the two-page assignment:

- Q1: PPC, opportunity cost, efficiency, and growth. The prompt is captured. The requested PPC diagram is not represented in text.
- Q2: law of demand and supply and determinants. Captured.
- Q3: estimation significance and types. Captured.
- Q4: price elasticity and interpretation. Captured.
- Q5: marginal analysis and opportunity cost. Captured.
- Q6: EOQ explanation and numerical EOQ. Captured.
- Q7: EOQ and annual ordering plus holding cost. Captured.
- Q8: equilibrium, tax, tax revenue, and seller price. Captured.

There are 8 top-level prompts and 13 requested answer units when the subparts are counted separately.

The assignment is the strongest current-scope bridge because it explicitly names ME2003 and covers the user syllabus. Its PPC diagram request is a visual-content gap, not a missing question prompt.

## 5. Lecture and PPT coverage

The 18 lecture and deck conversions contain the text layer and many worked examples. They are not all question papers, so the correct coverage label is `question-like examples`, not `exam questions`.

| Source block | What was captured | What remains uncertain |
|---|---|---|
| Lecture 2 | Demand definition, determinants, demand function | Embedded diagrams |
| Lecture 3 | Law of demand and supply, determinants, supply function | Diagrams and image-only labels |
| Lecture 4 and 4 to 5 | Four explicit equilibrium, tax, subsidy, and supply-shift problem blocks with solutions | Some image details |
| Lecture 6 and elasticity deck | Definitions, price, income, cross, and promotional elasticity | Formula images and diagrams |
| Lecture 7 | Three explicit elasticity numerical problems with answers | Visual graph details |
| Decision-making deck and lecture 8 to 9 | Three case-study prompts, decision elements, process, and engineering factors | No separate exam question bank |
| Estimation deck and lecture 10 to 12 | ROM, budget, definitive, analogous, parametric, and bottom-up examples | Some workflow diagrams and embedded images |
| Lecture 13 and inventory deck | EOQ formula, cost components, cycle, reorder point, and several examples | Graphical inventory-cycle details |
| Payback, NPV, and IRR deck | Even and uneven payback, ROR, future value, NPV, IRR, project comparisons, and practice prompts | Some formula images and answer diagrams |
| NPV Lecture 14 to 17 | The same capital-budgeting family plus two practice prompts | Duplicate source family, not a new question set |

The text conversion files repeatedly state `Vision transcription pending`. That means the prompt text is present in many cases, but visual elements have not all been independently read.

## 6. Image-only EOQ scans

`problem_3_eoq.pdf`, `problem_4_eoq.pdf`, and `problem_5_eoq.pdf` each have one page and no usable text layer. Local OCR produced fragments, not a trustworthy question or answer record.

Current treatment:

- kept as source leads;
- excluded from exact recurrence claims;
- excluded from exact numerical bank answers;
- not presented as fully recovered questions.

These are the clearest unresolved source gaps in the folder.

## 7. Skeleton coverage

### Fully covered

`04-QUESTION-BONES.md` has a per-question bone for all 25 direct MTE questions:

- D1: 8 bones.
- D2: 9 bones.
- D3: 8 bones.

Each direct bone records the ask, marks where readable, operation, method, trap, meaningful mutations, source family, and scope status.

### Partially covered

- R1: solved twin used to check D2 answers, not counted as a second paper.
- R2, E1, E2, M1, and M2: paper-level and family-level analysis exists, but not every question has a separate bone entry.
- Assignment: every prompt maps to an operation in the syllabus map and bank, but there is no one-to-one assignment bone file.
- Slides: worked examples map to operation families, but not every example has a separate bone ID.

### Not covered as questions

- Pure concept slides without a prompt.
- Diagrams and figures that were not text-extracted.
- Speaker notes, because no note layer was supplied.
- The three image-only EOQ scans.

## 8. Bank coverage

`banks/MTE-HIGH-YIELD-30.md` contains 30 authored or source-backed practice prompts. It is not a one-to-one export of all 87 non-duplicate paper blocks.

The bank deliberately selects distinct operations:

- direct MTE families;
- current assignment families;
- lecture examples;
- meaningful mutations;
- known traps.

The remaining paper blocks are represented through the paper census, source trace, and pattern atlas rather than copied one by one into the bank.

## 9. Final coverage verdict

| Claim | Verdict |
|---|---|
| Every direct MTE question has a readable text block | Yes, 25 of 25 |
| Every direct MTE question has a skeleton | Yes, 25 of 25 |
| Every assignment prompt is present | Yes, 8 of 8 |
| Every paper question has a fully verified answer | No |
| Every PPT example is fully transcribed, including images | No |
| Every question from ETE and make-up papers has a separate skeleton | No |
| Three image-only EOQ scans were fully recovered | No |
| The current MEE2003 course beyond the three registered lectures is present | No |
| External origin of every paper question is known | No |

The package is complete for direct-MTE family analysis, assignment coverage, and syllabus mapping. It is not a complete visual transcription or a complete one-to-one question catalogue for every secondary source.
