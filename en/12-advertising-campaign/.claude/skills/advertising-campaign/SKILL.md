---
name: advertising-campaign
description: "A full campaign pipeline where an agent team collaborates to generate an advertising campaign's target analysis, copywriting, creative design, and media planning all at once. Use this skill for requests like 'plan an ad campaign,' 'write ad copy,' 'build a media plan,' 'create banner ads,' 'plan Facebook ads,' 'set up search ads,' 'analyze my target audience,' 'ad creative,' 'social ad strategy,' and other advertising campaign production tasks. Also supports media planning or review when existing copy or creative is provided. Note: actual ad platform API integration (Google Ads, Meta Business Suite), real-time performance dashboards, and final asset production (Photoshop/Illustrator) are outside this skill's scope."
---

# Advertising Campaign — Full Campaign Production Pipeline

An agent team collaborates to produce an advertising campaign through the pipeline of target analysis → copy → creative → media plan, all at once.

## Execution Mode

**Agent Team** — 5 members communicate directly via SendMessage and cross-validate each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|------|
| market-analyst | `.claude/agents/market-analyst.md` | Target segmentation, competitive analysis, insight discovery | market-analyst |
| copywriter | `.claude/agents/copywriter.md` | Headlines, body copy, CTA writing | copywriter |
| creative-director | `.claude/agents/creative-director.md` | Visual concepts, storyboards, image generation | creative-director |
| media-planner | `.claude/agents/media-planner.md` | Channel selection, budget allocation, scheduling | media-planner |
| campaign-reviewer | `.claude/agents/campaign-reviewer.md` | Cross-validation, consistency checks | campaign-reviewer |

## Workflow

### Phase 1: Preparation (Performed directly by the orchestrator)

1. Extract from user input:
   - **Product/Service**: What is being advertised
   - **Campaign Objective**: Awareness/consideration/conversion/retention
   - **Budget** (optional): Total or monthly budget
   - **Period** (optional): Campaign duration
   - **Channels** (optional): Preferred channels
   - **Existing Files** (optional): User-provided copy, brand guides, etc.
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it as `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding phase
5. Determine the **execution mode** based on request scope (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|------------|-------------|
| 1 | Market/target analysis | analyst | None | `_workspace/01_market_analysis.md` |
| 2 | Ad copywriting | copywriter | Task 1 | `_workspace/02_ad_copy.md` |
| 3a | Creative design | creative | Tasks 1, 2 | `_workspace/03_creative_concept.md` |
| 3b | Media planning | planner | Tasks 1, 2 | `_workspace/04_media_plan.md` |
| 4 | Campaign review | reviewer | Tasks 2, 3a, 3b | `_workspace/05_review_report.md` |

Tasks 3a (creative) and 3b (media plan) run **in parallel**. Both depend on Tasks 1 (analysis) and 2 (copy), so they can start simultaneously once the copy is complete.

**Inter-agent communication flow:**
- analyst complete → deliver target insights & USP to copywriter, visual preferences to creative, media consumption patterns to planner
- copywriter complete → deliver headlines & slogans to creative (copy-visual integration), per-channel copy to planner
- creative complete → deliver asset sizes & format information to planner
- reviewer cross-validates all deliverables. On 🔴 Must Fix: request revision from the responsible agent → rework → re-validate (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Compile the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm all 🔴 Must Fix items from the review report have been addressed
3. Report the final summary to the user:
   - Market/Target Analysis — `01_market_analysis.md`
   - Ad Copy Set — `02_ad_copy.md`
   - Creative Concept — `03_creative_concept.md`
   - Media Plan — `04_media_plan.md`
   - Review Report — `05_review_report.md`

## Scope-Based Modes

Adjust the agents deployed based on the scope of the user's request:

| User Request Pattern | Execution Mode | Agents Deployed |
|---------------------|----------------|-----------------|
| "Plan an ad campaign," "full campaign" | **Full Pipeline** | All 5 |
| "Just write the ad copy" | **Copy Mode** | analyst + copywriter + reviewer |
| "Create creative from this copy" (existing copy) | **Creative Mode** | creative + reviewer |
| "Just build the media plan" | **Media Mode** | analyst + planner + reviewer |
| "Review this campaign" | **Review Mode** | reviewer only |

**Using Existing Files**: If the user provides existing files such as copy or brand guides, copy them to the appropriate numbered position in `_workspace/` and skip that phase's agent.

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
| Web search failure | Analyst works from general knowledge, report notes "data limitation" |
| Image generation failure | Proceed with text concept only, include Gemini prompt for user retry |
| Agent failure | Retry once → if still failing, proceed without that deliverable, note omission in review report |
| 🔴 found in review | Request revision from responsible agent → rework → re-validate (up to 2 rounds) |
| No budget provided | Build the media plan with 3 scenarios (5M/10M/30M KRW) |

## Test Scenarios

### Happy Path
**Prompt**: "Plan a digital ad campaign for a new fitness app launch. Budget 20M KRW, 4-week duration"
**Expected Results**:
- Market analysis: 3+ fitness app competitor analyses, 2 target personas, positioning map
- Copy: Copy set per channel (banner + social + search + video), 3 slogans
- Creative: Key visual concept + A/B variants + storyboard + image generation attempt
- Media plan: Per-channel budget allocation, 4-week calendar, KPI targets
- Review: All consistency matrix items verified

### Existing File Flow
**Prompt**: "Create only banner creative based on this brand guide and copy" + files attached
**Expected Results**:
- Existing copy copied to `_workspace/02_ad_copy.md`
- Creative Mode: creative + reviewer deployed
- analyst, copywriter, planner skipped

### Error Flow
**Prompt**: "Just write ad copy quickly, the product is an eco-friendly detergent"
**Expected Results**:
- Switch to Copy Mode (analyst + copywriter + reviewer)
- Target is unclear, so the analyst proposes 3 targets based on the eco-detergent category before proceeding
- Review report notes "creative/media plan not generated"

## Agent Extension Skills

Extension skills that deepen individual agents' domain expertise:

| Skill | Target Agent | Role |
|-------|-------------|------|
| `ad-copywriting-formulas` | copywriter | AIDA/PAS/BAB/4Ps persuasion formulas, psychological triggers, per-channel character limits |
| `media-mix-calculator` | media-planner | GRP/CPM/ROAS calculation formulas, budget allocation models, per-channel benchmarks |
