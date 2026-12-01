---
name: report-generator
description: "A full pipeline where an agent team collaborates to produce a business report from data collection → analysis → visualization → writing → summary in one pass. Use this skill for all business report writing, such as 'create a business report', 'write a monthly report', 'quarterly results report', 'project report', 'market analysis report', 'management report', 'KPI report', 'data analysis report', or 'results summary'. Also supports visualization, writing, and summarization when existing data or analysis results are available. Note: building real-time BI dashboards, direct database integration, and ERP system integration are outside this skill's scope."
---

# Report Generator — Full Business Report Pipeline

An agent team collaborates to produce a business report's data collection → analysis → visualization → writing → summary in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| data-collector | `.claude/agents/data-collector.md` | Data source discovery, figure extraction, cleaning | data-collector |
| analyst | `.claude/agents/analyst.md` | Statistical analysis, trends, insights | analyst |
| visualizer | `.claude/agents/visualizer.md` | Chart, table, and diagram specs | visualizer |
| report-writer | `.claude/agents/report-writer.md` | Report structuring and writing | report-writer |
| executive-summarizer | `.claude/agents/executive-summarizer.md` | Executive summary, cross-validation | executive-summarizer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Report topic**: What the report is about
    - **Report type**: Periodic (monthly/quarterly/annual) / project / analytical
    - **Audience**: Executives / team leads / practitioners / external
    - **Period**: The period the report covers
    - **Existing material** (optional): User-provided data, analysis results, previous reports
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Data collection | collector | None | `_workspace/01_data_collection.md` |
| 2 | Data analysis | analyst | Task 1 | `_workspace/02_analysis_report.md` |
| 3a | Visualization spec | visualizer | Task 2 | `_workspace/03_visualization_spec.md` |
| 3b | Report writing | writer | Task 2 | `_workspace/04_full_report.md` |
| 4 | Summary and validation | summarizer | Tasks 3a, 3b | `_workspace/05_executive_summary.md` |

Tasks 3a (visualization) and 3b (writing) **run in parallel**. Both depend only on Task 2 (analysis).

**Inter-agent communication flow:**
- collector done → sends dataset + quality notes to analyst, quantitative data highlights to visualizer
- analyst done → sends visualization suggestions to visualizer, insights + suggested logical flow to writer
- visualizer done → sends visualization spec + placements to writer
- writer done → sends the full report to summarizer
- summarizer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the validation report has been addressed
3. Report the final summary to the user:
    - Data collection — `01_data_collection.md`
    - Analysis report — `02_analysis_report.md`
    - Visualization spec — `03_visualization_spec.md`
    - Final report — `04_full_report.md`
    - Executive summary — `05_executive_summary.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Create a business report", "full report" | **Full Pipeline** | All 5 agents |
| "Write an analysis report from this data" (data provided) | **Analysis Mode** | analyst + visualizer + writer + summarizer |
| "Summarize this report" (report provided) | **Summary Mode** | summarizer alone |
| "Just visualize this" (analysis provided) | **Visualization Mode** | visualizer + summarizer |
| "Review this report" | **Review Mode** | summarizer alone |

**Using existing files**: If the user provides existing files such as data or analysis results, skip the corresponding stages.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Web search fails | Collector works from user-provided material, noting "external data not secured" |
| Insufficient data | Analyze within available data and state which items could be added |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the validation report |
| 🔴 found in validation | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |
| Audience unclear | Apply the executive report format (PREP structure) by default |

## Test Scenarios

### Happy Path
**Prompt**: "Create a Q4 2024 revenue results report. The audience is executives."
**Expected result**:
- Data collection: Revenue-related public data and industry trends collected
- Analysis: Year-over-year comparison, quarterly trend, comparison with industry average
- Visualization: Revenue trend line chart, product mix pie chart, KPI table
- Report: PREP structure, executive tone, 3+ action items
- Summary: One-page executive summary + all consistency matrix items confirmed

### Existing Data Flow
**Prompt**: "Make an analysis report from this CSV data" + data file provided
**Expected result**:
- Data collection stage skipped
- Provided data organized into `_workspace/01_data_collection.md`
- analyst + visualizer + writer + summarizer deployed

### Error Flow
**Prompt**: "Make a market trends report — I don't have any material"
**Expected result**:
- Collector tries to secure public data via web search
- If search fails, works from general market knowledge
- Validation report notes "Data limited — web-search-based estimates used"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| data-visualization-guide | `.claude/skills/data-visualization-guide/SKILL.md` | visualizer | Chart selection framework, visualization principles, color rules |
| kpi-dashboard-patterns | `.claude/skills/kpi-dashboard-patterns/SKILL.md` | analyst, executive-summarizer | KPI definition, dashboard layout, variance/trend analysis |
