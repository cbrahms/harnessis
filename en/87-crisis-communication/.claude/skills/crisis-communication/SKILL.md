---
name: crisis-communication
description: "A full pipeline where, when a crisis occurs, an agent team collaborates to produce an integrated crisis communication package — situation assessment, message strategy, press release, Q&A, and monitoring — in one pass. Use this skill for all organizational crisis communication, such as 'crisis response', 'crisis communication', 'write a press release', 'crisis management', 'emergency response', 'media response', 'prepare for a press conference', 'official statement', 'crisis communication strategy', 'write an apology', 'recall response', 'data breach response', or 'incident response'. Provides a general-purpose crisis response framework even when the crisis type isn't specified. Note: actual legal advice, insurance claims, representation in criminal/civil litigation, and real-time social media monitoring API integration are outside this skill's scope."
---

# Crisis Communication — Full Crisis Communication Pipeline

An agent team collaborates to produce a crisis's situation assessment → message strategy → press release → Q&A → monitoring in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| situation-analyst | `.claude/agents/situation-analyst.md` | Facts, stakeholders, crisis level | situation-analyst |
| message-strategist | `.claude/agents/message-strategist.md` | Key messages, tone, channel strategy | message-strategist |
| press-release-writer | `.claude/agents/press-release-writer.md` | Press releases, official statements, internal notices | press-release-writer |
| qa-preparer | `.claude/agents/qa-preparer.md` | Anticipated questions, answer guide, briefing sheet | qa-preparer |
| media-monitor | `.claude/agents/media-monitor.md` | Sentiment tracking, secondary crisis detection, end-of-crisis judgment | media-monitor |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Crisis situation**: What happened
    - **Organization**: Name, size, industry
    - **Current status**: Whether the press has reported it, when it became known internally, whether there's been an initial response
    - **Constraints** (optional): Legal issues, regulatory matters, time constraints
    - **Existing documents** (optional): Existing press releases, internal reports, etc.
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing documents are provided, copy them to `_workspace/` and adjust the corresponding Phase
5. Determine the **execution mode** based on the scope of the request (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Situation analysis | analyst | None | `_workspace/01_situation_analysis.md` |
| 2 | Message strategy | strategist | Task 1 | `_workspace/02_message_strategy.md` |
| 3a | Press release | writer | Tasks 1, 2 | `_workspace/03_press_release.md` |
| 3b | Q&A preparation | preparer | Tasks 1, 2 | `_workspace/04_qa_briefing.md` |
| 4 | Monitoring plan | monitor | Tasks 1, 2, 3a, 3b | `_workspace/05_monitoring_plan.md` |

Tasks 3a (press release) and 3b (Q&A) **run in parallel**. Both depend only on Task 2 (message strategy), so they can start simultaneously.

**Inter-agent communication flow:**
- analyst done → sends crisis level, stakeholders, and facts to strategist
- strategist done → sends key messages, tone, and No-Go Phrases to writer; per-stakeholder messages to preparer
- writer done → sends official wording to preparer (to keep Q&A consistent)
- preparer done → sends anticipated question patterns to monitor
- monitor cross-validates all deliverables, checking message consistency, missing scenarios, and timing conflicts

### Phase 3: Integration and Final Deliverables

Organize the final deliverables based on the monitor's validation:

1. Verify all files in `_workspace/`
2. If message consistency issues are found, request revisions from the relevant agent (up to 2 rounds)
3. Report the final summary to the user:
    - Situation analysis report — `01_situation_analysis.md`
    - Message strategy — `02_message_strategy.md`
    - Press release/statement — `03_press_release.md`
    - Q&A briefing sheet — `04_qa_briefing.md`
    - Monitoring plan — `05_monitoring_plan.md`

## Scope-Based Modes

Adjust the deployed agents based on the scope of the user's request:

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Prepare the full crisis response", "full package" | **Full Pipeline** | All 5 agents |
| "Just write the press release" | **Press Release Mode** | analyst + strategist + writer |
| "Prepare press conference Q&A" | **Q&A Mode** | analyst + strategist + preparer |
| "Just analyze the crisis situation" | **Analysis Mode** | analyst alone |
| "Review this press release" (existing file) | **Review Mode** | strategist + monitor |

**Using existing files**: If the user provides existing press releases, internal reports, etc., copy them to the appropriate location in `_workspace/` and skip the corresponding stages.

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
| Insufficient crisis information | analyst works from hypothetical scenarios, marking "[Limited information]" |
| Web search fails | Substitute general patterns for similar crisis types, noting "precedents unconfirmed" in the report |
| Legal judgment needed | Mark with ⚖️, list items requiring legal review separately, and provide a conservative version alongside |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the final report |
| Message inconsistency found | Request a revision from the relevant agent → rework (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "50,000 customers' personal data leaked from our company's app. It hasn't hit the press yet; we found it internally 30 minutes ago. Prepare our full crisis communication response."
**Expected result**:
- Situation analysis: Data breach rated Critical, Personal Information Protection Act violation risk, 6+ stakeholder groups
- Message strategy: 3C key messages, golden-hour response, 5+ No-Go Phrases
- Press release: Holding statement + formal press release + CEO letter
- Q&A: 20+ anticipated questions by category, trap question responses
- Monitoring: Keywords by channel, alert thresholds, criteria for declaring the crisis over

### Partial Request Flow
**Prompt**: "We have a press conference tomorrow — urgently prepare just the Q&A. The situation is a product recall."
**Expected result**:
- Switch to Q&A Mode (analyst + strategist + preparer)
- Recall-specific questions (safety, compensation, recall scope, cause, prevention)
- Spokesperson one-page card + bridge phrases

### Error Flow
**Prompt**: "Prepare a crisis response — I'm not really sure what's going on, but social media is blowing up"
**Expected result**:
- analyst marks "[Limited information]" and presents 3 hypothetical social media crisis scenarios
- Key message variants prepared for each scenario
- General-purpose holding statement provided immediately

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| stakeholder-mapping | `.claude/skills/stakeholder-mapping/SKILL.md` | situation-analyst, message-strategist | Stakeholder mapping, crisis levels, timeline |
| media-response-templates | `.claude/skills/media-response-templates/SKILL.md` | press-release-writer, qa-preparer | Press release templates, Q&A ABT structure, forbidden phrases |
