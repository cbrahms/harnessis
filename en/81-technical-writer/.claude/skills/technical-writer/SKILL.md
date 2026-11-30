---
name: technical-writer
description: "A pipeline where an agent team collaborates to write professional technical documentation. Use this skill for all technical writing, such as 'write technical documentation', 'API docs', 'architecture document', 'user guide', 'developer docs', 'write a README', 'make a tutorial', 'operations manual', 'technical blog post', 'documentation', or 'technical specification'. Also supports review and improvement when existing code or documents are available. Note: writing source code, running tests, building CI/CD, and deploying documentation hosting are outside this skill's scope."
---

# Technical Writer — Technical Documentation Pipeline

An agent team collaborates to produce structure design → writing → diagrams → review → version control in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| info-architect | `.claude/agents/info-architect.md` | Structure design, audience analysis, table of contents | info-architect |
| doc-writer | `.claude/agents/doc-writer.md` | Body text, code examples, tutorials | doc-writer |
| diagram-maker | `.claude/agents/diagram-maker.md` | Mermaid diagrams, visual aids | diagram-maker |
| tech-reviewer | `.claude/agents/tech-reviewer.md` | Accuracy, completeness, consistency checks | tech-reviewer |
| version-controller | `.claude/agents/version-controller.md` | Metadata, change history, publishing | version-controller |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Document topic**: What the document is about
    - **Document type** (optional): API/tutorial/guide/architecture/operations
    - **Audience** (optional): Role, technical level
    - **Reference material** (optional): Source code, existing docs, specs
    - **Existing files** (optional): Existing drafts, structure proposals
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Structure design | architect | None | `_workspace/01_doc_structure.md` |
| 2a | Body writing | writer | Task 1 | `_workspace/02_doc_draft.md` |
| 2b | Diagrams | diagram | Task 1 | `_workspace/03_diagrams.md` |
| 3 | Technical review | reviewer | Tasks 2a, 2b | `_workspace/04_review_report.md` |
| 4 | Version control | version | Tasks 1–3 | `_workspace/05_version_meta.md` |

Tasks 2a (body) and 2b (diagrams) **run in parallel**. Both depend only on Task 1 (structure), so they can start simultaneously.

**Inter-agent communication flow:**
- architect done → sends table of contents and content strategy to writer, diagram requirements to diagram, metadata to version
- writer ↔ diagram: coordinate placements and captions
- reviewer cross-validates body + diagrams. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)
- version finalizes the metadata, incorporating the review results

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user:
    - Document structure — `01_doc_structure.md`
    - Document body — `02_doc_draft.md`
    - Diagrams — `03_diagrams.md`
    - Review report — `04_review_report.md`
    - Version metadata — `05_version_meta.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Write the full technical document" | **Full Pipeline** | All 5 agents |
| "Just outline the document structure" | **Design Mode** | architect + reviewer |
| "Write a document from this content" (structure exists) | **Writing Mode** | writer + diagram + reviewer |
| "Add diagrams to this document" | **Diagram Mode** | diagram + reviewer |
| "Review this document" | **Review Mode** | reviewer alone |
| "Update this document" (existing version) | **Update Mode** | writer + reviewer + version |

**Using existing files**: If existing documents, code, or specs are provided, skip the corresponding stages or work from the existing material.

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
| Unclear topic/scope | Present candidate audiences/purposes and prompt the user to choose |
| Insufficient technical detail | Insert [needs confirmation] tags and verify during review |
| Code examples can't be verified | Mark "needs verification" and recommend that readers test them |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Document our team's payment API. The audience is external developers, and there are 5 REST API endpoints."
**Expected result**:
- Structure: API reference type, audience analysis for external developers, a section per endpoint
- Body: Authentication, details for all 5 endpoints, error codes, example code
- Diagrams: Authentication flow sequence, payment process flowchart
- Review: Technical accuracy and completeness verified
- Version: v1.0.0, Published status

### Existing File Flow
**Prompt**: "The document structure is already done — write the body" + attached structure file
**Expected result**:
- Writing Mode: writer + diagram + reviewer deployed
- architect skipped; work proceeds from the existing structure

### Error Flow
**Prompt**: "Write a technical document — the topic is roughly our whole system"
**Expected result**:
- Scope too large → architect proposes splitting into separate documents (architecture overview, API, operations guide, etc.)
- Audience unclear → presents candidates: internal developers/external developers/operations team
- Work starts with the highest-priority document

## Agent Extension Skills

Domain-specific skills that strengthen each agent's expertise:

| Extension Skill | Path | Target Agent | Role |
|----------------|------|-------------|------|
| diagram-patterns | `.claude/skills/diagram-patterns/SKILL.md` | diagram-maker | Mermaid diagram pattern library (architecture, sequence, flowchart, ER, state diagrams) |
| api-doc-standards | `.claude/skills/api-doc-standards/SKILL.md` | doc-writer | REST API documentation standards (endpoint template, error codes, pagination, auth) |
| code-example-patterns | `.claude/skills/code-example-patterns/SKILL.md` | doc-writer | Code example patterns (5-part structure, per-language style, tutorial organization) |
