---
name: hiring-pipeline
description: "A full pipeline where an agent team collaborates to produce a hiring process — JD writing, sourcing, screening, interview design, evaluation, and offer — in one pass. Use this skill for all hiring work, such as 'hiring', 'talent acquisition', 'write a JD', 'job description', 'job posting', 'interview questions', 'interview design', 'hiring process', 'sourcing strategy', 'screening', 'offer letter', or 'hiring pipeline'. Note: integrating with actual recruiting platforms (ATS), registering in payroll systems, guaranteeing the legal validity of employment contracts, and conducting reference checks are outside this skill's scope."
---

# Hiring Pipeline — Full Hiring Process Pipeline

An agent team collaborates to produce hiring's JD writing → sourcing → screening → interviews → evaluation → offer in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| jd-writer | `.claude/agents/jd-writer.md` | Job description, job posting | jd-writer |
| sourcing-specialist | `.claude/agents/sourcing-specialist.md` | Channel strategy, outreach | sourcing-specialist |
| screening-expert | `.claude/agents/screening-expert.md` | Resume review, assignments, screening | screening-expert |
| interview-designer | `.claude/agents/interview-designer.md` | Structured interviews, questions, scorecards | interview-designer |
| offer-coordinator | `.claude/agents/offer-coordinator.md` | Final evaluation, compensation, offer | offer-coordinator |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Position**: Role and grade to hire for
    - **Organization**: Company name, team composition, culture
    - **Terms**: Employment type, work arrangement, salary range
    - **Urgency**: Hiring deadline, number of hires
    - **Existing material** (optional): Existing JD, applicant status
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing material is provided, copy it to `_workspace/` and adjust the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | JD writing | writer | None | `_workspace/01_job_description.md` |
| 2 | Sourcing strategy | sourcing | Task 1 | `_workspace/02_sourcing_strategy.md` |
| 3 | Screening design | screening | Task 1 | `_workspace/03_screening_framework.md` |
| 4 | Interview design | interview | Tasks 1, 3 | `_workspace/04_interview_design.md` |
| 5 | Evaluation & offer | offer | Tasks 1, 2, 3, 4 | `_workspace/05_evaluation_offer.md` |

Tasks 2 (sourcing) and 3 (screening) **run in parallel**. Both depend only on Task 1 (JD).

**Inter-agent communication flow:**
- writer done → sends target profile and EVP to sourcing, competencies and evaluation criteria to screening
- sourcing done → sends market compensation levels to offer
- screening done → sends competencies needing deeper probing to interview
- interview done → sends scorecard structure and hiring recommendation criteria to offer
- offer cross-validates the entire pipeline; on finding a mismatch, requests a revision (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Incorporate the offer coordinator's consistency validation results
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Design the whole hiring process" | **Full Pipeline** | All 5 agents |
| "Just write the JD" | **JD Mode** | writer alone |
| "Make interview questions" | **Interview Mode** | writer + interview |
| "Build a sourcing strategy from this JD" (existing JD) | **Sourcing Mode** | sourcing alone |
| "Create hiring screening criteria" | **Screening Mode** | writer + screening |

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
| Insufficient role information | writer provides a standard JD template + tailoring guide |
| No salary information | sourcing researches market benchmarks and proposes a three-tier range |
| Web search fails | JD/sourcing strategy from general knowledge, marked "[market data not reflected]" |
| Agent failure | Retry once → if it fails again, proceed without that deliverable |
| Consistency mismatch | offer requests a revision → rework (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "I want to hire one senior backend developer. Salary ₩80M–100M, remote work possible, and I want to hire within a month."
**Expected result**:
- JD: 5 senior backend competencies, an attractive job posting, evaluation criteria
- Sourcing: LinkedIn Boolean queries, 3 outreach templates, strategy per channel
- Screening: Coding test + system design assignment, 5-question phone screen
- Interviews: Technical interview (live coding) + culture interview, 10+ STAR questions
- Offer: Compensation vs. market benchmark, offer letter, negotiation guide

### Partial Request Flow
**Prompt**: "Just make interview questions from this JD" + JD file
**Expected result**:
- Interview Mode (writer + interview)
- Competencies extracted from the existing JD, then structured interview questions designed
- writer only reinforces the draft competency criteria

### Error Flow
**Prompt**: "I need to hire but I'm not sure what the role is"
**Expected result**:
- writer starts a job analysis by asking about the work and goals
- Proposes benchmarking 3 similar roles
- Writes a draft JD from minimal information and asks the user to confirm

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| competency-model | `.claude/skills/competency-model/SKILL.md` | jd-writer, screening-expert | Competency definitions, level system, screening matrix |
| interview-scorecard | `.claude/skills/interview-scorecard/SKILL.md` | interview-designer | Structured interviews, BEI question bank, bias prevention |
