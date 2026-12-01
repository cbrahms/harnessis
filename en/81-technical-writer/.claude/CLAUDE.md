# Technical Writer Harness

A harness where an agent team collaborates to produce technical documentation: structure design → writing → diagrams → review → version control.

## Structure

```
.claude/
├── agents/
│   ├── info-architect.md      — Information architecture (structure design, table of contents, audience analysis)
│   ├── doc-writer.md          — Writer (body text, code examples, tutorials)
│   ├── diagram-maker.md       — Diagrams (Mermaid, visual aids)
│   ├── tech-reviewer.md       — Technical reviewer (accuracy, completeness, consistency checks)
│   └── version-controller.md  — Version control (change history, metadata, publishing)
├── skills/
│   ├── technical-writer/
│   │   └── SKILL.md           — Orchestrator (team coordination, workflow, error handling)
│   ├── diagram-patterns/
│   │   └── SKILL.md           — Mermaid diagram pattern library (extends diagram-maker)
│   ├── api-doc-standards/
│   │   └── SKILL.md           — API documentation standards (extends doc-writer)
│   └── code-example-patterns/
│       └── SKILL.md           — Code example pattern library (extends doc-writer)
└── CLAUDE.md                  — This file
```

## Usage

Trigger the `/technical-writer` skill, or make a natural language request such as "write technical documentation."

## Deliverables

All deliverables are stored in the `_workspace/` directory:
- `00_input.md` — Organized user input
- `01_doc_structure.md` — Document structure design
- `02_doc_draft.md` — Document body draft
- `03_diagrams.md` — Diagram collection
- `04_review_report.md` — Technical review report
- `05_version_meta.md` — Version control metadata
