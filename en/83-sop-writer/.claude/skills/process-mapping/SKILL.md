---
name: process-mapping
description: "Process mapping methodology. Mapping techniques and notation the process-analyst agent references when analyzing and visualizing workflows. Use for requests such as 'SIPOC', 'process map', or 'Value Stream Map'. Note: building BPM systems and developing automation are out of scope."
---

# Process Mapping — Process Mapping Methodology

Mapping techniques that raise the quality of the process-analyst agent's workflow analysis.

## SIPOC Analysis Framework

### SIPOC Template

| S (Supplier) | I (Input) | P (Process) | O (Output) | C (Customer) |
|-------------|-----------|-------------|-----------|-------------|
| Supplier/previous step | Input resources/information | Core process | Output | Customer/next step |

### Writing Rules
1. **Process first** — define the 5–7 core process steps first
2. **Output next** — state each step's output
3. **Identify Customers** — who receives the outputs
4. **Trace Inputs backward** — inputs needed to perform the process
5. **Identify Suppliers** — who provides the inputs

### Example: Customer Order Processing

| S | I | P | O | C |
|---|---|---|---|---|
| Customer | Order form | 1. Receive order | Receipt confirmation | Customer |
| Inventory system | Stock information | 2. Check stock | Availability | Logistics team |
| Payment system | Payment information | 3. Process payment | Payment complete | Finance team |
| Logistics team | Products | 4. Pack/ship | Waybill | Carrier |
| Carrier | Waybill | 5. Deliver | Delivery confirmation | Customer |

## Process Map Notation

### Simplified BPMN Notation

| Symbol | Mermaid | Meaning |
|--------|---------|---------|
| Circle | `((Start))` | Start/end event |
| Rectangle | `[Task]` | Task/activity |
| Diamond | `{Decision}` | Gateway (branch) |
| Swim lane | `subgraph` | Department/role separation |

### Cross-Functional Map (Swim Lane)

```mermaid
flowchart TD
    subgraph Customer["Customer"]
        A([Order request]) --> B[Fill out order form]
    end
    subgraph Sales["Sales team"]
        B --> C[Receive order]
        C --> D{Check stock}
    end
    subgraph Logistics["Logistics team"]
        D -->|In stock| E[Issue shipping order]
        E --> F[Pack/ship]
    end
    subgraph Sales2["Sales team"]
        D -->|Out of stock| G[Notify customer]
        F --> H[Confirm delivery]
    end
```

## Value Stream Mapping (VSM)

### Current-State Process Metrics

| Metric | Abbreviation | Description | Calculation |
|--------|-------------|-------------|-------------|
| Lead time | LT | Total time from start to finish | Waiting + processing |
| Processing time | PT | Actual working time | Pure value-adding activity |
| Wait time | WT | Waiting between steps | LT - PT |
| Efficiency | PCE | Process cycle efficiency | PT / LT × 100 |

### VSM Analysis Template

```
Step 1: [Task name]
  Processing time: 30 min
  Wait time: 2 hours
  Owner: Sales team
  Tool: CRM
  Bottleneck: ■ (yes/no)

Step 2: [Task name]
  ...

Total lead time: 24 hours
Total processing time: 3 hours
PCE: 12.5% → improvement target: 30%
```

## RACI Matrix

| Role | Meaning | Rule |
|------|---------|------|
| **R** (Responsible) | Does the work | At least 1 per activity |
| **A** (Accountable) | Final approval | Exactly 1 per activity |
| **C** (Consulted) | Advises | Input gathered beforehand |
| **I** (Informed) | Kept informed | Results shared only |

### RACI Example

| Activity | Team Lead | Owner | QA | Executive |
|----------|-----------|-------|-----|-----------|
| Define requirements | A | R | C | I |
| Draft procedure | C | R | I | - |
| Review/approve | A | I | R | I |
| Distribute | A | R | - | I |

## Bottleneck/Waste Identification Checklist

### The 8 Wastes (TIM WOODS)

| Waste | Description | SOP Application |
|-------|-------------|-----------------|
| **T**ransport | Unnecessary movement/handoffs | Too many approval steps |
| **I**nventory | Excess inventory/backlog | Documents piling up awaiting processing |
| **M**otion | Unnecessary motion | Re-entering data across systems |
| **W**aiting | Waiting time | Waiting for approvals or replies |
| **O**verproduction | Producing too much | Unnecessary reports/forms |
| **O**verprocessing | Processing too much | Excessive verification steps |
| **D**efects | Defects/rework | Repeated work due to errors |
| **S**kills | Wasted talent | Overqualified people doing simple tasks |

## Quality Checklist

| Item | Standard |
|------|---------|
| SIPOC completeness | All 5 elements identified |
| Process steps | 5–15 steps (split into subprocesses if exceeded) |
| Owners stated | R/A assigned to every step |
| Time measurement | LT, PT, WT calculated |
| Bottlenecks identified | At least 1 improvement point |
