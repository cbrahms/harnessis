---
name: proposal-writer
description: "A full pipeline where an agent team collaborates to produce a proposal from client analysis → solution design → pricing → differentiation → design in one pass. Use this skill for all proposal writing, such as 'write a proposal', 'create a proposal', 'RFP response', 'sales proposal', 'technical proposal', 'business proposal', 'project proposal', 'bid proposal', 'service proposal', or 'solution proposal'. If client analysis or solution design already exists, supports pricing, differentiation, and integration. Note: registering in actual bidding systems, e-contracting, and physically printing/binding proposals are outside this skill's scope."
---

# Proposal Writer — Full Proposal Writing Pipeline

An agent team collaborates to produce a proposal's client analysis → solution design → pricing → differentiation → design in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| client-analyst | `.claude/agents/client-analyst.md` | Client needs, decision structure, competitive landscape | client-analyst |
| solution-architect | `.claude/agents/solution-architect.md` | Solution composition, implementation plan, WBS | solution-architect |
| pricing-strategist | `.claude/agents/pricing-strategist.md` | Cost, pricing model, ROI | pricing-strategist |
| differentiator | `.claude/agents/differentiator.md` | USP, competitive advantage, win themes | differentiator |
| proposal-designer | `.claude/agents/proposal-designer.md` | Integration, design, cross-validation | proposal-designer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Client**: Company name, industry, size
    - **What is being proposed**: Product/service/project
    - **RFP** (optional): RFP/RFI document
    - **Competitive situation** (optional): Known competitors
    - **Existing material** (optional): Previous proposals, company profile, track record
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Client analysis | analyst | None | `_workspace/01_client_analysis.md` |
| 2a | Solution design | architect | Task 1 | `_workspace/02_solution_design.md` |
| 2b | Differentiation strategy | differentiator | Task 1 | `_workspace/04_differentiation.md` |
| 3 | Pricing strategy | strategist | Tasks 1, 2a | `_workspace/03_pricing_model.md` |
| 4 | Proposal integration and validation | designer | Tasks 2a, 2b, 3 | `_workspace/05_final_proposal.md` |

Tasks 2a (solution) and 2b (differentiation) **run in parallel**. Both depend only on Task 1 (client analysis).

**Inter-agent communication flow:**
- analyst done → sends requirements + technical environment to architect, competitive analysis + interests to differentiator, budget + pricing information to strategist
- architect done → sends cost elements to strategist, technical differentiators to differentiator
- differentiator done → sends value messages to strategist
- strategist done → sends the pricing strategy to designer
- designer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the validation report has been addressed
3. Report the final summary to the user:
    - Client analysis — `01_client_analysis.md`
    - Solution design — `02_solution_design.md`
    - Pricing strategy — `03_pricing_model.md`
    - Differentiation strategy — `04_differentiation.md`
    - Final proposal — `05_final_proposal.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Write a proposal", "RFP response" | **Full Pipeline** | All 5 agents |
| "Design a solution for this RFP" | **Solution Mode** | analyst + architect + designer |
| "Just work out the pricing" (solution provided) | **Pricing Mode** | strategist + designer |
| "Strengthen this proposal's differentiators" | **Differentiation Mode** | differentiator + designer |
| "Review this proposal" | **Review Mode** | designer alone |

**Using existing files**: If the user provides an RFP, existing proposal, or company profile, reflect that content.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Insufficient client information | Infer a profile from industry/size and ask the user for key information |
| No RFP | Extract requirements from user input and apply a general proposal structure |
| No information about our company | Ask the user about strengths/track record and build differentiation from minimal information |
| Web search fails | Work from user-provided material, noting "external data not secured" |
| Agent failure | Retry once → if it fails again, proceed without that deliverable |
| 🔴 found in validation | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Write a proposal to implement an ERP system at Company A. They're a mid-sized manufacturer with about ₩50B in revenue. Competitors are SAP and Douzone."
**Expected result**:
- Client analysis: Understanding of Company A's business, pain points, decision structure, SAP/Douzone competitive analysis
- Solution: ERP architecture, module composition, implementation schedule, WBS
- Pricing: Cost analysis, 3 pricing options, ROI (payback period)
- Differentiation: 3 win themes, advantage matrix vs. SAP/Douzone
- Proposal: Integrated proposal + design guide + consistency matrix confirmed

### RFP-Based Flow
**Prompt**: "Write a proposal for this RFP" + RFP file provided
**Expected result**:
- RFP broken down item by item → compliance matrix written
- Solution mapped to every requirement
- Proposal structured around the RFP's evaluation criteria

### Error Flow
**Prompt**: "Write me a proposal"
**Expected result**:
- Client/subject unclear → ask the user clarifying questions
- Proceed based on the answers
- Validation report notes "client information estimated — revise after confirmation"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| roi-calculator | `.claude/skills/roi-calculator/SKILL.md` | pricing-strategist, solution-architect | ROI/TCO/NPV/IRR calculation, scenario analysis |
| win-theme-builder | `.claude/skills/win-theme-builder/SKILL.md` | differentiator, client-analyst | Win theme building, competitive positioning, ghosting strategy |
