# Proposal Writer Harness

A harness where an agent team collaborates to produce a proposal: client analysis → solution design → pricing → differentiation → design.

## Structure

```
.claude/
├── agents/
│   ├── client-analyst.md        — Client analysis (needs, decision structure, competitive landscape)
│   ├── solution-architect.md    — Solution design (technology/service composition, implementation plan)
│   ├── pricing-strategist.md    — Pricing strategy (cost, pricing model, ROI)
│   ├── differentiator.md        — Differentiation strategy (USP, competitive advantage, references)
│   └── proposal-designer.md     — Proposal integration and cross-validation (structure, design, QA)
├── skills/
│   ├── proposal-writer/
│   │   └── SKILL.md             — Orchestrator (team coordination, workflow, error handling)
│   ├── roi-calculator/
│   │   └── SKILL.md             — ROI calculation framework (extends pricing-strategist)
│   └── win-theme-builder/
│       └── SKILL.md             — Win theme building (extends differentiator)
└── CLAUDE.md                    — This file
```

## Usage

Trigger the `/proposal-writer` skill, or make a natural language request such as "write a proposal."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_client_analysis.md` — Client analysis report
- `02_solution_design.md` — Solution design
- `03_pricing_model.md` — Pricing strategy
- `04_differentiation.md` — Differentiation strategy
- `05_final_proposal.md` — Final proposal and validation report
