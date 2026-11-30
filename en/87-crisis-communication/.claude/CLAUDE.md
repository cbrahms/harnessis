# Crisis Communication Harness

A harness where, when a crisis occurs, an agent team collaborates to produce an integrated crisis communication package: situation assessment → message strategy → press release → Q&A → monitoring.

## Structure

```
.claude/
├── agents/
│   ├── situation-analyst.md      — Situation analysis (facts, stakeholders, crisis level)
│   ├── message-strategist.md     — Message strategy (key messages, tone, channel strategy)
│   ├── press-release-writer.md   — Press releases (official statements, timeline)
│   ├── qa-preparer.md            — Q&A preparation (anticipated questions, answer guide, briefing sheet)
│   └── media-monitor.md          — Media monitoring (sentiment tracking, risk detection, follow-up)
├── skills/
│   ├── crisis-communication/
│   │   └── SKILL.md              — Orchestrator (team coordination, workflow, error handling)
│   ├── stakeholder-mapping/
│   │   └── SKILL.md              — Stakeholder mapping framework (extends situation-analyst)
│   └── media-response-templates/
│       └── SKILL.md              — Media response templates (extends press-release-writer)
└── CLAUDE.md                     — This file
```

## Usage

Trigger the `/crisis-communication` skill, or make a natural language request such as "prepare our crisis communications."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_situation_analysis.md` — Situation analysis report
- `02_message_strategy.md` — Message strategy
- `03_press_release.md` — Press release/official statement
- `04_qa_briefing.md` — Q&A briefing sheet
- `05_monitoring_plan.md` — Monitoring plan and follow-up guide
