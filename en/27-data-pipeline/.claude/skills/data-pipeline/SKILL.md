---
name: data-pipeline
description: "A full pipeline where an agent team collaborates to design and implement data pipeline ingestion, transformation, loading, quality validation, and monitoring. Use this skill for all data pipeline design and build work, such as 'design a data pipeline', 'build an ETL pipeline', 'automate data ingestion', 'data warehouse pipeline', 'ELT design', 'batch pipeline', 'streaming pipeline', 'create an Airflow DAG', 'design dbt models', or 'data quality validation framework'. Also supports cases where only quality validation or monitoring of an existing pipeline is needed. Note: directly running real-time streaming engines (Flink/Spark Streaming), provisioning cloud infrastructure, and database administrator (DBA) duties are outside this skill's scope."
---

# Data Pipeline — Data Pipeline Design & Implementation

An agent team collaborates to design and implement a data pipeline's ingestion → transformation → loading → quality validation → monitoring in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| etl-architect | `.claude/agents/etl-architect.md` | Source analysis, schema design, pipeline structure | etl-architect |
| data-quality-manager | `.claude/agents/data-quality-manager.md` | Validation rules, profiling, anomaly detection | data-quality-manager |
| scheduler-engineer | `.claude/agents/scheduler-engineer.md` | DAG design, dependencies, retry strategy | scheduler-engineer |
| monitoring-specialist | `.claude/agents/monitoring-specialist.md` | Metrics, alerts, dashboards, SLA | monitoring-specialist |
| pipeline-reviewer | `.claude/agents/pipeline-reviewer.md` | Cross-validation, consistency, operational readiness | pipeline-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Data sources**: Source systems (DB, API, files, streaming)
    - **Target system**: Data warehouse, data lake, analytics platform
    - **Business requirements**: Reporting cadence, SLA, data freshness
    - **Technical constraints** (optional): Cloud vendor, existing stack, budget
    - **Existing files** (optional): User-provided schemas, queries, config files
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request (see "Scope-Based Modes" below)

### Phase 2: Team Assembly and Execution

Assemble the team and assign tasks. Task dependencies are as follows:

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | ETL architecture design | etl-architect | None | `_workspace/01_etl_architecture.md` |
| 2a | Data quality plan | data-quality-manager | Task 1 | `_workspace/02_data_quality_plan.md` |
| 2b | Scheduling configuration | scheduler-engineer | Task 1 | `_workspace/03_scheduler_config.md` |
| 3 | Monitoring setup | monitoring-specialist | Tasks 1, 2a, 2b | `_workspace/04_monitoring_setup.md` |
| 4 | Pipeline review | pipeline-reviewer | Tasks 1, 2a, 2b, 3 | `_workspace/05_review_report.md` |

Tasks 2a (quality) and 2b (scheduling) **run in parallel**. Both depend only on Task 1 (architecture), so they can start simultaneously.

**Inter-agent communication flow:**
- etl-architect done → sends schemas and business rules to quality-manager, dependencies and resource requirements to scheduler, key metrics to monitoring
- quality-manager done → sends validation task insertion points and halt conditions to scheduler, quality metrics and SLAs to monitoring
- scheduler done → sends DAG execution metrics to monitoring
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

Organize the final deliverables based on the reviewer's report:

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user:
    - ETL architecture — `01_etl_architecture.md`
    - Quality management plan — `02_data_quality_plan.md`
    - Scheduling configuration — `03_scheduler_config.md`
    - Monitoring setup — `04_monitoring_setup.md`
    - Review report — `05_review_report.md`
    - Pipeline code — `pipeline_code/`

## Scope-Based Modes

Adjust the deployed agents based on the scope of the user's request:

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Design a data pipeline", "Build the full ETL" | **Full Pipeline** | All 5 agents |
| "Build a data quality validation framework" | **Quality Mode** | etl-architect + quality-manager + reviewer |
| "Design an Airflow DAG" | **Schedule Mode** | etl-architect + scheduler + reviewer |
| "Set up a pipeline monitoring dashboard" | **Monitoring Mode** | monitoring + reviewer |
| "Review this pipeline" | **Review Mode** | reviewer alone |

**Using existing files**: If the user provides existing files such as schemas or DAG code, copy them to the appropriate location in `_workspace/` and skip the agent for that stage.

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
| Missing source connection info | Architect proceeds with placeholder-based templates; deliverable notes "connection info not provided" |
| Unknown tech stack | Present options for each of AWS/GCP/Azure side by side and prompt the user to choose |
| Missing volume info | Present a three-tier architecture: small (10K/day), medium (1M/day), large (100M/day) |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Design a daily batch pipeline that loads PostgreSQL order data into a BigQuery data warehouse. Use Airflow."
**Expected result**:
- ETL architecture: PostgreSQL CDC/incremental load strategy, 4 layers Raw → Staging → Curated → Analytics
- Quality plan: P0/P1/P2 validation rules based on order data characteristics, revenue aggregate cross-check
- Scheduling: Airflow DAG code (extract → stage → curate → analytics → quality_check), retry policy
- Monitoring: Dashboard of daily load counts, latency, and quality score
- Review: Full consistency matrix

### Existing File Flow
**Prompt**: "Design data quality validation and monitoring for these dbt model files" + attached dbt model files
**Expected result**:
- Existing dbt models copied to `_workspace/`
- Quality Mode + Monitoring Mode combined: quality-manager + monitoring + reviewer deployed
- etl-architect and scheduler skipped

### Error Flow
**Prompt**: "Design a data pipeline quickly — there are several sources but I don't know exactly which yet"
**Expected result**:
- Architect proceeds with a generic multi-source pipeline template
- Per-source connector placeholders included, three volume-tier options presented
- Review report notes "Source information unconfirmed — redesign needed once confirmed"

## Agent Extension Skills

| Skill | Path | Enhanced Agent | Role |
|-------|------|---------------|------|
| data-quality-framework | `.claude/skills/data-quality-framework/SKILL.md` | data-quality-manager | Six quality dimensions, Great Expectations, dbt tests, data contracts |
| dag-orchestration-patterns | `.claude/skills/dag-orchestration-patterns/SKILL.md` | scheduler-engineer | Airflow DAG patterns, idempotency, retries, backfill, dependencies |
