---
name: public-speaking
description: "A full pipeline where an agent team collaborates on comprehensive public speaking preparation, producing a speech → presentation script → debate prep → anticipated Q&A answers → rehearsal guide in one pass. Use this skill for all public speaking preparation, such as 'write a speech', 'help me prepare a presentation', 'presentation script', 'debate prep', 'write a talk', 'keynote', 'investor pitch', 'presentation practice guide', 'Q&A prep', or 'interview presentation prep'. If existing presentation materials are available, supports debate prep, Q&A, and the rehearsal guide. Note: actual slide design (creating PowerPoint/Keynote files), video recording/editing, and real-time presentation coaching are outside this skill's scope."
---

# Public Speaking — Comprehensive Public Speaking Pipeline

An agent team collaborates to produce audience analysis → speech → debate prep → Q&A → rehearsal guide in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| audience-analyst | `.claude/agents/audience-analyst.md` | Audience profile, emotional journey, message framing | audience-analyst |
| speech-writer | `.claude/agents/speech-writer.md` | Speech/presentation script, rhetoric, stage directions | speech-writer |
| debate-preparer | `.claude/agents/debate-preparer.md` | Argument strengthening, objection defense, cross-examination | debate-preparer |
| qa-strategist | `.claude/agents/qa-strategist.md` | Anticipated questions, answer strategy, Q&A operations | qa-strategist |
| rehearsal-coach | `.claude/agents/rehearsal-coach.md` | Rehearsal plan, delivery, cross-validation | rehearsal-coach |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Talk type**: Keynote/presentation/pitch/debate/interview presentation
    - **Topic**: Talk topic and key message
    - **Audience**: Characteristics of the target audience
    - **Time**: Allotted time
    - **Context**: Event name, situation, special requirements
    - **Existing material** (optional): Previous presentations, slides, drafts
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Audience analysis | analyst | None | `_workspace/01_audience_analysis.md` |
| 2 | Speech writing | writer | Task 1 | `_workspace/02_speech_script.md` |
| 3a | Debate prep | preparer | Tasks 1, 2 | `_workspace/03_debate_prep.md` |
| 3b | Q&A strategy | strategist | Tasks 1, 2 | `_workspace/04_qa_playbook.md` |
| 4 | Rehearsal guide and validation | coach | Tasks 3a, 3b | `_workspace/05_rehearsal_guide.md` |

Tasks 3a (debate) and 3b (Q&A) **run in parallel**. Both depend on Tasks 1 and 2.

**Inter-agent communication flow:**
- analyst done → sends audience profile + emotional journey + framing to writer, audience attitude to preparer, question directions to strategist
- writer done → sends core points + weak points to preparer, question-prompting points to strategist
- preparer done → shares the objection list with strategist
- coach cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the validation report has been addressed
3. Report the final summary to the user:
    - Audience analysis — `01_audience_analysis.md`
    - Speech/presentation script — `02_speech_script.md`
    - Debate prep — `03_debate_prep.md`
    - Q&A playbook — `04_qa_playbook.md`
    - Rehearsal guide — `05_rehearsal_guide.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Help me prepare the talk", "full speech prep" | **Full Pipeline** | All 5 agents |
| "Just write the speech" | **Speech Mode** | analyst + writer + coach |
| "Prepare Q&A for this presentation" (material provided) | **Q&A Mode** | strategist + coach |
| "Help me prepare for a debate" | **Debate Mode** | analyst + preparer + coach |
| "Just the rehearsal guide" (script provided) | **Rehearsal Mode** | coach alone |

**Using existing files**: If the user provides presentation materials, a script, etc., skip the corresponding stages.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| No audience information | Infer a typical audience profile from the event type, marked "estimate-based" |
| Talk type unclear | Apply the business presentation format by default |
| Web search fails | Work from user-provided information and general knowledge |
| Agent failure | Retry once → if it fails again, proceed without that deliverable |
| 🔴 found in validation | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |
| Debate not needed | Skip debate prep and focus on Q&A defense |

## Test Scenarios

### Happy Path
**Prompt**: "Next week I'm giving a 30-minute keynote at a tech conference on 'Software Development in the Age of AI.' The audience is 500 developers."
**Expected result**:
- Audience analysis: Developer segments (junior/senior/lead), expectations, concerns, emotional journey
- Speech: 30-minute keynote script + stage directions + rhetorical techniques
- Debate prep: Anticipated objections such as "AI will replace developers" + rebuttals
- Q&A: 15+ anticipated questions + answer scripts
- Rehearsal: Schedule starting D-7 + delivery guide + consistency matrix confirmed

### Existing Material Flow
**Prompt**: "Make Q&A prep and a rehearsal guide for this presentation script" + script file provided
**Expected result**:
- Audience analysis and speech writing skipped
- Script copied to `_workspace/02_speech_script.md`
- strategist + coach deployed

### Error Flow
**Prompt**: "Help me prepare a presentation — the topic isn't decided yet"
**Expected result**:
- Since the topic is unclear, ask the user about the topic/context
- Proceed based on the answers
- Validation report notes "final review needed once the topic is finalized"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| rhetoric-patterns | `.claude/skills/rhetoric-patterns/SKILL.md` | speech-writer, debate-preparer | Rhetoric patterns, argument structure, persuasion techniques |
| audience-engagement | `.claude/skills/audience-engagement/SKILL.md` | audience-analyst, rehearsal-coach | Audience analysis, engagement strategies, nerves management, nonverbal communication |
