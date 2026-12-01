---
name: roi-calculator
description: "ROI calculation framework. Referenced by the pricing-strategist and solution-architect agents when quantifying return on investment in a proposal. Use for requests such as 'ROI calculation', 'cost-benefit analysis', or 'TCO'. Note: financial audits and tax consulting are out of scope."
---

# ROI Calculator — ROI Calculation Framework

Standardizes return-on-investment analysis for the pricing-strategist / solution-architect agents.

## Basic ROI Formula

```
ROI = (net gain / total investment) × 100

Net gain = total return (benefits) - total cost
Total investment = initial investment + operating costs
```

## TCO (Total Cost of Ownership) Analysis

### Cost Categories

| Category | Items | Basis |
|----------|-------|-------|
| Initial investment | Licenses, hardware, build | One-time |
| Implementation | Consulting, customization, training | Project duration |
| Operations | Maintenance, labor, infrastructure | Annual |
| Hidden costs | Lost productivity, opportunity cost, risk | Estimated |

### TCO Comparison Template

| Cost Item | Current (AS-IS) | Proposed (TO-BE) | Difference |
|-----------|----------------|------------------|-----------|
| Initial investment | ₩0 | ₩500M | +₩500M |
| Annual operating cost | ₩300M | ₩100M | -₩200M |
| 3-year TCO | ₩900M | ₩800M | -₩100M |
| 5-year TCO | ₩1.5B | ₩1B | -₩500M |

## Payback Period

```
Simple payback period = initial investment / annual net cash flow

Example:
  Initial investment: ₩500M
  Annual savings: ₩200M
  Payback = 500 / 200 = 2.5 years
```

## NPV (Net Present Value)

```
NPV = Σ [CF_t / (1+r)^t] - initial investment

CF_t = net cash flow in year t
r = discount rate (usually WACC or target return)
t = year (1–N)

Decision rule:
  NPV > 0 → worth investing
  NPV < 0 → reject the investment
```

### NPV Calculation Template

| Year | Cash Flow | Discount Factor (10%) | Present Value |
|------|-----------|----------------------|---------------|
| 0 | -₩500M | 1.000 | -₩500M |
| 1 | ₩150M | 0.909 | ₩136M |
| 2 | ₩200M | 0.826 | ₩165M |
| 3 | ₩250M | 0.751 | ₩188M |
| 4 | ₩250M | 0.683 | ₩171M |
| 5 | ₩250M | 0.621 | ₩155M |
| **NPV** | | | **₩315M** |

## IRR (Internal Rate of Return)

```
IRR = the discount rate at which NPV = 0

Decision rule:
  IRR > WACC → worth investing
  IRR > target return → attractive investment

How to phrase it:
  "This investment's IRR of 28%
   comfortably exceeds the company's 15% hurdle rate."
```

## Quantifying Qualitative Benefits

### Calculation by Benefit Category

| Benefit Type | Calculation | Example |
|-------------|------------|---------|
| Time savings | Hours saved × hourly rate × occurrences per year | 20h × ₩50K × 50 = ₩50M |
| Error reduction | Reduction in errors × cost per error | 100 × ₩500K = ₩50M |
| Productivity gain | Increase in throughput × revenue per unit | +200 × ₩100K = ₩20M |
| Lower turnover | Fewer departures × hiring cost | 5 × ₩20M = ₩100M |
| Customer satisfaction | NPS gain → repurchase rate → revenue | Indirect estimate |

## Scenario Analysis

| Scenario | Assumptions | ROI | Payback |
|----------|------------|-----|---------|
| Pessimistic | 50% of benefits, 120% of costs | 85% | 3.2 years |
| Base | 100% of benefits, 100% of costs | 180% | 2.1 years |
| Optimistic | 130% of benefits, 90% of costs | 290% | 1.4 years |

**Proposal recommendation**: The case is only persuasive if investment value holds even in the pessimistic scenario.

## Guide to Presenting ROI in a Proposal

### One-Page ROI Summary

```
┌──────────────────────────────┐
│  Investment Summary          │
│  Total investment: ₩500M     │
│  3-year ROI: 180%            │
│  Payback: 2.1 years          │
│  NPV: ₩315M (10% discount)   │
│                              │
│  Top 3 benefits:             │
│  1. Opex savings: ₩200M/yr   │
│  2. Productivity: ₩80M/yr    │
│  3. Fewer errors: ₩50M/yr    │
└──────────────────────────────┘
```

## Quality Checklist

| Item | Standard |
|------|---------|
| Cost completeness | Covers all 4 TCO categories |
| Benefit support | Calculation logic stated for each benefit |
| Scenarios | Pessimistic/base/optimistic |
| Discount rate | Basis stated (WACC, etc.) |
| Time horizon | At least 3 years, 5 recommended |
| Risk | Sensitivity analysis on key assumptions |
