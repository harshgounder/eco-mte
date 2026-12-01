# 00 - Eco MTE source audit

Audit pass: 2026-09-25
Corpus root: `/home/liebert511/eco-mte`

## 1. What is present

The folder contains 31 converted Markdown artifacts, nine historical question papers, one current assignment conversion, lecture and deck conversions, and three image-only EOQ problem PDFs.

### Assessment papers

| File | Event | Format | Directness |
|---|---|---:|---|
| `question-papers/ECO_MTE_Sem-4_2023-24.pdf` | March 2024 MTE | 30 marks, 1.5 hours | Same subject family, code ME2001 |
| `question-papers/ECO_MTE_Sem-3_2025-26.pdf` | November 2025 MTE | 30 marks, printed 1.30 hours | Same subject family, code MEE2001 |
| `question-papers/ECO_MTE_Sem-4_2025-26.pdf` | February 2026 MTE | 30 marks, 1.5 hours | Same subject family, code MEE2001 |
| `question-papers/ECO_MTE_Re-sess_Sem-3_2025-26.pdf` | November 2025 re-sessional with answers | 30 marks, 1.5 hours | Solved twin for the November MTE |
| `question-papers/ECO_MTE_Re-sess_Sem-4_2025-26.pdf` | April 2026 re-sessional | 30 marks, 1.5 hours | Secondary event |
| `question-papers/ECO_ETE_Sem-3_2025-26.pdf` | November 2025 ETE | 80 marks, 3 hours | Variant evidence only |
| `question-papers/ECO_ETE_Sem-4_2023-2024.pdf` | May 2024 ETE | 80 marks, 3 hours | Variant evidence only |
| `question-papers/ECO_Make-up_Sem-3_2024-25.pdf` | January 2025 make-up | 80 marks, 3 hours | Variant evidence only |
| `question-papers/ECO_Make-up_Sem-4_2023-24.pdf` | July 2024 make-up | 80 marks, 3 hours | Variant evidence only |

### Current-scope and teaching sources

- `converted-md/assignment1-zip.md` is the strongest local statement of the requested MEE2003 work. It names ME2003 and covers PPC, demand and supply, estimation types, elasticity, marginal analysis, opportunity cost, EOQ, and a tax-equilibrium problem.
- `converted-md/engg-economics-lecture-1-july-2025.md` names Engineering Economics ME2003 and lists the wider course outline.
- `converted-md/engg-economics-lecture-2.md` and `lecture-3-pdf.md` cover demand, supply, determinants, and numerical equilibrium work.
- `converted-md/engg-economics-lecture-4-5-pdf.md` contains the closest worked demand-supply, tax, subsidy, and equilibrium examples to the MTE.
- `converted-md/engg-economics-lecture-6-1-pdf.md` and `elasticity-of-demand.md` cover price, income, cross, and promotional elasticity.
- `decision-making-ppt-economics-l8-9.md` and the lecture 8-9 conversion cover the decision process, key elements, programmed versus non-programmed decisions, and engineering examples.
- `estimation-and-its-types-l10-12-aug-2025.md` and `lecture-10-12-new-pdf.md` cover ROM, budget, definitive, analogous, parametric, and bottom-up estimates.
- `engg-economics-lecture-13-pdf.md` and `inventory-eoq-31-08-26.md` cover EOQ assumptions, cost components, order cycle, reorder point, and worked examples.
- `engg-economics-lecture-payback-npv-and-irr-sep-2025.md` and `engg-economics-lecture-npv-l14-17-pdf.md` cover payback, ROR, time value, NPV, and IRR.

## 2. Conversion quality

- The text conversions preserve page or slide boundaries and record the source file.
- Many lecture and paper conversions contain OCR noise in headings, symbols, and table alignment.
- Many converted files end with a vision-transcription placeholder. That means the text layer was not fully replaced by a checked visual reading.
- The three `problem_3_eoq.pdf`, `problem_4_eoq.pdf`, and `problem_5_eoq.pdf` files have no usable text layer. Local OCR produced weak fragments. They are not used for exact answers.
- The current model pass did not call another commandcode model. The evidence below comes from the files on disk, local text extraction, and local OCR only.

## 3. Source trust labels

