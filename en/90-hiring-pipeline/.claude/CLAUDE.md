# Hiring Pipeline Harness

A harness where an agent team collaborates on the hiring process: JD writing → sourcing → screening → interviews → evaluation → offer.

## Structure

```
.claude/
├── agents/
│   ├── jd-writer.md              — JD writing (job description, qualifications, job posting)
│   ├── sourcing-specialist.md    — Sourcing (channel strategy, talent pool, outreach)
│   ├── screening-expert.md       — Screening (resume review, take-home assignments, phone screens)
│   ├── interview-designer.md     — Interview design (structured interviews, question design, scorecards)
│   └── offer-coordinator.md      — Evaluation & offer (final evaluation, compensation package, offer letter)
├── skills/
│   ├── hiring-pipeline/
│   │   └── SKILL.md              — Orchestrator (team coordination, workflow, error handling)
│   ├── competency-model/
│   │   └── SKILL.md              — Competency model design (extends jd-writer)
│   └── interview-scorecard/
│       └── SKILL.md              — Structured interview design (extends interview-designer)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/hiring-pipeline` skill, or make a natural language request such as "design a hiring process."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_job_description.md` — Job description and job posting
- `02_sourcing_strategy.md` — Sourcing strategy
- `03_screening_framework.md` — Screening framework
- `04_interview_design.md` — Interview design
- `05_evaluation_offer.md` — Final evaluation and offer guide
