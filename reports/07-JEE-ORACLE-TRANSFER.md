# 07 - JEE Oracle transfer and reusable workflow

Audit pass: 2026-09-25
Purpose: record what the local JEE Oracle project contributes to MEE2003 analysis, what was used in earlier MTE projects, and what must not be copied.

## 1. Project identity

The original project is at:

`/home/liebert511/Desktop/jee-oracle-read/jee-oracle/jee oracle`

It contains 14 main specification files, mostly prompts and architecture documents. The related remake and interpretation tree is at:

`/home/liebert511/Desktop/jee-oracle-remake`

The remake is not a trained JEE prediction model. Its main runnable artifact is a single-file orchestrator that uses a corpus loader, basic local statistics, optional hosted LLM calls, and a challenge-refine-report loop. Most advanced engines in the documents remain specifications.

## 2. What the original project contributes

The durable ideas are:

- Corpus separation between pure past papers, teaching material, and cross-exam material.
- A data-quality manifest before any prediction.
- A canonical question record with topic, operation, values, source, trust, and OCR state.
- A question-decomposition stage before pattern counting.
- Pattern mining by operation and family, not identical wording.
- A setter constitution inferred from repeated paper behavior.
- Marking grammar extracted from real papers and answer schemes.
- Question mutations, including surface reskin, inversion, condition change, response change, and concept fusion.
- Source origin tracing with exact, family, textbook, slide, course, and open verdicts.
- A diminishing-returns rule that says when more data or more generated questions add little value.
- A preparation-intelligence pivot when exact prediction is weakly supported.
- A post-paper outcome memory loop in the CLAPS design.

## 3. How the idea was used in COA

The COA project is the clearest direct application.

### Source and scope

- The user scope note became a firewall.
- Original sources stayed outside the derived repository.
- Current course material was separated from external or senior material.
- The scope decision was kept even when it conflicted with handout labels.

Evidence: `/home/liebert511/coa-mte/README.md:11-28` and `scope/ELC2106-MTE-SCOPE.txt`.

### Question decomposition

COA questions were reduced to:

`ask | values | shape | method | linguistics | intent | marking | trap | fusion | slides | recurrence`

Evidence: `coa-mte/reports/09-QUESTION-BONES.md:1-6` and the per-question entries.

### Setter constitution and marking grammar

COA inferred rules such as all questions compulsory, calculator use, component marks, clean arithmetic, and the repeated core families.

Evidence: `coa-mte/reports/09-QUESTION-BONES.md:8-42` and `:541-571`.

### MTE-first filtering

COA separated true MTE, re-sessional, and make-up or ETE-form papers after a user correction. The strict filter changed the forecast and rejected an over-weighted beyond-syllabus reading.

Evidence: `coa-mte/reports/12-MTE-STRICT-FILTER.md:68-145` and `coa-mte/reports/17-ADVERSARIAL-AUDIT.md:18-27`.

### Origin tracing

COA used full-corpus comparison, repeated-family analysis, exact public matches, and explicit confidence. It used verdict classes such as `VERBATIM-WEB`, `WEB-FAMILY`, `TEXTBOOK`, `SLIDE`, `COURSE`, and `UNTRACED`.

Evidence: `coa-mte/reports/05-PROVENANCE.md:1-7` and `coa-mte/reports/14-SOURCE-TRACE.md:1-64`.

### Prediction discipline

COA initially used JEE-style tiers, then corrected the interpretation after an adversarial audit. The final headline became expected marks covered, not a joint all-covered probability.

Evidence: `coa-mte/reports/16-PREDICTED-MOCK.md:1-71` and `coa-mte/reports/17-ADVERSARIAL-AUDIT.md:6-16`.

## 4. How the idea was used in DSA

DSA ported the same layers into a separate Oracle:

