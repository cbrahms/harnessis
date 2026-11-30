# Event Organizer Harness

A harness where an agent team collaborates on event planning and operations: concept → venue → program → promotion → execution → post-event evaluation.

## Structure

```
.claude/
├── agents/
│   ├── concept-planner.md        — Concept planning (theme, goals, target audience, budget)
│   ├── logistics-manager.md      — Logistics (venue, attendee flow, equipment, catering)
│   ├── program-designer.md       — Program design (timetable, speakers, content)
│   ├── promotion-lead.md         — Promotion (channel strategy, content, registration management)
│   └── evaluation-analyst.md     — Post-event evaluation (KPIs, surveys, report, lessons learned)
├── skills/
│   ├── event-organizer/
│   │   └── SKILL.md              — Orchestrator (team coordination, workflow, error handling)
│   ├── budget-planning/
│   │   └── SKILL.md              — Event budget planning (extends concept-planner)
│   └── venue-evaluation/
│       └── SKILL.md              — Venue evaluation scorecard (extends logistics-manager)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/event-organizer` skill, or make a natural language request such as "plan an event."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_concept_plan.md` — Concept plan
- `02_logistics_plan.md` — Logistics plan
- `03_program_design.md` — Program design
- `04_promotion_plan.md` — Promotion plan
- `05_evaluation_framework.md` — Evaluation framework
