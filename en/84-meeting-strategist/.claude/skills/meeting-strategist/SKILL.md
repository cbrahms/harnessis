---
name: meeting-strategist
description: "A full pipeline where an agent team collaborates to produce meeting strategy documents from agenda structure design → background research → decision framework → minutes template → follow-up plan in one pass. Use this skill for all meeting preparation, such as 'prepare for a meeting', 'create a meeting agenda', 'meeting prep materials', 'meeting strategy', 'design a decision meeting', 'board agenda', 'project kickoff meeting', 'team meeting prep', or 'workshop design'. If an agenda already exists, supports writing the background, framework, and templates. Note: actually running the meeting (operating video conferencing systems), booking meeting rooms, and coordinating attendees' schedules are outside this skill's scope."
---

# Meeting Strategist — Full Meeting Strategy Document Pipeline

An agent team collaborates to produce meeting strategy documents — agenda structure design → background research → decision framework → minutes template → follow-up plan — in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| agenda-architect | `.claude/agents/agenda-architect.md` | Agenda structure, time allocation, attendee roles | agenda-architect |
| background-researcher | `.claude/agents/background-researcher.md` | Background data, stakeholders, case research | background-researcher |
| framework-designer | `.claude/agents/framework-designer.md` | Decision criteria, option matrix, consensus method | framework-designer |
| template-builder | `.claude/agents/template-builder.md` | Minutes, record, and tracker templates | template-builder |
| followup-planner | `.claude/agents/followup-planner.md` | Execution tracking, cross-validation | followup-planner |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Meeting type**: Regular report/decision/brainstorming/problem-solving/kickoff/retrospective
    - **Meeting purpose**: The specific goal to achieve
    - **Attendees**: Number, roles, seniority
    - **Time**: Planned duration
    - **Existing material** (optional): Previous minutes, draft agenda, related reports
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Agenda structure design | architect | None | `_workspace/01_agenda_design.md` |
| 2a | Background research | researcher | Task 1 | `_workspace/02_background_brief.md` |
| 2b | Decision framework | designer | Task 1 | `_workspace/03_decision_framework.md` |
| 3 | Document templates | builder | Tasks 1, 2b | `_workspace/04_meeting_templates.md` |
| 4 | Follow-up plan and validation | planner | Tasks 2a, 2b, 3 | `_workspace/05_followup_plan.md` |

Tasks 2a (background) and 2b (framework) **run in parallel**. Both depend only on Task 1 (agenda).

**Inter-agent communication flow:**
- architect done → sends the list of needed background materials to researcher, decision items + initial options to designer
- researcher done → sends data + constraints to designer, advance information to builder
- designer done → sends record forms + voting forms to builder
- planner cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the validation report has been addressed
3. Report the final summary to the user:
    - Agenda design — `01_agenda_design.md`
    - Background brief — `02_background_brief.md`
    - Decision framework — `03_decision_framework.md`
    - Meeting document templates — `04_meeting_templates.md`
    - Follow-up plan — `05_followup_plan.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Prepare for the meeting", "full meeting strategy documents" | **Full Pipeline** | All 5 agents |
| "Just write the agenda" | **Agenda Mode** | architect + planner |
| "Research background for this agenda" (agenda provided) | **Research Mode** | researcher + planner |
| "Just the decision framework" | **Framework Mode** | designer + planner |
| "Just make a minutes template" | **Template Mode** | builder alone |

**Using existing files**: If the user provides an agenda, previous minutes, etc., skip the corresponding stages.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Meeting purpose unclear | Ask the user to confirm the meeting type and goal |
| No attendee information | Design with generic roles (facilitator/note-taker/attendees) |
| Web search fails | Work from user-provided material and general knowledge, noting "external data not secured" |
| Agent failure | Retry once → if it fails again, proceed without that deliverable |
| 🔴 found in validation | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Prepare next week's executive meeting. The goal is to finalize the H2 2025 business plan, with 3 agenda items: whether to enter a new business, a hiring plan, and marketing budget allocation. Attendees are the CEO, CFO, COO, marketing director, and HR director. It's a 2-hour meeting."
**Expected result**:
- Agenda design: Time allocation, format, and success criteria for all 3 items
- Background: Data, stakeholder analysis, and benchmarks per item
- Framework: Evaluation criteria, option matrices, and RAPID for all 3 items
- Templates: Minutes, decision record, action item tracker
- Follow-up: Execution plan + all consistency matrix items confirmed

### Existing Agenda Flow
**Prompt**: "Create background materials and a framework for this agenda" + agenda file provided
**Expected result**:
- Agenda design skipped
- Provided agenda copied to `_workspace/01_agenda_design.md`
- researcher + designer + builder + planner deployed

### Error Flow
**Prompt**: "Prepare for a team meeting"
**Expected result**:
- Since the purpose and agenda are unclear, ask the user clarifying questions
- Proceed based on the answers
- Validation report notes "Estimated from user input — agenda needs to be finalized"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| decision-frameworks | `.claude/skills/decision-frameworks/SKILL.md` | framework-designer | DACI, weighted matrix, expected value analysis, consensus methods |
| facilitation-techniques | `.claude/skills/facilitation-techniques/SKILL.md` | agenda-architect, followup-planner | Facilitation techniques, time management, retrospective patterns |
