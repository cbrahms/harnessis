---
name: translation-localization
description: "A full translation pipeline where an agent team collaborates on multilingual translation, localization, cultural adaptation, and terminology management. Use this skill for translation and localization tasks like 'translate this document,' 'translate to English,' 'localize for Japan,' 'review this translation,' 'build a glossary,' 'multilingual support,' 'app localization,' 'website translation,' 'marketing material translation,' 'technical document translation.' Also supports quality verification or localization when an existing translation is provided. Note: real-time interpretation, direct CAT tool integration (Trados/MemoQ), and DTP (Desktop Publishing) work are outside this skill's scope."
---

# Translation & Localization — Full Translation Pipeline

An agent team collaborates to perform multilingual translation, localization, cultural adaptation, and terminology management all at once.

## Execution Mode

**Agent Team** — 5 members communicate directly via SendMessage and cross-validate each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|------|
| translator | `.claude/agents/translator.md` | Source analysis, first-pass translation | translator |
| localizer | `.claude/agents/localizer.md` | Cultural adaptation, format localization | localizer |
| terminology-manager | `.claude/agents/terminology-manager.md` | Glossary construction, consistency management | terminology-manager |
| style-harmonizer | `.claude/agents/style-harmonizer.md` | Tone & voice unification, style adjustment | style-harmonizer |
| quality-reviewer | `.claude/agents/quality-reviewer.md` | MQM-based quality verification | quality-reviewer |

## Workflow

### Phase 1: Preparation (Performed directly by the orchestrator)

1. Extract from user input:
   - **Source Text**: The text or file to translate
   - **Source / Target Language**: Translation direction
   - **Domain** (optional): IT/medical/legal/marketing/general
   - **Target Market** (optional): Specific country/region
   - **Style Guide** (optional): Brand tone, formality level
   - **Existing Glossary** (optional): Glossary from a previous project
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it as `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding phase
5. Determine the **execution mode** based on request scope (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|------------|-------------|
| 1a | Source analysis & translation strategy | translator | None | `_workspace/01_source_analysis.md` |
| 1b | Glossary construction | terminology | None | `_workspace/02_terminology.md` |
| 2 | First-pass translation | translator | Task 1b | `_workspace/03_translation.md` |
| 3 | Localization | localizer | Task 2 | `_workspace/04_localization.md` |
| 3+ | Style harmonization | harmonizer | Task 3 | `_workspace/04_localization.md` update |
| 4 | Quality review | reviewer | Tasks 2, 3, 3+ | `_workspace/05_review_report.md` |

Tasks 1a (source analysis) and 1b (glossary construction) run **in parallel**.

**Inter-agent communication flow:**
- terminology complete → deliver the glossary to translator (required before translation starts)
- translator complete → deliver the first-pass translation + cultural-judgment list to localizer
- localizer complete → deliver the localized text + tone-adjustment parts to harmonizer
- harmonizer complete → deliver the style-applied result to reviewer
- reviewer cross-validates all deliverables. On 🔴 Must Fix: request revision from the responsible agent → rework → re-validate (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Compile the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm all 🔴 Must Fix items from the review report have been addressed
3. Report the final summary to the user:
   - Source Analysis — `01_source_analysis.md`
   - Glossary — `02_terminology.md`
   - Translation — `03_translation.md`
   - Localization Results — `04_localization.md`
   - Quality Report — `05_review_report.md`

## Scope-Based Modes

Adjust the agents deployed based on the scope of the user's request:

| User Request Pattern | Execution Mode | Agents Deployed |
|---------------------|----------------|-----------------|
| "Translate this document," "full localization" | **Full Pipeline** | All 5 |
| "Just a simple translation" | **Translation Mode** | translator + terminology + reviewer |
| "Localize this translation" (existing translation) | **Localization Mode** | localizer + harmonizer + reviewer |
| "Just build a glossary" | **Terminology Mode** | terminology only |
| "Review this translation" | **Review Mode** | reviewer only |

**Using Existing Files**: If the user provides an existing translation, glossary, etc., copy it to `_workspace/` and skip that stage.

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
| Source language undeterminable | Present auto-detected guess + ask the user to confirm |
| Insufficient domain expertise | Research usage via web search, note uncertainty in translation notes |
| No cultural equivalent | Keep the source + parenthetical explanation |
| Agent failure | Retry once → if still failing, skip that stage and note it in the review report |
| 🔴 found in review | Request revision from responsible agent → rework → re-validate (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Translate and localize this marketing website content into Japanese. The target is Japanese people in their 20s–30s" + source file
**Expected Results**:
- Source analysis: marketing domain, casual tone, list of cultural references
- Glossary: brand names as DNT, marketing terms mapped to Japanese
- Translation: natural Japanese with translation notes
- Localization: Japanese formats (dates/currency/units), cultural references replaced
- Quality report: MQM score, error classification, consistency matrix

### Existing File Flow
**Prompt**: "Review this English translation and improve its localization" + existing translation file
**Expected Results**:
- Existing translation copied to `_workspace/03_translation.md`
- Localization Mode: localizer + harmonizer + reviewer deployed
- translator, terminology skipped (though the reviewer still checks terminology consistency)

### Error Flow
**Prompt**: "Translate this technical document, the language is Spanish"
**Expected Results**:
- No target market specified → default to Spain (European Spanish)
- Standard technical terms verified via web search
- Review report notes "target market assumed: Spain"

## Agent Extension Skills

Extension skills that deepen individual agents' domain expertise:

| Skill | Target Agent | Role |
|-------|-------------|------|
| `translation-quality-mqm` | quality-reviewer | MQM error classification, severity system, quality scoring formulas |
| `cultural-adaptation-guide` | localizer | Market-specific format conversion, cultural taboos, idiom substitution strategies |