- 41-file sweep and source receipts.
- Scope contract with parked material.
- Paper recurrence and recycling map.
- Pattern atlas.
- Marking grammar from four solved artifacts.
- MTE-priority and slot model.
- M0 through M4 mutation algebra.
- Set-cover plateau bank.
- Holdout family replay.
- Quick Notes, Top-20, and a larger study bank.

The DSA method is summarized in `dsa-mte-oracle/PLAN.md:6-19`, `:29-63`, and `Documents/Codex/2026-09-21/li/outputs/DSA-MTE-ORACLE-V2-METHOD-AND-VALIDATION.md:17-80`.

The important adaptation is that DSA did not copy the JEE probability system. It reported family coverage, expected marks, and explicit syllabus insurance instead.

## 5. What the original implementation does not do

The local remake code is a scaffold, not a complete implementation of the written architecture.

- `CorpusClient` binds a corpus directory and checks required CSV fields.
- `source_provenance` and `source_trust` are row values, not a resolved origin ledger.
- The QIC gate checks a subset of fields and compares `source_trust` with a topic threshold. It does not implement the full documented era and LaTeX checks.
- The composite score includes placeholder metrics and simplified fallbacks.
- The BOCPD implementation is a lightweight surrogate, not the full documented changepoint method.
- Prediction synthesis is delegated to LLM prompts rather than implemented as the documented Bayesian ensemble.
- There is no complete POM persistence, backtest, source resolver, PSCI, MOAE, GRPO, SAE, CTZ, or origin matching system.
- The two code filenames are copies, not separate implementations.

The code path is still useful as a process example. It is not evidence that a sophisticated model was trained or that the written engines were implemented.

## 6. Important interpretation correction

The JEE math criteria summary was not a reliable substitute for the original file. The original file is a broad question-classification taxonomy with linguistic, representation, cognitive, structure, transfer, IRT, well-posedness, elegance, and time dimensions. The remake interpretation described a narrower chapter-count and four-question invariant story. The eco project uses the original-source principle: read the actual taxonomy, not a summary.

Evidence: `/home/liebert511/Desktop/jee-oracle-remake/interpretations/13_jee_math_criterias.md:1-80` and the correction in `COA-MTE-Oracle-Pattern-Audit.md:12-16`.

## 7. What is imported into MEE2003

### Imported

1. Source authority order.
2. Scope firewall.
3. Data-quality and OCR-status ledger.
4. Canonical operation records.
5. Setter constitution from repeated direct MTE papers.
6. M0 through M4 mutation algebra.
7. Marking grammar.
8. Local origin tracing with open verdicts.
9. MTE-first event filtering.
10. Adversarial audit and falsification.
11. Diminishing-returns stopping rule.
12. Preparation-intelligence fallback.

### Not imported

- Hard-coded JEE tier probabilities.
- JEE sample-size thresholds.
- Preset DRCE parameters such as `Amax = 0.87` or fixed N50 values.
- IRT estimates without student response data.
- Fourier, wavelet, changepoint, or ensemble claims for a three-paper MEE2003 set.
- Exact external-origin claims without a completed external search.
- Any statement that a generated mock is a leaked or guaranteed paper.

## 8. Eco-specific adaptation

For MEE2003, the JEE Oracle doctrine changes the unit of prediction:

- from topic forecasting to operation-family forecasting;
- from exact-question probability to expected marks and study priority;
- from 120-paper saturation claims to a visible three-paper limit;
- from coaching and cross-exam separation to current syllabus, older-code MTE, re-sessional, ETE, and external-source separation;
- from a full training loop to a post-exam POM record that can be started after the current MTE is released.

The current eco pass is therefore a preparation-intelligence system with cautious pattern evidence. That is the correct mode for the available data.

## 9. Transfer audit result

The JEE Oracle project contributed a strong analysis grammar, not a finished statistical engine. COA used that grammar well but later lost authority control. DSA used it at larger scale but inherited source and verification errors. The eco build adopts the method with a stricter small-sample rule and a visible open-state ledger.
