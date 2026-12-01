---
name: risk-response-patterns
description: "Risk response strategy pattern library. Referenced by the response-strategist and monitoring-planner agents when developing risk response plans. Use for requests such as 'risk response', 'mitigation strategy', or 'response plan'. Note: designing insurance products and legal risk advice are out of scope."
---

# Risk Response Patterns — Risk Response Strategy Patterns

Strengthens the response planning capabilities of the response-strategist / monitoring-planner agents.

## The 4 Response Strategies (threats)

| Strategy | Description | When Appropriate | Cost |
|----------|-------------|-----------------|------|
| **Avoid** | Eliminate the cause of the risk | Score ≥16, cause can be removed | High |
| **Transfer** | Shift responsibility to a third party | Financial impact, lack of expertise | Medium |
| **Mitigate** | Reduce probability/impact | Most risks | Medium |
| **Accept** | Bear the risk | Score ≤4, cost > benefit | Low |

### Detailed Patterns by Strategy

#### Avoid

```
Patterns:
- Reduce scope: drop high-risk features
- Change technology: substitute proven technology
- Extend schedule: secure enough time
- Change vendor: switch to a more reliable supplier

Example:
  Risk: "Stability of new technology A is unproven"
  Avoid: "Substitute proven technology B and accept limited functionality"
  Cost: ₩30M additional development, 20% fewer features
```

#### Transfer

```
Patterns:
- Insurance: disaster/accident risks
- Outsourcing: areas lacking expertise
- Contracts: penalty/incentive clauses
- Warranties: vendor performance guarantees

Example:
  Risk: "Penalties from late delivery"
  Transfer: "Contract with subcontractor with delivery-linked penalties"
  Cost: 5% increase in contract unit price
```

#### Mitigate

```
Patterns that reduce probability:
- Up-front validation (PoC, pilot)
- Education/training
- Review/inspection processes
- Redundancy/backups

Patterns that reduce impact:
- Secure reserve resources
- Prepare alternatives
- Phased (incremental) implementation
- Stronger monitoring

Example:
  Risk: "Loss of key personnel" (probability 3, impact 5 = 15)
  Mitigate: "Knowledge-sharing sessions + designated backup staff"
  Residual: probability 3, impact 3 = 9 (🟡)
```

#### Accept

```
Active acceptance:
- Allocate a contingency reserve
- Prepare a fallback (Plan B)
- Set triggers + response procedure

Passive acceptance:
- Deal with it if it occurs (score ≤4)
- Response is not worth the cost
```

## Risk Response Plan Template

```markdown
## Risk R01: [Risk name]

### Current Assessment
- Probability: [N] / Impact: [N] / Score: [N×N] / Rating: [color]

### Response Strategy: [avoid/transfer/mitigate/accept]

### Response Actions
| # | Action | Owner | Deadline | Cost | Status |
|---|--------|-------|----------|------|--------|
| 1 | [specific action] | [name] | [date] | [amount] | In progress |
| 2 | [specific action] | [name] | [date] | [amount] | Not started |

### Residual Risk
- Post-response probability: [N] / Impact: [N] / Score: [N×N]

### Trigger/Early Warning
- KRI: Activate when [indicator] > [threshold]
- Monitoring frequency: [weekly/monthly]

### Fallback Plan (Plan B)
- [Next-best option if the response fails]
```

## Risk Monitoring Dashboard

### Risk Heat Map (current vs. target)

```
Current state:
🔴 Extreme: 2 (R01, R05)
🟠 High: 3 (R02, R07, R09)
🟡 Moderate: 5
🟢 Low: 8

Target after response:
🔴 Extreme: 0
🟠 High: 1 (R05)
🟡 Moderate: 4
🟢 Low: 13
```

### Trend Tracking

| Risk | Last Month | This Month | Trend | Reason |
|------|-----------|-----------|-------|--------|
| R01 | 🔴 20 | 🟠 12 | ↓ Improving | Mitigation took effect |
| R05 | 🟠 15 | 🔴 16 | ↑ Worsening | New issue discovered |

## Quality Checklist

| Item | Standard |
|------|---------|
| Response strategy | Explicit choice among the 4 strategies |
| Action specificity | Owner + deadline + cost stated |
| Residual risk | Reassessed figures after response |
| Trigger | KRI + threshold set |
| Plan B | Fallback plan for extreme/high ratings |
| Cost-effectiveness | Response cost < risk EMV |
