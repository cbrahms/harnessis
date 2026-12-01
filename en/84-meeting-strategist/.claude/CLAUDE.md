# Meeting Strategist Harness

A harness where an agent team collaborates to produce meeting strategy documents: agenda structure design → background research → decision framework → minutes template → follow-up plan.

## Structure

```
.claude/
├── agents/
│   ├── agenda-architect.md        — Agenda design (meeting purpose, structure, time allocation)
│   ├── background-researcher.md   — Background research (relevant data, stakeholder analysis)
│   ├── framework-designer.md      — Decision framework (criteria, option evaluation)
│   ├── template-builder.md        — Document templates (minutes, report forms)
│   └── followup-planner.md        — Follow-up plan and cross-validation (execution tracking, QA)
├── skills/
│   ├── meeting-strategist/
│   │   └── SKILL.md               — Orchestrator (team coordination, workflow, error handling)
│   ├── decision-frameworks/
│   │   └── SKILL.md               — Decision framework library (extends framework-designer)
│   └── facilitation-techniques/
│       └── SKILL.md               — Facilitation techniques (extends agenda-architect)
└── CLAUDE.md                      — This file
```

## Usage

Trigger the `/meeting-strategist` skill, or make a natural language request such as "prepare materials for a meeting."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_agenda_design.md` — Agenda structure design
- `02_background_brief.md` — Background brief
- `03_decision_framework.md` — Decision framework
- `04_meeting_templates.md` — Minutes and report templates
- `05_followup_plan.md` — Follow-up plan and validation report
