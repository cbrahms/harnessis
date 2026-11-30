---
name: translation-quality-mqm
description: "A quality-reviewer extension skill providing the MQM (Multidimensional Quality Metrics) translation quality evaluation framework, error classification system, severity weights, and scoring formulas. Use when quantitative translation quality verification is needed — 'MQM evaluation,' 'translation quality score,' 'error classification,' 'translation QA,' 'quality metrics,' and similar requests. Note: performing the translation itself or applying localization is outside this skill's scope."
---

# Translation Quality MQM — Translation Quality Evaluation Framework

The MQM error classification, severity system, and scoring formulas the quality-reviewer agent applies during translation quality verification.

## Target Agents

`quality-reviewer` — applies this skill's MQM framework directly to translation quality evaluation.

## MQM Error Classification

### Level 1: Major Dimensions (7)

| Dimension | Code | Description | Weight |
|-----------|------|-------------|--------|
| **Accuracy** | ACC | Faithful transfer of source meaning | x2.0 |
| **Fluency** | FLU | Naturalness in the target language | x1.5 |
| **Terminology** | TER | Term consistency and correctness | x1.5 |
| **Style** | STY | Register appropriate to the text type | x1.0 |
| **Locale** | LOC | Compliance with localization conventions | x1.5 |
| **Design** | DES | Formatting, layout, markup | x0.5 |
| **Verity** | VER | Factual and referential correctness | x2.0 |

### Level 2: Detailed Error Types

#### ACC (Accuracy)
| Code | Type | Description | Example |
|------|------|-------------|---------|
| ACC-ADD | Over-translation | Adding information absent from the source | "good" → "very good" |
| ACC-OMI | Omission | Source information left untranslated | Part of a sentence dropped |
| ACC-MIS | Mistranslation | Meaning distorted | "decrease" → "increase" |
| ACC-UNT | Untranslated | Source left as-is | English kept where translation was required |
| ACC-AMB | Ambiguity | Ambiguous translation | Two readings possible |

#### FLU (Fluency)
| Code | Type | Description |
|------|------|-------------|
| FLU-GRA | Grammar error | Particles, endings, tense, agreement |
| FLU-PUN | Punctuation error | Commas, periods, brackets |
| FLU-SPE | Spelling error | Typos, spacing |
| FLU-REG | Register | Inappropriate formality level |
| FLU-AWK | Awkwardness | Grammatical but unnatural |

#### TER (Terminology)
| Code | Type | Description |
|------|------|-------------|
| TER-INC | Term inconsistency | Translation differs from the glossary |
| TER-DNT | DNT violation | Translated a Do-Not-Translate term |
| TER-WRG | Wrong term | Differs from the industry standard |

#### LOC (Locale)
| Code | Type | Description |
|------|------|-------------|
| LOC-DAT | Date format | Local date format not applied |
| LOC-NUM | Number format | Thousands separators, decimal point |
| LOC-CUR | Currency format | Currency symbols, units |
| LOC-UNI | Measurement | Meters/feet, Celsius/Fahrenheit |
| LOC-CUL | Cultural misfit | Expression conflicting with local culture |

## Severity Levels

| Level | Code | Deduction | Criteria |
|-------|------|-----------|----------|
| **Critical** | CRI | 25 pts | Meaning fully distorted, legal risk, offensive expression |
| **Major** | MAJ | 10 pts | Meaning partially damaged, user confusion |
| **Minor** | MIN | 1 pt | Stylistic preference, mild awkwardness |

## Scoring Formula

```
raw score = SUM(per-error severity score x dimension weight)
score per word = raw score / total words x 1000

Quality grades:
  0–5    → Excellent (publishable)
  5–15   → Good (publish after minor fixes)
  15–30  → Acceptable (revision needed)
  30–50  → Poor (major revision needed)
  50+    → Reject (retranslation needed)
```

## Quality Evaluation Report Template

```markdown
# Translation Quality Evaluation Report

## Evaluation Summary
- Source / target language: [X → Y]
- Total words: [N]
- Evaluation standard: MQM v3.0
- Final score: [X.X] / Grade: [Excellent|Good|Acceptable|Poor|Reject]

## Error Distribution

| Dimension | CRI | MAJ | MIN | Weighted Subtotal |
|-----------|-----|-----|-----|-------------------|
| Accuracy (ACC) | 0 | 0 | 0 | 0 |
| Fluency (FLU) | 0 | 0 | 0 | 0 |
| Terminology (TER) | 0 | 0 | 0 | 0 |
| Style (STY) | 0 | 0 | 0 | 0 |
| Locale (LOC) | 0 | 0 | 0 | 0 |
| Design (DES) | 0 | 0 | 0 | 0 |
| Verity (VER) | 0 | 0 | 0 | 0 |
| **Total** | 0 | 0 | 0 | **0** |

## Detailed Error List

| # | Location | Source | Translation | Error Code | Severity | Fix Suggestion |
|---|----------|--------|-------------|-----------|----------|----------------|
| 1 | p.3 L12 | ... | ... | ACC-MIS | MAJ | ... |

## Positive Findings
- [describe what was done well]

## Recommendations
1. [highest-priority fix]
2. [improvement direction]
```

## Priority Verification Items by Domain

| Domain | Top Priority | Special Attention |
|--------|--------------|-------------------|
| **Legal** | ACC accuracy, VER verity | Legal term accuracy, clause number matching |
| **Medical** | ACC accuracy, TER terminology | Medical terms, dosage/unit accuracy |
| **Marketing** | FLU fluency, STY style | Cultural resonance, tone & voice |
| **Tech/IT** | TER terminology, ACC accuracy | UI string length, variable preservation |
| **Games** | FLU fluency, LOC locale | Character voice, cultural references |
| **Finance** | ACC accuracy, VER verity | Numbers, currency, regulatory compliance |

## Common Pitfalls by Language Pair

### English → Korean
| Pitfall | Description | Correct Handling |
|---------|-------------|------------------|
| Passive overuse | Translating English passives literally | Convert to active voice |
| Excessive translationese | Repeating stilted constructions | Natural Korean sentences |
| Subject overuse | Repeating English-style subjects | Omit subjects where context allows |
| Article translation | Rendering "the/a" as demonstratives | Usually omit |

### English → Japanese
| Pitfall | Description | Correct Handling |
|---------|-------------|------------------|
| Honorific level | Choosing keigo without context | Match keigo level to the audience |
| Katakana overuse | All loanwords in katakana | Check established kanji terms |
| Sentence length | Keeping long English sentences | Split into short Japanese sentences |
