---
name: open-source-launcher
description: "A full launch pipeline where an agent team collaborates to prepare an open-source project launch — code cleanup, documentation, license selection, and community building. Use this skill for all open-source launch work, such as 'prepare for open-source release', 'open-source this project', 'prepare for GitHub release', 'choose an open-source license', 'write a README', 'create a CONTRIBUTING guide', 'design an open-source community', 'release preparation', 'set up CI/CD', or 'pre-release code check'. Also supports cases where only a README or only a license review is needed. Note: actually creating repositories, calling GitHub settings APIs, and publishing to package registries are outside this skill's scope."
---

# Open Source Launcher — Open-Source Project Launch Pipeline

An agent team collaborates to prepare an open-source project's code cleanup → documentation → licensing → community in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| code-organizer | `.claude/agents/code-organizer.md` | Restructuring, refactoring, code standards | code-organizer |
| doc-writer | `.claude/agents/doc-writer.md` | README, contribution guide, API docs | doc-writer |
| license-specialist | `.claude/agents/license-specialist.md` | License selection, compatibility, legal review | license-specialist |
| community-manager | `.claude/agents/community-manager.md` | Governance, CoC, issue templates, CI/CD | community-manager |
| launch-reviewer | `.claude/agents/launch-reviewer.md` | Cross-validation, launch readiness, final checklist | launch-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Project code**: The code or repository to open-source
    - **Project type**: Library/framework/tool/application
    - **Target users**: Who will use this project
    - **License preference** (optional): Whether commercial use is allowed, copyleft preference, etc.
    - **Existing docs** (optional): Already-written README or documentation
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Code cleanup | code-organizer | None | `_workspace/01_code_organization.md` |
| 2a | Documentation | doc-writer | Task 1 | `_workspace/02_documentation.md` |
| 2b | License review | license-specialist | Task 1 | `_workspace/03_license_review.md` |
| 3 | Community setup | community-manager | Tasks 1, 2a, 2b | `_workspace/04_community_setup.md` |
| 4 | Launch review | launch-reviewer | Tasks 1–3 | `_workspace/05_launch_report.md` |

Tasks 2a (documentation) and 2b (licensing) **run in parallel**.

**Inter-agent communication flow:**
- organizer done → sends project structure and API to doc-writer, dependency list to license, build/test procedures to community
- doc-writer done → asks community to confirm consistency between CONTRIBUTING and issue templates
- license done → sends license section content to doc-writer, CLA/DCO to community
- community done → sends the full setup to reviewer
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/` and `_workspace/generated_files/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user:
    - Code cleanup — `01_code_organization.md`
    - Documentation package — `02_documentation.md`
    - Licensing — `03_license_review.md`
    - Community — `04_community_setup.md`
    - Launch report — `05_launch_report.md`
    - Generated files — `generated_files/` (README, LICENSE, CONTRIBUTING, CI, etc.)

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Prepare the full open-source launch" | **Full Launch** | All 5 agents |
| "Write a README" | **Docs Mode** | doc-writer + reviewer |
| "Review the license" | **License Mode** | license-specialist + reviewer |
| "Set up CI/CD" | **CI Mode** | community-manager + reviewer |
| "Check before open-source release" | **Review Mode** | reviewer alone |

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Generated files | `_workspace/generated_files/` | Files to actually place in the project |
| Message-based | SendMessage | Real-time key information transfer, revision requests |

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| No code provided | Provide a general open-source project template and checklist |
| Project language unknown | Proceed with general-purpose settings (EditorConfig, gitignore), listing per-language options |
| License conflict | Present replacement packages or license-change options |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "I want to open-source this Python CLI tool under the MIT license and publish it to PyPI."
**Expected result**:
- Code cleanup: pyproject.toml setup, structure standardization, secret scan, .gitignore
- Docs: README (badges + Quick Start + API), CONTRIBUTING, CHANGELOG
- Licensing: MIT selected, dependency compatibility confirmed, LICENSE file generated
- Community: GitHub Actions CI, PyPI publishing workflow, issue/PR templates
- Review: Full consistency matrix, final launch checklist

### Existing File Flow
**Prompt**: "I already have a README — review the license and set up CI" + attached README
**Expected result**:
- Existing README copied to `_workspace/generated_files/README.md`
- License Mode + CI Mode combined: license + community + reviewer deployed

### Error Flow
**Prompt**: "Get this ready for open source — the code isn't cleaned up yet"
**Expected result**:
- Without code, provide a general open-source checklist and template set
- State "detailed analysis possible once code is provided"
- Provide a general project structure + doc templates + license comparison table up front

## Agent Extension Skills

| Skill | Path | Enhanced Agent | Role |
|-------|------|---------------|------|
| license-compatibility-matrix | `.claude/skills/license-compatibility-matrix/SKILL.md` | license-specialist | License compatibility matrix, SPDX, dual licensing, conflict resolution |
| community-health-metrics | `.claude/skills/community-health-metrics/SKILL.md` | community-manager, doc-writer | CHAOSS metrics, GitHub configuration, issue/PR templates, contributor onboarding |
