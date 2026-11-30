---
name: presentation-designer
description: "A full production pipeline where an agent team collaborates to create a presentation's planning, storyboard, slide deck, and speaker notes all at once. Use this skill for requests like 'create a presentation,' 'plan my talk materials,' 'structure a PPT,' 'build a slide deck,' 'help me prepare a presentation,' 'keynote materials,' 'pitch deck,' 'report slides,' 'write a presentation script,' 'investor presentation,' and other presentation production tasks. Also supports design improvement or presentation coaching when existing materials are provided. Note: generating actual PowerPoint/Keynote files, programming slide animations, and on-site presentation support are outside this skill's scope."
---

# Presentation Designer — Full Presentation Production Pipeline

An agent team collaborates to produce a presentation through the pipeline of planning → storyboard → slides → speaker notes, all at once.

## Execution Mode

**Agent Team** — 5 members communicate directly via SendMessage and cross-validate each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|------|
| storyteller | `.claude/agents/storyteller.md` | Message structuring, logical flow design | storyteller |
| info-architect | `.claude/agents/info-architect.md` | Data visualization, information hierarchy design | info-architect |
| visual-designer | `.claude/agents/visual-designer.md` | Slide layouts, design system | visual-designer |
| presentation-coach | `.claude/agents/presentation-coach.md` | Speaker notes, timing, Q&A prep | presentation-coach |
| deck-reviewer | `.claude/agents/deck-reviewer.md` | Cross-validation, consistency checks | deck-reviewer |

## Workflow

### Phase 1: Preparation (Performed directly by the orchestrator)

1. Extract from user input:
   - **Topic**: What the presentation covers
   - **Audience Info** (optional): The audience's background, expectations, decision authority
   - **Presentation Time** (optional): Target length
   - **Format** (optional): Keynote/report/proposal/training/pitch
   - **Existing Files** (optional): User-provided materials, data
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it as `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding phase
5. Determine the **execution mode** based on request scope (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|------------|-------------|
| 1 | Story structure design | storyteller | None | `_workspace/01_story_structure.md` |
| 2 | Information design | info-architect | Task 1 | `_workspace/02_info_design.md` |
| 3 | Slide deck production | visual-designer | Tasks 1, 2 | `_workspace/03_slide_deck.md` |
| 4a | Speaker notes | presentation-coach | Tasks 1, 3 | `_workspace/04_speaker_notes.md` |
| 4b | Deck review | deck-reviewer | Tasks 2, 3, 4a | `_workspace/05_review_report.md` |

**Inter-agent communication flow:**
- storyteller complete → deliver visualization-needing slides to info-architect, tone & mood to visual-designer, transition points to coach
- info-architect complete → deliver chart styles & color codes to visual-designer, key-figure talking points to coach
- visual-designer complete → deliver slide transition timing to coach
- reviewer cross-validates all deliverables. On 🔴 Must Fix: request revision from the responsible agent → rework → re-validate (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Compile the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm all 🔴 Must Fix items from the review report have been addressed
3. Report the final summary to the user:
   - Story Structure — `01_story_structure.md`
   - Information Design — `02_info_design.md`
   - Slide Deck — `03_slide_deck.md`
   - Speaker Notes — `04_speaker_notes.md`
   - Review Report — `05_review_report.md`

## Scope-Based Modes

Adjust the agents deployed based on the scope of the user's request:

| User Request Pattern | Execution Mode | Agents Deployed |
|---------------------|----------------|-----------------|
| "Create a presentation," "full deck" | **Full Pipeline** | All 5 |
| "Just draft the storyboard" | **Story Mode** | storyteller + reviewer |
| "Make slides from this material" (existing content) | **Slide Mode** | info-architect + visual-designer + reviewer |
| "Help me prepare to present" (existing slides) | **Coaching Mode** | coach + reviewer |
| "Review this presentation" | **Review Mode** | reviewer only |

**Using Existing Files**: If the user provides existing materials, copy them to the appropriate numbered position in `_workspace/` and skip that phase's agent.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Primary deliverable storage and sharing |
| Message-based | SendMessage | Real-time key information transfer, revision requests |
| Task-based | TaskCreate/TaskUpdate | Progress tracking, dependency management |

File naming convention: `{order}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Insufficient audience info | Assume a general business audience, note "audience assumed" in the report |
| Presentation length unspecified | Apply the 15-minute (15-slide) default |
| No data provided | Design chart structures with dummy data, mark placeholders |
| Agent failure | Retry once → if still failing, proceed without that deliverable, note omission in review report |
| 🔴 found in review | Request revision from responsible agent → rework → re-validate (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Create a 20-minute investor pitch deck for a new SaaS product. The audience is Series A investors"
**Expected Results**:
- Story structure: pitch arc (problem → solution → market → business model → team → ask), emotion curve
- Information design: market size chart, growth graph, competitive matrix
- Slide deck: ~20 slides, design system defined, per-slide layouts
- Speaker notes: per-slide delivery lines, timing map, 10 Q&As
- Review: all consistency matrix items verified

### Existing File Flow
**Prompt**: "Turn this report into executive briefing slides" + report file
**Expected Results**:
- Existing report copied to `_workspace/`
- Slide Mode: info-architect + visual-designer + reviewer deployed
- storyteller generates a brief story from the report's structure; coach skipped

### Error Flow
**Prompt**: "Make presentation materials quickly, topic is AI trends"
**Expected Results**:
- Full pipeline, applying defaults for unspecified audience/time
- storyteller assumes a general business audience, 15-minute default
- Review report notes "audience/time defaults applied"

## Agent Extension Skills

Extension skills that deepen individual agents' domain expertise:

| Skill | Target Agent | Role |
|-------|-------------|------|
| `slide-layout-patterns` | visual-designer | 20 slide layouts, grid system, design tokens |
| `data-visualization-guide` | info-architect | Chart selection matrix, information hierarchy (LATCH), color accessibility |
