# SOP Writer Harness

A harness where an agent team collaborates to produce Standard Operating Procedures (SOPs): process analysis → procedure document → checklists → training materials → version control.

## Structure

```
.claude/
├── agents/
│   ├── process-analyst.md      — Process analysis (current workflow analysis, bottleneck identification)
│   ├── procedure-writer.md     — Procedure writing (step-by-step procedures, decision branches)
│   ├── checklist-designer.md   — Checklist design (execution checklists, quality gates)
│   ├── training-developer.md   — Training materials (learning guides, assessment questions)
│   └── version-controller.md   — Version control and cross-validation (change history, consistency checks)
├── skills/
│   ├── sop-writer/
│   │   └── SKILL.md            — Orchestrator (team coordination, workflow, error handling)
│   ├── process-mapping/
│   │   └── SKILL.md            — Process mapping methodology (extends process-analyst)
│   └── checklist-design/
│       └── SKILL.md            — Checklist design principles (extends checklist-designer)
└── CLAUDE.md                   — This file
```

## Usage

Trigger the `/sop-writer` skill, or make a natural language request such as "create an SOP."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_process_analysis.md` — Process analysis results
- `02_procedure_document.md` — Standard procedure document
- `03_checklists.md` — Checklist set
- `04_training_materials.md` — Training materials
- `05_version_control.md` — Version control and validation report
