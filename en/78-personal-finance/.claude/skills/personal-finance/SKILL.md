---
name: personal-finance
description: "A pipeline where an agent team collaborates to build a comprehensive personal finance plan. Use this skill for all personal finance topics, such as 'help me manage my finances', 'organize my household budget', 'how to save money', 'how should I invest', 'ways to save on taxes', 'optimize year-end tax settlement', 'retirement preparation', 'make me a budget', 'savings plan', 'wealth building', 'asset management', or 'financial planning'. Can start from analysis when existing household budget data is available. Note: executing real financial transactions, trading securities, and filing taxes on the user's behalf are outside this skill's scope."
---

# Personal Finance — Comprehensive Personal Finance Pipeline

An agent team collaborates to produce income/expense analysis → budget design → investment strategy → tax-saving measures → retirement planning in one pass.

## Execution Mode

**Agent Team** — 5 agents communicate directly via SendMessage and cross-verify each other's work.

## Agent Roster

| Agent | File | Role | subagent_type |
|-------|------|------|---------------|
| financial-analyst | `.claude/agents/financial-analyst.md` | Income/expense analysis, financial health diagnosis | financial-analyst |
| budget-planner | `.claude/agents/budget-planner.md` | Budget design, savings plan | budget-planner |
| investment-advisor | `.claude/agents/investment-advisor.md` | Asset allocation, portfolio design | investment-advisor |
| tax-strategist | `.claude/agents/tax-strategist.md` | Tax-saving strategy, retirement planning | tax-strategist |
| finance-reviewer | `.claude/agents/finance-reviewer.md` | Cross-validation, numeric consistency checks | finance-reviewer |

## Workflow

### Phase 1: Preparation (performed directly by the orchestrator)

1. Extract from user input:
    - **Income information**: Monthly income, income type (salaried/business/freelance)
    - **Spending information** (optional): Monthly spending breakdown or approximate scale
    - **Assets & debts** (optional): Assets held, current loans
    - **Financial goals** (optional): Saving, investing, buying a home, retirement, etc.
    - **Existing files** (optional): Household budget data, existing financial plans, etc.
2. Create the `_workspace/` directory at the project root
3. Organize the input and save it to `_workspace/00_input.md`
4. If existing files are provided, copy them to `_workspace/` and skip the corresponding Phase
5. Determine the **execution mode** based on the scope of the request

### Phase 2: Team Assembly and Execution

| Order | Task | Owner | Depends On | Deliverable |
|-------|------|-------|-----------|-------------|
| 1 | Income/expense analysis | analyst | None | `_workspace/01_financial_analysis.md` |
| 2 | Budget design | planner | Task 1 | `_workspace/02_budget_plan.md` |
| 3a | Investment strategy | advisor | Tasks 1, 2 | `_workspace/03_investment_strategy.md` |
| 3b | Tax-saving & retirement plan | strategist | Tasks 1, 2 | `_workspace/04_tax_strategy.md` |
| 4 | Comprehensive review | reviewer | Tasks 1–3 | `_workspace/05_review_report.md` |

Tasks 3a (investment) and 3b (tax) **run in parallel**. Both depend only on Task 2 (budget), so they can start simultaneously.

**Inter-agent communication flow:**
- analyst done → sends spending structure and reducible items to planner, investable amount and risk profile to advisor, income structure and tax burden to strategist
- planner done → sends monthly investable amount to advisor, savings/investment plan to strategist
- advisor ↔ strategist: share how tax-advantaged products are being used
- reviewer cross-validates all deliverables. On finding a 🔴 Must Fix: request a revision from the relevant agent → rework → re-verify (up to 2 rounds)

### Phase 3: Integration and Final Deliverables

1. Verify all files in `_workspace/`
2. Confirm that every 🔴 Must Fix in the review report has been addressed
3. Report the final summary to the user

## Scope-Based Modes

| User Request Pattern | Execution Mode | Deployed Agents |
|---------------------|----------------|-----------------|
| "Build a complete financial plan" | **Full Pipeline** | All 5 agents |
| "Just make me a budget" | **Budget Mode** | analyst + planner + reviewer |
| "How should I invest?" | **Investment Mode** | analyst + advisor + reviewer |
| "Tell me how to save on taxes" | **Tax Mode** | analyst + strategist + reviewer |
| "Plan my retirement" | **Retirement Mode** | analyst + strategist + reviewer |
| "Analyze this household budget" | **Analysis Mode** | analyst + reviewer |

**Using existing files**: If household budget data, an existing budget sheet, etc. is provided, skip the corresponding stage.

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
| No financial data provided | Simulate with average Korean household data, marked "sample data" |
| Web search fails | Apply general interest/tax rate benchmarks, marked "data limited" |
| Investable amount is ₩0 | Switch to an emergency-fund + debt-repayment-first strategy |
| Agent failure | Retry once → if it fails again, proceed without that deliverable and note the gap in the review report |
| 🔴 found in review | Request a revision from the relevant agent → rework → re-verify (up to 2 rounds) |

## Test Scenarios

### Happy Path
**Prompt**: "I'm an office worker earning ₩4M a month — help me with my finances overall. Rent is ₩700K and I'm barely saving anything."
**Expected result**:
- Analysis: Spending structure diagnosed against ₩4M income, warning that the savings rate is below benchmark
- Budget: 50/30/20-based budget table, savings goal of at least ₩800K per month
- Investment: Stable beginner portfolio, pension savings prioritized
- Tax: Year-end tax settlement optimization, pension savings tax credit utilization
- Review: Figures cross-validated, feasibility confirmed

### Existing File Flow
**Prompt**: "Build an investment strategy from this household budget data" + attached budget file
**Expected result**:
- Budget data used as the basis for `_workspace/01_financial_analysis.md`
- Investment Mode: analyst (data organization) + advisor + reviewer deployed

### Error Flow
**Prompt**: "I want to save some money — what should I do?"
**Expected result**:
- Insufficient financial data → analyst asks basic questions or simulates with average data
- Unclear goals → planner proposes staged goals: emergency fund → mid-term → long-term
- Review report notes "accuracy improves when real data is provided"

## Agent Extension Skills

| Agent | Extension Skill | Purpose |
|-------|----------------|---------|
| investment-advisor, tax-strategist | `compound-interest-simulator` | Compound interest calculation, asset growth forecasting, retirement planning |
| financial-analyst, finance-reviewer | `financial-ratio-analyzer` | Financial ratio analysis, health diagnosis, scoring |
