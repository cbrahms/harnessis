---
name: wedding-planner
description: "A pipeline where an agent team collaborates to comprehensively plan wedding preparations. Use this skill for all wedding preparation topics, such as 'help me prepare for my wedding', 'wedding plan', 'wedding budget', 'venue recommendations', 'compare studio-dress-makeup', 'invitation wording', 'wedding checklist', 'honeymoon plan', 'yedan preparation', 'household goods list', or 'wedding timeline'. When only a specific item is needed, supports just that part. Note: actually booking vendors, processing payments, and filing the marriage registration on the user's behalf are outside this skill's scope."
---

# Wedding Planner — Comprehensive Wedding Preparation Pipeline

An agent team collaborates to produce timeline design → budget sheet → vendor comparison → checklist → invitation wording in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| timeline-designer | `.claude/agents/timeline-designer.md` | Countdown from the wedding day, monthly schedule | timeline-designer |
| budget-controller | `.claude/agents/budget-controller.md` | Budget allocation, cost savings | budget-controller |
| vendor-analyst | `.claude/agents/vendor-analyst.md` | Vendor research, comparison tables | vendor-analyst |
| checklist-builder | `.claude/agents/checklist-builder.md` | Checklist, invitation wording | checklist-builder |
| wedding-reviewer | `.claude/agents/wedding-reviewer.md` | Cross-validation, consistency checks | wedding-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Wedding date**: D-day or planned timeframe
    - **Wedding type** (optional): Wedding hall/hotel/outdoor/small wedding
    - **Budget** (optional): Total budget or per-item budgets
    - **Guest count** (optional): Expected number of guests
    - **Special requests** (optional): Region, style, religion, etc.
    - **Existing files** (optional): Existing checklists, budget sheets, etc.
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Timeline design | timeline | None | `_workspace/01_timeline.md` |
| 2a | Budget management | budget | Task 1 | `_workspace/02_budget.md` |
| 2b | Vendor comparison | vendor | Task 1 | `_workspace/03_vendor_comparison.md` |
| 3 | Checklist & invitations | checklist | Tasks 1, 2a, 2b | `_workspace/04_checklist_invitation.md` |
| 4 | Comprehensive review | reviewer | Tasks 1–3 | `_workspace/05_review_report.md` |

Tasks 2a (budget) and 2b (vendors) **run in parallel**. Both depend only on Task 1 (timeline), so they can start simultaneously.

**Inter-agent communication flow:**
- timeline done → sends spending timing to budget, booking timing to vendor, monthly tasks to checklist
- budget ↔ vendor: coordinate budget limits ↔ vendor prices
- checklist integrates the timeline + budget + vendor results into the checklist
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Help me with all my wedding prep" | **Full Pipeline** | All 5 agents |
| "Just make a wedding timeline" | **Timeline Mode** | timeline + reviewer |
| "Organize my wedding budget" | **Budget Mode** | timeline + budget + reviewer |
| "Compare wedding venues" | **Vendor Mode** | vendor + reviewer |
| "Write invitation wording" | **Wording Mode** | checklist + reviewer |
| "Review this wedding plan" | **Review Mode** | reviewer alone |

**Using existing files**: If the user provides an existing budget sheet, vendor list, etc., skip the corresponding stage.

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
| Wedding date undecided | Present two scenarios: 6 and 12 months out |
| No budget given | Proceed using average Korean wedding costs, noting "budget needs to be confirmed" |
| Web search fails | Work from general market prices, noting "latest information needs confirmation" |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "We're getting married next May. About 200 guests, total budget ₩50M. We're looking for a venue around Gangnam in Seoul."
**Expected result**:
- Timeline: Schedule counting back from D-12 months, emphasizing early booking for May peak season
- Budget: ₩50M allocated by item, with catering (200 guests) taking a large share
- Vendors: 3 Gangnam venues compared, studio-dress-makeup recommendations
- Checklist: Full checklist + 4 invitation wording styles
- Review: All consistency matrix items confirmed

### Existing File Flow
**Prompt**: "We've picked the venue and studio-dress-makeup. Help us with the rest of the checklist and the budget"
**Expected result**:
- Existing decisions recorded in `_workspace/`
- budget + checklist + reviewer deployed
- timeline simplified, vendor skipped

### Error Flow
**Prompt**: "Where do I even start with wedding prep? We haven't decided anything yet"
**Expected result**:
- Date undecided → timeline presents two scenarios (6 and 12 months)
- Budget undecided → budget presents average budgets by scale
- Guidance provided for the first step (agreeing on date and budget)

## Agent Extension Skills

| Agent | Extension Skill | Purpose |
|-------|----------------|---------|
| vendor-analyst, budget-controller | `vendor-negotiation-guide` | Vendor comparison matrix, price benchmarks, negotiation strategy |
| budget-controller, wedding-reviewer | `wedding-budget-optimizer` | Budget allocation formulas, cost benchmarks, saving strategies |
