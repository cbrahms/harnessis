---
name: visual-storytelling
description: "A full production pipeline where an agent team collaborates on visual storytelling: story design, text writing, AI image generation (Gemini), HTML layout, and integrated editing. Use this skill for storytelling that combines images and text — 'create a visual story,' 'plan a photo essay,' 'combine images and writing,' 'visual essay,' 'build a story page,' 'interactive story,' 'visual content planning,' 'image essay,' 'web story,' 'visual narrative.' Also supports layout integration when existing text or images are provided. Note: video editing, print DTP, and interactive web app development (JS-based interaction) are outside this skill's scope."
---

# Visual Storytelling — Full Visual Storytelling Production Pipeline

An agent team collaborates to produce a visual story through the pipeline of story design → text writing → AI image generation → HTML layout → integrated editing.

## Execution Mode

**Agent Team** — 5 members communicate directly via SendMessage and cross-validate each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|------|
| story-architect | `.claude/agents/story-architect.md` | Narrative structure, scene design | story-architect |
| essay-writer | `.claude/agents/essay-writer.md` | Body text, captions, quotes | essay-writer |
| image-prompter | `.claude/agents/image-prompter.md` | Gemini image prompts, generation | image-prompter |
| layout-builder | `.claude/agents/layout-builder.md` | HTML/CSS layout production | layout-builder |
| editorial-reviewer | `.claude/agents/editorial-reviewer.md` | Cross-validation, consistency checks | editorial-reviewer |

## Workflow

### Phase 1: Preparation (Performed directly by the orchestrator)

1. Extract from user input:
   - **Story Topic**: The visual story's subject/material
   - **Type** (optional): Essay/photo essay/brand story/travelogue
   - **Tone & Mood** (optional): Lyrical/documentary/dreamlike/intense
   - **Scene Count** (optional): Desired length
   - **Existing Files** (optional): Text, images, references
2. Create the `_workspace/` and `_workspace/images/` directories
3. Organize the input and save it as `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding phase
5. Determine the **execution mode** based on request scope (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|------------|-------------|
| 1 | Story design | architect | None | `_workspace/01_story_blueprint.md` |
| 2a | Text writing | writer | Task 1 | `_workspace/02_essay_text.md` |
| 2b | Image prompts & generation | prompter | Task 1 | `_workspace/03_image_prompts.md`, `images/` |
| 3 | HTML layout | builder | Tasks 2a, 2b | `_workspace/04_layout.html` |
| 4 | Editorial review | reviewer | Tasks 2a, 2b, 3 | `_workspace/05_review_report.md` |

Tasks 2a (text) and 2b (images) run **in parallel**. Both depend only on Task 1 (story design), so they can start simultaneously.

**Inter-agent communication flow:**
- architect complete → deliver per-scene text roles & emotions to writer, visual motifs & image concepts to prompter, scene structure & ratios to builder
- writer complete → deliver textual emotion and image-complement direction to prompter, text placement guide to builder
- prompter complete → deliver image files, aspect ratios, placement info to builder
- reviewer cross-validates all deliverables. On 🔴 Must Fix: request revision from the responsible agent → rework → re-validate (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Compile the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm all 🔴 Must Fix items from the review report have been addressed
3. Report the final summary to the user:
   - Story Blueprint — `01_story_blueprint.md`
   - Essay Text — `02_essay_text.md`
   - Image Prompts — `03_image_prompts.md`
   - HTML Layout — `04_layout.html`
   - Review Report — `05_review_report.md`
   - Generated Images — `images/` directory

## Scope-Based Modes

Adjust the agents deployed based on the scope of the user's request:

| User Request Pattern | Execution Mode | Agents Deployed |
|---------------------|----------------|-----------------|
| "Create a visual story," "full production" | **Full Pipeline** | All 5 |
| "Just plan the story" | **Planning Mode** | architect + reviewer |
| "Generate images for this text" (existing text) | **Image Mode** | prompter + reviewer |
| "Make HTML from text and images" (existing material) | **Layout Mode** | builder + reviewer |
| "Review this visual story" | **Review Mode** | reviewer only |

**Using Existing Files**: If the user provides existing text or images, copy them to `_workspace/` and skip that phase's agent.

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
| Image generation failure | Retry once with alternative prompt → on failure, placeholder + prompt text |
| Vague topic | Story architect proposes 3 directions, then proceeds |
| Agent failure | Retry once → if still failing, proceed without that deliverable, note omission in review report |
| 🔴 found in review | Request revision from responsible agent → rework → re-validate (up to 2 rounds) |
| Image–text emotional clash | Revise the image prompt or adjust the text tone |

## Test Scenarios

### Happy Path
**Prompt**: "Create a lyrical visual essay on the theme 'dawn in the city,' about 8 scenes"
**Expected Results**:
- Story blueprint: 8-scene narrative arc, emotion curve, visual motif (dawn-light gradient)
- Essay text: per-scene narration + captions + quotes, rhythmic prose
- Images: 8 watercolor-style dawn scenes, consistent color palette
- HTML: responsive layout combining full-bleed + text + quote patterns
- Review: all consistency matrix items verified

### Existing File Flow
**Prompt**: "Generate images to match this essay and build it into HTML" + text file
**Expected Results**:
- Existing text copied to `_workspace/02_essay_text.md`
- architect creates a brief blueprint from text analysis
- prompter + builder + reviewer deployed

### Error Flow
**Prompt**: "Make a visual story, any topic"
**Expected Results**:
- architect proposes 3 topic directions (seasons/travel/daily life, etc.)
- Proceeds with the most universal topic, condensed 6-scene structure
- Review report notes "topic auto-selected"

## Agent Extension Skills

Extension skills that deepen individual agents' domain expertise:

| Skill | Target Agent | Role |
|-------|-------------|------|
| `image-prompt-engineering` | image-prompter | 5-layer prompt structure, style keywords, consistency techniques |
| `narrative-structure-patterns` | story-architect | 3-act/5-act/hero's journey structures, emotion curves, visual rhythm |
