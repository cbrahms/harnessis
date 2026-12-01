---
name: decision-frameworks
description: "Decision framework library. Referenced by the framework-designer agent when designing decision structures for meetings. Use for requests such as 'decision matrix', 'DACI', or 'option evaluation'. Note: building actual voting systems or decision automation tools is out of scope."
---

# Decision Frameworks — Decision Framework Library

A collection of frameworks that strengthen the framework-designer agent's decision structure design.

## Framework by Decision Type

| Decision Type | Complexity | Recommended Framework | Suitable Meeting |
|--------------|-----------|----------------------|------------------|
| Binary choice | Low | Pros/cons table | 10-min stand-up |
| Choosing among multiple options | Medium | Weighted scoring matrix | 30-min decision meeting |
| Strategic direction | High | DACI + scenarios | 60-min strategy meeting |
| Resource allocation | High | Priority matrix | Quarterly planning |
| Risk judgment | High | Expected value analysis | Executive briefing |

## DACI Framework

| Role | Description | Count |
|------|-------------|-------|
| **D**river | Drives the decision process | 1 |
| **A**pprover | Gives final approval | 1 |
| **C**ontributor | Provides input/information | N |
| **I**nformed | Notified of the outcome | N |

### DACI Document Template

```markdown
## Decision: [Title]
- Deadline: 2025-01-31
- Driver: [name/title]
- Approver: [name/title]
- Contributors: [list of names]
- Informed: [list of names]

### Background
[Why this decision is needed]

### Options
| Option | Description | Pros | Cons | Cost | Timeline |
|--------|-------------|------|------|------|----------|
| A | ... | ... | ... | ... | ... |
| B | ... | ... | ... | ... | ... |

### Recommendation
[Driver's recommendation and rationale]

### Decision
[Approver's final decision] — Date: ____
```

## Weighted Scoring Matrix

### Design Procedure

```
1. Define evaluation criteria (5–7)
2. Assign weights (summing to 100%)
3. Score each option 1–5 against each criterion
4. Weighted score = score × weight
5. Compare totals → choose the highest-scoring option
```

### Template

| Criterion | Weight | Option A | Option B | Option C |
|-----------|--------|----------|----------|----------|
| Cost efficiency | 30% | 4 (1.2) | 3 (0.9) | 5 (1.5) |
| Implementation difficulty | 25% | 3 (0.75) | 5 (1.25) | 2 (0.5) |
| Strategic fit | 25% | 5 (1.25) | 3 (0.75) | 4 (1.0) |
| Risk | 20% | 4 (0.8) | 4 (0.8) | 3 (0.6) |
| **Total** | **100%** | **4.0** | **3.7** | **3.6** |

## 2x2 Priority Matrices

### Eisenhower Matrix

```
                 Urgency
            High          Low
       ┌────────────┬────────────┐
 High  │  DO NOW    │  SCHEDULE  │
       │            │            │
Impor- ├────────────┼────────────┤
tance  │  DELEGATE  │  ELIMINATE │
 Low   │            │            │
       └────────────┴────────────┘
```

### Impact-Effort Matrix

| | Low Effort | High Effort |
|---|-----------|-------------|
| **High Impact** | Quick Win (now) | Major Project (plan) |
| **Low Impact** | Fill-in (when there's slack) | Thankless Task (drop) |

## Expected Value Analysis

```
Expected value = Σ (outcome × probability)

Option A:
  Success (70%): +₩5M → ₩3.5M
  Failure (30%): -₩2M → -₩600K
  Expected value: +₩2.9M

Option B:
  Success (90%): +₩2M → ₩1.8M
  Failure (10%): -₩500K → -₩50K
  Expected value: +₩1.75M

→ By expected value, choose Option A
→ But if risk tolerance is low, choose Option B (consider the maximum loss)
```

## Methods for Reaching Consensus

| Method | Description | Best For |
|--------|-------------|----------|
| Fist of Five | Everyone shows 1–5 simultaneously | Quick consensus check |
| Dot Voting | Each person distributes stickers | Filtering many options |
| Roman Voting | 👍/👎/✊ simultaneously | Checking for/against |
| Gradients of Agreement | 8-level agreement spectrum | Subtle differences in position |
| Decision Sprint | Time-boxed discussion + vote | When time is limited |

## Quality Checklist

| Item | Standard |
|------|---------|
| Role definition | DACI or equivalent roles assigned |
| Evaluation criteria | 5–7 criteria agreed in advance |
| Number of options | 2–5 (pre-filter if more) |
| Data support | Quantitative support for each option |
| Consensus method | Voting method agreed in advance |
| Deadline | Decision deadline stated |
