---
name: checklist-design
description: "Checklist design principles. Referenced by the checklist-designer agent when designing execution checklists and quality gates. Use for requests such as 'checklist design', 'quality gate', or 'write an inspection checklist'. Note: developing checklist apps and building automation systems are out of scope."
---

# Checklist Design — Checklist Design Principles

Design principles and patterns that raise the quality of the checklist-designer agent's checklists.

## Checklist Types

### Atul Gawande's Classification (The Checklist Manifesto)

| Type | Description | When to Use |
|------|-------------|-------------|
| DO-CONFIRM | Confirm after doing | Experts work from memory but prevent omissions |
| READ-DO | Read and execute in order | Novices/infrequent tasks/high-risk tasks |
| COMMUNICATION | Pass information between teams | Handoffs, shift changes |

### SOP-Linked Types

| Checklist Type | SOP Mapping | Examples |
|---------------|-------------|----------|
| Pre-check | Confirm preparation before starting the procedure | Equipment check, material preparation |
| Step confirmation | Confirm each procedure step is complete | Process check, quality inspection |
| Completion verification | Confirm results after the procedure ends | Final inspection, acceptance criteria |
| Periodic audit | Periodic operational status check | Monthly safety inspection, quarterly audit |

## 7 Principles of Checklist Writing

### 1. MECE (Mutually Exclusive, Collectively Exhaustive)
- No overlap between items
- Full coverage with nothing missing
- Grouped by category

### 2. One Item = One Check
**Bad**: "Check the server status and network connection"
**Good**: "Confirm the server process is running" + "Confirm the network responds to ping"

### 3. State Verifiable Criteria
**Bad**: "Check that the temperature is appropriate"
**Good**: "Confirm the temperature is within 18–22°C (measured at: center sensor)"

### 4. 5–9 Item Rule (focus on killer items)
- Select only the critical-risk items from the full list
- Split into categories if over 9 items
- Boldly remove "items that are safe to drop"

### 5. Order = Workflow
- Matches the actual work order
- Reflects dependencies (B after A is complete)

### 6. Exception Paths
- State the action to take on failure
- Include escalation criteria

### 7. Periodic Revision
- Incorporate usage feedback (quarterly)
- Update immediately after accidents/incidents

## Checklist Templates

### READ-DO Checklist (step-by-step execution)

```markdown
# [Task name] Checklist
- Version: v1.0 | Last modified: 2025-01-15 | Approved by: [Approver]

## Preparation
- [ ] Are the required tools/materials ready?
- [ ] Is work authorization confirmed?
- [ ] Have the previous step's outputs been handed over?

## Execution Steps
- [ ] Step 1: [specific action] → Criterion: [value/condition]
- [ ] Step 2: [specific action] → Criterion: [value/condition]
- [ ] Step 3: [specific action] → Criterion: [value/condition]

## Completion Check
- [ ] Does the output meet the criterion: [criterion]
- [ ] Has it been handed over to the next step's owner?

## On Failure
- Items below standard → report to [owner]
- If rework is needed → see [procedure]
```

### DO-CONFIRM Checklist (after-the-fact confirmation)

```markdown
# [Task name] Confirmation Checklist
- Date/time: ______ | Checked by: ______

| # | Check Item | Criterion | Result | Notes |
|---|-----------|-----------|--------|-------|
| 1 | [item] | [criterion] | □Pass □Fail | |
| 2 | [item] | [criterion] | □Pass □Fail | |

- ___ passed and ___ failed out of ___ total
- Corrective action for failures: ___________________
```

## Quality Gate Design

### Setting Gate Criteria

| Element | Description |
|---------|-------------|
| Entry criteria | Minimum conditions to undergo gate review |
| Mandatory items | Must pass (a single failure means fail) |
| Optional items | Conditional pass possible even if failed |
| Pass criteria | 100% of mandatory + at least N% of optional |
| Conditional pass | Temporarily allowed when a corrective action plan is submitted |

### Gate Review Process

```
1. Submit outputs (to the gate owner)
2. Checklist-based review
3. Verdict: PASS / CONDITIONAL / FAIL
4. CONDITIONAL: set a correction deadline → re-review
5. FAIL: return to the previous step → rework
```

## Checklist Quality Meta-Checklist

| Item | Standard |
|------|---------|
| Item count | 5–9 per category |
| Verification criteria | Quantitative criterion on every item |
| Exception path | Action on failure stated |
| Responsible party | Checker/approver stated |
| Version information | Version, date, approver |
| Terminology consistency | Same terms as the SOP procedure |
