---
name: security-audit
description: "A full security audit pipeline where an agent team collaborates on vulnerability scanning, code security analysis, penetration test scenario writing, and remediation recommendations. Use this skill for all security audit work, such as 'run a security audit', 'vulnerability check', 'security assessment', 'code security analysis', 'penetration test report', 'security vulnerability scan', 'OWASP check', 'secure coding review', 'security improvement plan', or 'infrastructure security check'. Also supports cases where only code analysis or only remediation recommendations are needed. Note: executing real network intrusions, malware analysis, SOC operations, and real-time security monitoring are outside this skill's scope."
---

# Security Audit — Full Security Audit Pipeline

An agent team collaborates to perform a security audit's vulnerability scanning → code analysis → penetration test reporting → remediation recommendations in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| vulnerability-scanner | `.claude/agents/vulnerability-scanner.md` | CVE, dependency, and misconfiguration scanning | vulnerability-scanner |
| code-analyst | `.claude/agents/code-analyst.md` | SAST, secure coding, pattern detection | code-analyst |
| pentest-reporter | `.claude/agents/pentest-reporter.md` | Attack scenarios, PoC, impact analysis | pentest-reporter |
| security-consultant | `.claude/agents/security-consultant.md` | Remediation recommendations, roadmap, framework mapping | security-consultant |
| audit-reviewer | `.claude/agents/audit-reviewer.md` | Cross-validation, risk rating adjustment, final report | audit-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Audit target**: Code repository, infrastructure, application URL
    - **Audit scope**: Full/partial, included/excluded items
    - **Tech stack**: Languages, frameworks, cloud, DB
    - **Regulatory requirements** (optional): GDPR, Personal Information Protection Act, Electronic Financial Supervision Regulations
    - **Existing reports** (optional): Previous audit reports, vulnerability lists
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If target code is provided, finalize the analysis scope
5. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
6. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1a | Vulnerability scan | scanner | None | `_workspace/01_vulnerability_scan.md` |
| 1b | Code security analysis | analyst | None | `_workspace/02_code_analysis.md` |
| 2 | Penetration test report | pentest | Tasks 1a, 1b | `_workspace/03_pentest_report.md` |
| 3 | Remediation recommendations | consultant | Tasks 1a, 1b, 2 | `_workspace/04_remediation_plan.md` |
| 4 | Audit review | reviewer | Tasks 1a, 1b, 2, 3 | `_workspace/05_audit_report.md` |

Tasks 1a (scan) and 1b (code analysis) **run in parallel**. Neither has initial dependencies, so they can start simultaneously.

**Inter-agent communication flow:**
- scanner done → sends CWE mappings to analyst, exploitable vulnerabilities to pentest
- analyst done → sends data flows and attack vectors to pentest
- pentest done → sends business impact and urgency to consultant
- consultant done → sends the full remediation plan to reviewer
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Organize the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user:
    - Vulnerability scan — `01_vulnerability_scan.md`
    - Code analysis — `02_code_analysis.md`
    - Penetration test — `03_pentest_report.md`
    - Remediation recommendations — `04_remediation_plan.md`
    - Final audit report — `05_audit_report.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Run a full security audit" | **Full Audit** | All 5 agents |
| "Analyze this code's security" | **Code Analysis Mode** | analyst + reviewer |
| "Run a vulnerability scan" | **Scan Mode** | scanner + reviewer |
| "Create a security improvement plan" (existing report) | **Consulting Mode** | consultant + reviewer |
| "Review this security report" | **Review Mode** | reviewer alone |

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
| No code provided | Ask the user for the code path; provide a general security checklist up front |
| CVE DB unreachable | Analyze from local knowledge, marked "offline scan" |
| Unknown tech stack | Attempt auto-detection from file extensions/import statements |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Run a full security audit on this Node.js Express web app codebase"
**Expected result**:
- Scan: npm dependency CVE list, secret detection, configuration review
- Code analysis: OWASP Top 10 vulnerabilities (XSS, SQL Injection, CSRF, etc.) with fix code
- Penetration test: 3–5 attack scenarios, MITRE ATT&CK mapping, PoC procedures
- Remediation: NIST CSF gap analysis, short/mid/long-term roadmap
- Review: All consistency matrix items confirmed

### Existing File Flow
**Prompt**: "Check remediation progress against the previous audit report and add recommendations" + attached previous report
**Expected result**:
- Previous report copied to `_workspace/`
- Consulting Mode: consultant + reviewer deployed
- Track whether previous vulnerabilities were resolved + new recommendations

### Error Flow
**Prompt**: "Do a security check — I'll give you the code later"
**Expected result**:
- Without code, provide a general security audit checklist and framework mapping up front
- State "detailed analysis possible once code is provided"
- Guide infrastructure/configuration-level check items

## Agent Extension Skills

| Skill | Path | Enhanced Agent | Role |
|-------|------|---------------|------|
| owasp-testing-guide | `.claude/skills/owasp-testing-guide/SKILL.md` | code-analyst, pentest-reporter | Per-vulnerability OWASP Top 10 test methods, remediation guide |
| cve-analysis | `.claude/skills/cve-analysis/SKILL.md` | vulnerability-scanner | CVSS interpretation, dependency scanning tools, secret detection |
| threat-modeling | `.claude/skills/threat-modeling/SKILL.md` | security-consultant, pentest-reporter | STRIDE, DREAD, Attack Tree, attack surface analysis |
