# Personal Finance Harness

A harness where an agent team collaborates to produce a personal finance plan: income/expense analysis → budget design → investment strategy → tax-saving measures → retirement planning.

## Structure

```
.claude/
├── agents/
│   ├── financial-analyst.md   — Financial analysis (income/expense breakdown, financial health diagnosis)
│   ├── budget-planner.md      — Budget design (per-category budgets, savings goals)
│   ├── investment-advisor.md  — Investment strategy (asset allocation, portfolio design)
│   ├── tax-strategist.md      — Tax-saving strategy (tax optimization, deduction utilization)
│   └── finance-reviewer.md    — Cross-validation (analysis ↔ budget ↔ investment ↔ tax consistency)
├── skills/
│   ├── personal-finance/
│   │   └── SKILL.md           — Orchestrator (team coordination, workflow, error handling)
│   ├── compound-interest-simulator/
│   │   └── SKILL.md           — Compound interest simulator (for investment-advisor)
│   └── financial-ratio-analyzer/
│       └── SKILL.md           — Financial ratio analyzer (for financial-analyst)
└── CLAUDE.md                  — This file
```

## Usage

Trigger the `/personal-finance` skill, or make a natural language request such as "help me manage my finances."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_financial_analysis.md` — Income/expense analysis + financial health diagnosis
- `02_budget_plan.md` — Budget design + savings plan
- `03_investment_strategy.md` — Investment strategy + portfolio
- `04_tax_strategy.md` — Tax-saving measures + retirement plan
- `05_review_report.md` — Review report
