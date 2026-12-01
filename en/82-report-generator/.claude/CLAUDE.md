# Report Generator Harness

A harness where an agent team collaborates to produce business reports: data collection → analysis → visualization → writing → summary.

## Structure

```
.claude/
├── agents/
│   ├── data-collector.md       — Data collection (source discovery, figure extraction, cleaning)
│   ├── analyst.md              — Data analysis (statistics, trends, insights)
│   ├── visualizer.md           — Visualization design (charts, tables, infographic specs)
│   ├── report-writer.md        — Report writing (structured report authoring)
│   └── executive-summarizer.md — Summary and cross-validation (key summary, consistency checks)
├── skills/
│   ├── report-generator/
│   │   └── SKILL.md            — Orchestrator (team coordination, workflow, error handling)
│   ├── data-visualization-guide/
│   │   └── SKILL.md            — Data visualization guide (extends visualizer)
│   └── kpi-dashboard-patterns/
│       └── SKILL.md            — KPI dashboard design patterns (extends analyst)
└── CLAUDE.md                   — This file
```

## Usage

Trigger the `/report-generator` skill, or make a natural language request such as "create a business report."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_data_collection.md` — Collected data
- `02_analysis_report.md` — Analysis results
- `03_visualization_spec.md` — Visualization spec
- `04_full_report.md` — Final report
- `05_executive_summary.md` — Executive summary and validation report