| Label | Use |
|---|---|
| `CURRENT_SCOPE` | User syllabus and current MEE2003 registry |
| `CURRENT_TEACHING` | MEE2003 or clearly current lecture and assignment material |
| `DIRECT_SUBJECT_ANALOGUE` | 30-mark Engineering Economics MTE with an older code |
| `SOLVED_TWIN` | Re-sessional copy carrying answers to a direct paper |
| `SECONDARY_ASSESSMENT` | ETE, make-up, or re-sessional used for variants only |
| `SOURCE_LEAD` | Image-only or OCR-limited material with unresolved values |
| `OPEN` | No exact local source or external source has been established |

## 4. Paper transcription conflicts requiring repair

1. November 2025 MTE B3: one reading says year 2 and year 3 cash flows are 235,000 and 240,000. The solved re-sessional says 35,000 and 40,000. The latter gives the clean IRR result, but the conflict stays open.
2. November 2025 MTE B4: the raw text layer gives variable cost 250 or 350, while the solved re-sessional gives 50. The break-even family is usable, the exact printed value is not yet settled.
3. March 2024 MTE B2: the literal demand and supply equations do not produce a sensible positive price. Mark the equation as source-damaged until checked.
4. March 2024 MTE QB3: `Q = 6P + 400` is upward sloping as transcribed. Do not use it as a clean demand-curve example without a source check.
5. November 2025 re-sessional B2: the solution mixes consumer price and seller price after tax. The algebra distinguishes them.
6. The February 2026 MTE mark column needs a source-level read for the final total. OCR modes suggest Q4 5, Q5 5, Q6 5, Q7 4, and Q8 5, which gives 30 marks with the 2-mark Section A questions.

## 5. Source hash record

These hashes bind the main local evidence used in this pass. They identify the files read, not the correctness of their transcription.

```text
ECO_MTE_Sem-4_2023-24.pdf              ec950f0ce9b46f92e3f749108fc31ef10eda90b34d9071e110ad52190fbf50a6
ECO_MTE_Sem-3_2025-26.pdf              8daf69f0c8e8492cea3c9913f944d5a12d0262340fa0643ffa18dd32f5dc0ec7
ECO_MTE_Sem-4_2025-26.pdf              63442f0364a29c4da5b2ee23a1bfaf52006d82bad272bdfd374d1a64b53a6bf2
ECO_MTE_Re-sess_Sem-3_2025-26.pdf      72773f54f0e75c22a7bde784e1a3a35d9cf8d7c275250c192b833033574cb2ba
ECO_MTE_Re-sess_Sem-4_2025-26.pdf      235fd375bfdf3e7ed86683525de89dd7eda6ed668bbe86e903916fb2254de71b
assignment1-zip.md                      74a460f95651ba9829c12cd5606707a4b995ce806ce0dfa086f23b6b13db3a4d
lecture-1-july-2025.md                 7c902e00854ae03b1968b3749ec28c7c2079c8c8de8efc90f586320751a20392
lecture-2.md                           bc5c356354d7ae88fd1d0987dde112c2b23dddd6b5e85e289202fdcb6a01ccc7
lecture-3-pdf.md                       a3b9afa7840330a626dc692fd0a26e80fa8caed34253ef398e8098309c899658
lecture-4-5-pdf.md                     da90b07b8901ba6a6e0a113eea415d91d9e54b821af2c68a6ca2821c41d93b8a
lecture-6-1-pdf.md                     99d756127226437e144244686d6e5f3447c8582562537171f63580d42b14f21f
decision-making deck                   a5c1893858de45da5e3a424a772148cc865c194b30aed914e7bdfe3941614c69
estimation deck                        a51288bb08f6c435e3ed8d2ee86ff1e2d3418b21b5b93055e5b4fd246f8348af
lecture-13-pdf.md                      8c97ec179be050c49f11825853758ee91f52b056e0cff989dc706da528b34e04
NPV L14-17 conversion                  bffba2c0cb08197ea45ed761aa4d095d4a19be2f70626541e5caab85038b03a6
Payback/NPV/IRR deck                   a933776831b2b5c9b790639508cb289e76461726d8496a0b694fb8a41ef309b6
```

## 6. Audit verdict

The eco corpus is strong enough for a source-grounded MTE family analysis and a cautious practice mock. It is not yet strong enough for exact-question probability claims, a current-code MEE2003 blueprint, or a claim that every older MTE topic is in the present syllabus.
