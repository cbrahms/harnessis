---
name: performance-optimizer
description: "A full pipeline where an agent team collaborates on application performance optimization — profiling, bottleneck analysis, optimization implementation, and benchmark verification. Use this skill for all performance improvement work, such as 'optimize performance', 'fix a slow API', 'query optimization', 'reduce response time', 'performance profiling', 'bottleneck analysis', 'benchmark test', 'improve loading speed', 'reduce P95 response time', or 'increase throughput'. Also supports cases where only a specific query optimization or profiling is needed. Note: directly provisioning infrastructure, configuring load balancers, and deploying CDN configuration are outside this skill's scope."
---

# Performance Optimizer — Full Performance Optimization Pipeline

An agent team collaborates to perform an application's profiling → bottleneck analysis → optimization → benchmarking in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| profiler | `.claude/agents/profiler.md` | CPU, memory, I/O, network profiling | profiler |
| bottleneck-analyst | `.claude/agents/bottleneck-analyst.md` | Hotspot identification, root cause, impact estimation | bottleneck-analyst |
| optimization-engineer | `.claude/agents/optimization-engineer.md` | Code/query/architecture optimization | optimization-engineer |
| benchmark-manager | `.claude/agents/benchmark-manager.md` | Test design, execution, comparative analysis | benchmark-manager |
| perf-reviewer | `.claude/agents/perf-reviewer.md` | Cross-validation, regression prevention, final report | perf-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Optimization target**: Code, API, query, or the whole system
    - **Performance goals**: Concrete figures for response time, throughput, memory usage, etc.
    - **Tech stack**: Language, framework, DB, infrastructure
    - **Current problem** (optional): Specific symptoms, error logs, user complaints
    - **Existing files** (optional): Profiling results, execution plans, code
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Profiling | profiler | None | `_workspace/01_profiling_report.md` |
| 2 | Bottleneck analysis | bottleneck-analyst | Task 1 | `_workspace/02_bottleneck_analysis.md` |
| 3 | Optimization implementation | optimization-engineer | Task 2 | `_workspace/03_optimization_plan.md` |
| 4 | Benchmark verification | benchmark-manager | Tasks 1, 3 | `_workspace/04_benchmark_results.md` |
| 5 | Performance review | perf-reviewer | Tasks 1–4 | `_workspace/05_review_report.md` |

**Inter-agent communication flow:**
- profiler done → sends hotspots and resource patterns to analyst, baseline figures to benchmark
- analyst done → sends bottleneck priorities and root causes to engineer, performance budget to benchmark
- engineer done → sends optimized code and expected figures to benchmark
- benchmark done → sends comparative analysis results to reviewer
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user:
    - Profiling — `01_profiling_report.md`
    - Bottleneck analysis — `02_bottleneck_analysis.md`
    - Optimization plan — `03_optimization_plan.md`
    - Benchmark — `04_benchmark_results.md`
    - Review report — `05_review_report.md`

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Optimize overall performance" | **Full Pipeline** | All 5 agents |
| "Profile this code" | **Profiling Mode** | profiler + reviewer |
| "Optimize this query" | **Query Optimization Mode** | profiler + analyst + engineer + reviewer |
| "Design a benchmark test" | **Benchmark Mode** | benchmark + reviewer |
| "Verify these optimization results" | **Review Mode** | reviewer alone |

## Data Transfer Protocol

| Strategy | Method | Purpose |
|----------|--------|---------|
| File-based | `_workspace/` directory | Store and share major deliverables |
| Message-based | SendMessage | Real-time key information transfer, revision requests |
| Task-based | TaskCreate/TaskUpdate | Progress tracking, dependency management |

## Error Handling

| Error Type | Strategy |
|-----------|----------|
| Profiling tools cannot run | Substitute static code analysis; provide a tool setup guide |
| No execution environment | Provide benchmark scripts + run guide; simulate expected results |
| Performance goals undefined | Propose goals based on industry standards (P95 < 200ms, error rate < 1%) |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "Our Django REST API has a P95 response time of 2 seconds and I want it under 500ms. Analyze the code and optimize it."
**Expected result**:
- Profiling: Analysis of Django middleware, ORM queries, and serialization; N+1 query detection
- Bottleneck analysis: DB queries account for 70% of total response time → diagnosed ORM N+1 + missing indexes
- Optimization: Apply select_related/prefetch_related, add indexes, cache querysets
- Benchmark: Before/after comparison with a k6 script, verifying P95 2s → 400ms
- Review: Consistency confirmed, regression risk assessed

### Existing File Flow
**Prompt**: "Analyze these profiling results and propose optimizations" + attached flame graph
**Expected result**:
- Existing profiling data used as `_workspace/01_profiling_report.md`
- profiler skipped; analyst + engineer + benchmark + reviewer deployed

### Error Flow
**Prompt**: "The site is slow but I don't know what's wrong"
**Expected result**:
- Profiling performed based on static code analysis
- General performance anti-pattern checklist applied
- Report notes "applying dedicated profiling tools is recommended"

## Agent Extension Skills

| Skill | Path | Enhanced Agent | Role |
|-------|------|---------------|------|
| query-optimization-patterns | `.claude/skills/query-optimization-patterns/SKILL.md` | bottleneck-analyst, optimization-engineer | Execution plan analysis, index design, N+1 resolution, pagination |
| caching-strategy-selector | `.claude/skills/caching-strategy-selector/SKILL.md` | optimization-engineer | Cache Aside/Write Through/Behind, invalidation, stampede prevention |
