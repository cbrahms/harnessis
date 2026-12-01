---
name: sop-writer
description: "A full pipeline where an agent team collaborates to produce a Standard Operating Procedure (SOP) from process analysis → procedure → checklists → training materials → version control in one pass. Use this skill for all SOP writing, such as 'create an SOP', 'write a standard operating procedure', 'work procedure', 'operations manual', 'operating procedure', 'write a procedure document', 'make a checklist', or 'document a business process'. If existing process documents are available, supports writing the procedure, checklists, and training materials. Note: building real BPM systems, developing workflow automation engines, and handling ISO certification audits on the user's behalf are outside this skill's scope."
---

# SOP Writer — Full Standard Operating Procedure Pipeline

An agent team collaborates to produce an SOP's process analysis → procedure → checklists → training materials → version control in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| process-analyst | `.claude/agents/process-analyst.md` | Current workflow analysis, SIPOC, RACI | process-analyst |
| procedure-writer | `.claude/agents/procedure-writer.md` | Step-by-step procedure, decision branches | procedure-writer |
| checklist-designer | `.claude/agents/checklist-designer.md` | Execution checklists, quality gate design | checklist-designer |
| training-developer | `.claude/agents/training-developer.md` | Training guide, scenario exercises, assessment questions | training-developer |
| version-controller | `.claude/agents/version-controller.md` | Version control, cross-validation | version-controller |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Target process**: Which work/procedure the SOP covers
    - **Scope**: Target departments/teams/organization
    - **Regulatory requirements** (optional): Relevant laws, certifications (ISO, HACCP, etc.)
    - **Existing documents** (optional): Current manuals, job descriptions, policy handbooks
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Process analysis | analyst | None | `_workspace/01_process_analysis.md` |
| 2 | Procedure writing | writer | Task 1 | `_workspace/02_procedure_document.md` |
| 3a | Checklist design | designer | Task 2 | `_workspace/03_checklists.md` |
| 3b | Training materials | developer | Task 2 | `_workspace/04_training_materials.md` |
| 4 | Version control and validation | controller | Tasks 3a, 3b | `_workspace/05_version_control.md` |

Tasks 3a (checklists) and 3b (training) **run in parallel**. Both depend only on Task 2 (procedure).

**Inter-agent communication flow:**
- analyst done → sends process flowchart + RACI + exception paths to writer, quality gate points to designer
- writer done → sends verification criteria to designer, difficult steps + common mistakes to developer
- designer done → sends checklist usage instructions to developer
- controller cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the validation report has been addressed
3. Report the final summary to the user:
    - Process analysis — `01_process_analysis.md`
    - Standard procedure — `02_procedure_document.md`
    - Checklist set — `03_checklists.md`
    - Training materials — `04_training_materials.md`
    - Version control and validation — `05_version_control.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Create an SOP", "full procedure" | **Full Pipeline** | All 5 agents |
| "Just write the procedure for this process" | **Procedure Mode** | analyst + writer + controller |
| "Just make checklists" (procedure provided) | **Checklist Mode** | designer + controller |
| "Make training materials" (procedure provided) | **Training Mode** | developer + controller |
| "Review this procedure" | **Review Mode** | controller alone |

**Using existing files**: If the user provides existing procedures, manuals, etc., skip the corresponding stages.

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

File naming convention: `{sequence}_{agent}_{deliverable}.{extension}`

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| No existing documents | Reconstruct the process through user interviews (chat), referencing industry standards |
| Regulatory requirements unclear | Research the industry's general regulatory framework with web search |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the validation report |
| 🔴 found in validation | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |
| Process too complex | Split into subprocesses and produce an SOP for each |

## Test Scenarios

### Happy Path
**Prompt**: "Create an SOP for onboarding new employees. It's for the HR team at a 50-person company."
**Expected result**:
- Process analysis: Flowchart of offer confirmed → onboarding paperwork → system registration → equipment issue → training → OJT
- Procedure: Detailed step-by-step procedure + RACI + decision branches
- Checklists: Pre-start / day one / first week / first month checklists
- Training: HR staff training guide + scenario exercises + assessment questions
- Validation: All consistency matrix items confirmed

### Existing Document Flow
**Prompt**: "Make checklists and training materials from this work manual" + manual file provided
**Expected result**:
- Process analysis and procedure writing skipped
- Provided manual organized into `_workspace/02_procedure_document.md`
- designer + developer + controller deployed

### Error Flow
**Prompt**: "Create an SOP for our team's work — there are no related documents"
**Expected result**:
- Analyst asks the user about the work
- Process reconstructed from the answers
- Validation report notes "Written from user interviews — needs on-the-floor validation"

## Agent Extension Skills

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| process-mapping | `.claude/skills/process-mapping/SKILL.md` | process-analyst | SIPOC, VSM, RACI, swim lane mapping methodology |
| checklist-design | `.claude/skills/checklist-design/SKILL.md` | checklist-designer | Checklist types, 7 principles, quality gate design |
