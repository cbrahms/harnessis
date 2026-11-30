# Wedding Planner Harness

A harness where an agent team collaborates to produce comprehensive wedding preparation materials: timeline design → budget sheet → vendor comparison → checklist → invitation wording.

## Structure

```
.claude/
├── agents/
│   ├── timeline-designer.md   — Timeline design (countdown from the wedding day, monthly tasks)
│   ├── budget-controller.md   — Budget management (per-item allocation, tracking, savings)
│   ├── vendor-analyst.md      — Vendor comparison (venues, studio/dress/makeup, honeymoon research)
│   ├── checklist-builder.md   — Checklist + invitations (to-dos, wording)
│   └── wedding-reviewer.md    — Cross-validation (timeline ↔ budget ↔ vendors ↔ checklist consistency)
├── skills/
│   ├── wedding-planner/
│   │   └── SKILL.md           — Orchestrator (team coordination, workflow, error handling)
│   ├── vendor-negotiation-guide/
│   │   └── SKILL.md           — Wedding vendor comparison & negotiation guide (for vendor-analyst)
│   └── wedding-budget-optimizer/
│       └── SKILL.md           — Wedding budget optimization (for budget-controller)
└── CLAUDE.md                  — This file
```

## Usage

Trigger the `/wedding-planner` skill, or make a natural language request such as "help me prepare for my wedding."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_timeline.md` — Wedding preparation timeline
- `02_budget.md` — Budget sheet
- `03_vendor_comparison.md` — Vendor comparison
- `04_checklist_invitation.md` — Checklist + invitation wording
- `05_review_report.md` — Review report
