# Public Speaking Harness

A harness where an agent team collaborates to produce comprehensive public speaking materials: speech → presentation script → debate prep → anticipated Q&A answers → rehearsal guide.

## Structure

```
.claude/
├── agents/
│   ├── audience-analyst.md     — Audience analysis (target audience, context, expectations)
│   ├── speech-writer.md        — Speech/presentation writer (speeches, presentation scripts)
│   ├── debate-preparer.md      — Debate preparation (arguments, rebuttals, cross-examination)
│   ├── qa-strategist.md        — Q&A strategist (anticipated questions, answer strategy)
│   └── rehearsal-coach.md      — Rehearsal coach and cross-validation (delivery, consistency)
├── skills/
│   ├── public-speaking/
│   │   └── SKILL.md            — Orchestrator (team coordination, workflow, error handling)
│   ├── rhetoric-patterns/
│   │   └── SKILL.md            — Rhetoric pattern library (extends speech-writer)
│   └── audience-engagement/
│       └── SKILL.md            — Audience engagement strategies (extends audience-analyst)
└── CLAUDE.md                   — This file
```

## Usage

Trigger the `/public-speaking` skill, or make a natural language request such as "write a speech."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_audience_analysis.md` — Audience analysis report
- `02_speech_script.md` — Speech/presentation script
- `03_debate_prep.md` — Debate prep document
- `04_qa_playbook.md` — Anticipated Q&A playbook
- `05_rehearsal_guide.md` — Rehearsal guide and validation report
