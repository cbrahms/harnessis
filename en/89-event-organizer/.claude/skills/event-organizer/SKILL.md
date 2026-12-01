---
name: event-organizer
description: "A full pipeline where an agent team collaborates to produce an event's concept plan, venue/logistics, program design, promotion, execution plan, and post-event evaluation in one pass. Use this skill for all event planning and operations, such as 'plan an event', 'prepare an event', 'plan a conference', 'prepare a seminar', 'design a workshop', 'networking event', 'plan an exhibition', 'plan a festival', 'event program', 'event promotion', 'event checklist', or 'event budget'. Applies to every scale, from small team gatherings to large conferences. Note: actually booking venues, processing payments, operating live streaming technology in real time, and producing physical printed materials are outside this skill's scope."
---

# Event Organizer — Full Event Planning & Operations Pipeline

An agent team collaborates to produce an event's concept → venue → program → promotion → execution → post-event evaluation in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| concept-planner | `.claude/agents/concept-planner.md` | Concept, goals, target audience, budget | concept-planner |
| logistics-manager | `.claude/agents/logistics-manager.md` | Venue, attendee flow, equipment, safety | logistics-manager |
| program-designer | `.claude/agents/program-designer.md` | Timetable, sessions, speakers | program-designer |
| promotion-lead | `.claude/agents/promotion-lead.md` | Channel strategy, promotional content, registration | promotion-lead |
| evaluation-analyst | `.claude/agents/evaluation-analyst.md` | KPIs, surveys, ROI, lessons learned | evaluation-analyst |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Event purpose**: What the event is for
    - **Event type**: Conference/seminar/workshop/networking/exhibition/festival, etc.
    - **Scale**: Expected number of attendees
    - **Budget** (optional): Total budget or per-person budget
    - **Date/venue** (optional): Confirmed or preferred conditions
    - **Constraints** (optional): Special requirements
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing material is provided, copy it to `_workspace/` and adjust the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Concept planning | planner | None | `_workspace/01_concept_plan.md` |
| 2a | Logistics | logistics | Task 1 | `_workspace/02_logistics_plan.md` |
| 2b | Program design | designer | Task 1 | `_workspace/03_program_design.md` |
| 3 | Promotion plan | promotion | Tasks 1, 2a, 2b | `_workspace/04_promotion_plan.md` |
| 4 | Evaluation framework | analyst | Tasks 1, 2a, 2b, 3 | `_workspace/05_evaluation_framework.md` |

Tasks 2a (logistics) and 2b (program) **run in parallel**. Both depend only on Task 1 (concept).

**Inter-agent communication flow:**
- planner done → sends scale, budget, and format to logistics; theme, target audience, and message to designer
- logistics ↔ designer share with each other → confirm space ↔ program consistency
- logistics + designer done → send venue and program information to promotion
- promotion done → sends promotion KPIs to analyst
- analyst cross-validates all deliverables; on finding a mismatch, requests a revision (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Incorporate the analyst's consistency validation results
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Plan the whole event" | **Full Pipeline** | All 5 agents |
| "Just design the program" | **Program Mode** | planner + designer |
| "Just the event promotion strategy" | **Promotion Mode** | planner + promotion |
| "Just make an event checklist" | **Checklist Mode** | logistics alone |
| "Make a post-event evaluation report" (after the event) | **Evaluation Mode** | analyst alone |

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
| Insufficient event information | planner provides a default template by event type, marked "[needs detail]" |
| Budget undecided | Provide scenarios for three scales (small/medium/large) |
| Venue undecided | logistics provides a requirements checklist and recommendation criteria |
| Agent failure | Retry once → if it fails again, proceed without that deliverable |
| Consistency mismatch | analyst requests a revision → rework (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Plan a 200-person AI technology conference. Budget is ₩50M, and I'd like to hold it in Seoul next month."
**Expected result**:
- Concept: AI conference theme and slogan, SMART goals, budget allocation
- Logistics: Venue requirements for 200 people in Seoul, attendee flow, D-day timeline
- Program: Keynote + 5–6 sessions, speaker profiles, MC cue sheet
- Promotion: D-60 timeline, social media series, email sequence
- Evaluation: KPI measurement system, survey, ROI analysis framework

### Partial Request Flow
**Prompt**: "Just put together the program for next week's team workshop. 20 people, half a day."
**Expected result**:
- Program Mode (planner + designer)
- Half-day workshop timetable, icebreakers, interactive activities
- Concise outputs tailored to a small group

### Error Flow
**Prompt**: "Plan an event — nothing has been decided yet"
**Expected result**:
- planner proposes 5 event types (by purpose)
- Scale/budget/duration guidelines provided for each type
- After the user chooses, the full pipeline runs

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| budget-planning | `.claude/skills/budget-planning/SKILL.md` | concept-planner, logistics-manager | Budget categories, estimate template, sponsorship guide |
| venue-evaluation | `.claude/skills/venue-evaluation/SKILL.md` | logistics-manager | Venue evaluation scorecard, site visit checklist, contract checks |
