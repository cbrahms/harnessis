---
name: side-project-launcher
description: "A pipeline where an agent team collaborates to comprehensively plan a side project. Use this skill for all side project planning, such as 'plan a side project', 'side project idea', 'toy project', 'I want to build an MVP', 'I want to try building an app', 'launch a service', 'solo development', 'indie hacking', 'weekend project', 'what tech stack should I use', or 'side hustle'. Also supports tech stack selection or MVP design when an idea already exists. Note: writing actual code, producing design mockups, and purchasing domains/servers on the user's behalf are outside this skill's scope."
---

# Side Project Launcher — Side Project Planning Pipeline

An agent team collaborates to produce idea validation → tech stack selection → MVP spec → development roadmap → launch checklist in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| idea-validator | `.claude/agents/idea-validator.md` | Market analysis, competitor research, differentiation validation | idea-validator |
| techstack-analyst | `.claude/agents/techstack-analyst.md` | Tech stack comparison, recommendation, infrastructure design | techstack-analyst |
| mvp-designer | `.claude/agents/mvp-designer.md` | Core feature definition, wireframes, spec | mvp-designer |
| roadmap-builder | `.claude/agents/roadmap-builder.md` | Development schedule, launch strategy, checklist | roadmap-builder |
| launch-reviewer | `.claude/agents/launch-reviewer.md` | Cross-validation, feasibility check | launch-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Idea**: What they want to build, the problem it solves
    - **Development skills** (optional): Technologies they can use, experience level
    - **Available time** (optional): Hours per week they can commit
    - **Budget** (optional): Monthly operating cost limit
    - **Existing files** (optional): Plans, wireframes, etc.
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Idea validation | validator | None | `_workspace/01_idea_validation.md` |
| 2 | Tech stack selection | techstack | Task 1 | `_workspace/02_techstack_recommendation.md` |
| 3 | MVP design | designer | Tasks 1, 2 | `_workspace/03_mvp_spec.md` |
| 4 | Roadmap & launch | roadmap | Tasks 2, 3 | `_workspace/04_roadmap_launch.md` |
| 5 | Launch review | reviewer | Tasks 1–4 | `_workspace/05_review_report.md` |

**Inter-agent communication flow:**
- validator done → sends project type and difficulty to techstack, UVP and differentiation points to designer, market timing to roadmap
- techstack done → sends technical constraints and implementation difficulty to designer, learning time and technical risks to roadmap
- designer done → sends per-feature time estimates and priorities to roadmap
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Plan my whole side project" | **Full Pipeline** | All 5 agents |
| "Validate this idea" | **Validation Mode** | validator + reviewer |
| "Recommend a tech stack" (idea exists) | **Tech Mode** | validator + techstack + reviewer |
| "Write the MVP spec" (tech decided) | **MVP Mode** | designer + roadmap + reviewer |
| "Make a launch checklist" | **Launch Mode** | roadmap + reviewer |

**Using existing files**: If the user provides plans, tech stack decisions, etc., skip the corresponding stages.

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
| No idea provided | Propose 3 trend-based ideas and prompt the user to choose |
| No development experience | Recommend no-code/low-code first, including a learning roadmap |
| Web search fails | Analyze from general market knowledge, marked "data limited" |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "I want to build a web app that helps developers prepare for interviews as a side project. I know React and will develop on weekends."
**Expected result**:
- Validation: Interview-prep market analysis, differentiation vs. existing services (LeetCode, Programmers)
- Tech: React + Supabase + Vercel recommended, using free tiers
- MVP: 3–5 core features, text wireframes, data model
- Roadmap: 4-week sprint, Product Hunt launch strategy
- Review: Full consistency verification, risk matrix

### Existing File Flow
**Prompt**: "I've already validated the idea and chosen the tech stack. Just write the MVP spec" + attached plan
**Expected result**:
- MVP Mode: designer + roadmap + reviewer deployed
- validator and techstack skipped

### Error Flow
**Prompt**: "I want to build something but I have no ideas"
**Expected result**:
- validator asks about the user's interests or proposes 3 trend-based ideas
- After the user chooses, the full pipeline runs
- Review report notes "idea exploration stage"

## Agent Extension Skills

| Agent | Extension Skill | Purpose |
|-------|----------------|---------|
| idea-validator | `market-sizing-calculator` | TAM/SAM/SOM calculation, revenue model validation |
| techstack-analyst | `techstack-decision-matrix` | Tech stack comparison matrix, infrastructure cost calculation |
