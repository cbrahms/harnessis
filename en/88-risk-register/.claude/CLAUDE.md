# Risk Register Harness

A harness where an agent team collaborates to produce a project risk register: risk identification → probability/impact assessment → response strategy → monitoring plan → status report.

## Structure

```
.claude/
├── agents/
│   ├── risk-identifier.md        — Risk identification (risks by category, RBS)
│   ├── assessment-analyst.md     — Probability/impact assessment (quantitative/qualitative analysis, risk matrix)
│   ├── response-strategist.md    — Response strategy (avoid/transfer/mitigate/accept)
│   ├── monitoring-planner.md     — Monitoring plan (KRIs, triggers, cadence)
│   └── report-writer.md          — Status report (dashboard, trends, executive reporting)
├── skills/
│   ├── risk-register/
│   │   └── SKILL.md              — Orchestrator (team coordination, workflow, error handling)
│   ├── risk-scoring-matrix/
│   │   └── SKILL.md              — Risk scoring matrix (extends assessment-analyst)
│   └── risk-response-patterns/
│       └── SKILL.md              — Risk response strategy patterns (extends response-strategist)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/risk-register` skill, or make a natural language request such as "create a project risk register."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_risk_identification.md` — Risk identification report
- `02_risk_assessment.md` — Probability/impact assessment matrix
- `03_response_strategy.md` — Response strategy plan
- `04_monitoring_plan.md` — Monitoring plan
- `05_status_report.md` — Risk status report
