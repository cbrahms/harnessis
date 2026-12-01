---
name: risk-register
description: "A full pipeline where an agent team collaborates to produce a project risk register — risk identification, probability/impact assessment, response strategy, monitoring plan, and status report — in one pass. Use this skill for all project risk management, such as 'risk management', 'risk register', 'risk log', 'risk matrix', 'risk assessment', 'risk response', 'project risk management', 'risk monitoring', 'risk report', 'EMV analysis', or 'risk heat map'. Note: actuarial work, financial risk (VaR/CVaR), building real-time risk dashboard systems, and integrating ERM (enterprise risk management) software are outside this skill's scope."
---

# Risk Register — Full Project Risk Register Pipeline

An agent team collaborates to produce project risk identification → assessment → response → monitoring → reporting in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| risk-identifier | `.claude/agents/risk-identifier.md` | Risk identification, RBS | risk-identifier |
| assessment-analyst | `.claude/agents/assessment-analyst.md` | Probability/impact assessment, matrix | assessment-analyst |
| response-strategist | `.claude/agents/response-strategist.md` | Response strategy, cost-benefit | response-strategist |
| monitoring-planner | `.claude/agents/monitoring-planner.md` | KRIs, triggers, monitoring | monitoring-planner |
| report-writer | `.claude/agents/report-writer.md` | Dashboard, integrated report | report-writer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Project overview**: Name, goals, scale, duration
    - **Project type**: IT/construction/R&D/manufacturing/services, etc.
    - **Stakeholders**: Key stakeholders and their expectations
    - **Constraints** (optional): Budget, schedule, technology, regulation
    - **Existing material** (optional): Existing risk lists, past lessons learned
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing material is provided, copy it to `_workspace/` and adjust the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Risk identification | identifier | None | `_workspace/01_risk_identification.md` |
| 2 | Probability/impact assessment | analyst | Task 1 | `_workspace/02_risk_assessment.md` |
| 3 | Response strategy | strategist | Tasks 1, 2 | `_workspace/03_response_strategy.md` |
| 4 | Monitoring plan | planner | Tasks 2, 3 | `_workspace/04_monitoring_plan.md` |
| 5 | Status report | writer | Tasks 1, 2, 3, 4 | `_workspace/05_status_report.md` |

**Inter-agent communication flow:**
- identifier done → sends risk list and RBS to analyst, owners and dependencies to strategist
- analyst done → sends priorities and EMV to strategist, scoring criteria to planner
- strategist done → sends triggers and success metrics to planner, response summary to writer
- planner done → sends monitoring schedule and KRIs to writer
- writer cross-validates all deliverables; on finding a mismatch, requests a revision from the relevant agent (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Incorporate the writer's consistency validation results
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Build the full risk register" | **Full Pipeline** | All 5 agents |
| "Just identify the risks" | **Identification Mode** | identifier alone |
| "Assess this risk list" (existing list) | **Assessment Mode** | analyst + strategist + writer |
| "Just develop risk responses" | **Response Mode** | strategist + writer |
| "Make a risk status report" (existing register) | **Reporting Mode** | writer alone |

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |
| Task-based | TaskCreate/TaskUpdate | Progress tracking, dependency management |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Insufficient project information | identifier provides an industry-generic risk template, marked "[needs tailoring]" |
| No quantitative data | analyst substitutes qualitative assessment, marked "[reassess once data is available]" |
| Web search fails | Derive risks from general knowledge, noting "limited references" in the report |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the report |
| Consistency mismatch | writer requests a revision → rework (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Create a risk register for a 6-month project to replace our in-house ERP system. Budget is ₩1B and the team is 15 people."
**Expected result**:
- Identification: RBS with 6 categories, 20–30 risks, cascading risk map
- Assessment: 5×5 matrix, EMV calculations, 3–5 Critical risks
- Response: Avoid/mitigate for Critical risks, cost-benefit analysis, residual risk
- Monitoring: 10+ KRIs, weekly/monthly reviews, trigger conditions
- Report: One-page executive summary, heat map, Top 5 risks

### Existing Material Flow
**Prompt**: "Develop response strategies for this risk list and make a report" + risk list file
**Expected result**:
- Existing list copied to `_workspace/01_risk_identification.md`
- Assessment Mode: analyst + strategist + writer deployed
- identifier skipped

### Error Flow
**Prompt**: "Make a risk register — the project is still in the planning stage"
**Expected result**:
- identifier marks "[Planning stage]" and derives generic project risks + planning-stage-specific risks
- Insufficient quantitative data → analyst works mainly with qualitative assessment
- Report recommends "Planning stage — reassess once details are defined"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| risk-scoring-matrix | `.claude/skills/risk-scoring-matrix/SKILL.md` | assessment-analyst | 5x5 matrix, RBS, EMV, sensitivity analysis |
| risk-response-patterns | `.claude/skills/risk-response-patterns/SKILL.md` | response-strategist, monitoring-planner | 4 response strategies, response plan, monitoring |
