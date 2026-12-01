---
name: compound-interest-simulator
description: "Tool for simulating compound interest and forecasting long-term asset growth. The 'investment-advisor' and 'tax-strategist' agents must use this skill's compound interest formulas, scenario comparisons, and retirement goal calculations when simulating investment returns and planning retirement funds. Use for 'compound interest calculation', 'asset growth forecast', 'retirement fund simulation', etc. Note: budget design and tax calculations are outside this skill's scope."
---

# Compound Interest Simulator — Compound Interest Simulator

Compound interest simulation, asset growth forecasting, and back-calculation of retirement funds.

## Core Compound Interest Formulas

### Lump-Sum Compounding

```
FV = PV × (1 + r)^n

FV: Future Value
PV: Present Value
r: Annual return (decimal)
n: Period (years)

Example: ₩10M invested at 7% per year for 30 years
  FV = ₩10M × (1.07)^30 = ₩76.12M
```

### Regular Contributions (Monthly)

```
FV = PMT × [(1 + r/12)^(12n) - 1] / (r/12)

PMT: Monthly contribution
r: Annual return
n: Period (years)

Example: ₩500K per month at 7% per year for 20 years
  FV = ₩500K × [(1.00583)^240 - 1] / 0.00583
     = ₩500K × 520.9 = ₩260.45M
  (principal ₩120M, gain ₩140.45M)
```

### Retirement Fund Back-Calculation (Required Monthly Contribution)

```
PMT = FV × (r/12) / [(1 + r/12)^(12n) - 1]

Example: ₩500M needed in 20 years, 7% expected annual return
  PMT = ₩500M × 0.00583 / [(1.00583)^240 - 1]
     = ₩500M × 0.00192 = ₩959K/month
```

## Rule of 72 (Time to Double)

```
Years to double ≈ 72 / annual return (%)

Doubling time by annual return:
  3%: 24 years
  5%: 14.4 years
  7%: 10.3 years
  10%: 7.2 years
  12%: 6 years
  15%: 4.8 years
```

## Expected Returns by Asset Class

| Asset | Expected Annual Return | Volatility (Std. Dev.) | Characteristics |
|-------|----------------------|------------------------|-----------------|
| Deposits/savings | 3-4% | 0% | Principal guaranteed, below inflation |
| Bonds (government) | 3-5% | 3-5% | Stable, inverse to interest rates |
| Bonds (corporate) | 4-7% | 5-8% | Higher yield within bonds |
| Equities (domestic) | 7-10% | 15-20% | Long-term growth, high volatility |
| Equities (developed) | 7-10% | 14-18% | Global diversification |
| Equities (emerging) | 8-12% | 20-25% | High growth and risk |
| Real estate (REITs) | 5-8% | 10-15% | Dividends + capital gains |
| Gold | 3-6% | 15-20% | Inflation hedge |

## Scenario Comparison Simulations

### Impact of Annual Return (₩1M per month, 30 years)

| Annual Return | Total Principal | Final Assets | Gain | Total Return |
|--------------|-----------------|--------------|------|--------------|
| 3% | ₩360M | ₩580M | ₩220M | 61% |
| 5% | ₩360M | ₩830M | ₩470M | 131% |
| 7% | ₩360M | ₩1.22B | ₩860M | 239% |
| 10% | ₩360M | ₩2.26B | ₩1.90B | 528% |

### Impact of Starting Age (₩500K per month, 7% per year)

| Starting Age | Investment Period | Principal | Final Assets | Notes |
|-------------|------------------|-----------|--------------|-------|
| 25 | 35 years | ₩210M | ₩1.08B | Early start |
| 30 | 30 years | ₩180M | ₩610M | 5-year delay costs ₩470M |
| 35 | 25 years | ₩150M | ₩410M | |
| 40 | 20 years | ₩120M | ₩260M | |

## Retirement Planning Calculations

### Required Retirement Funds

```
Monthly living expenses × 12 × years in retirement × inflation adjustment

Conservative calculation (inflation 3%, investment return 5%):
  Real return = 5% - 3% = 2%

For 25 years of retirement needing ₩3M per month:
  Required funds = ₩3M × 12 / 0.02 × [1 - (1.02)^(-25)]
                 ≈ ₩700M

4% withdrawal rule (shortcut):
  Retirement funds = annual living expenses / 0.04
  = ₩36M / 0.04 = ₩900M
```

### Accounting for National Pension Benefits

```
Adjusted required funds = total required funds - present value of National Pension

Expected National Pension benefits (2024 basis, 20 years of contributions):
  Average monthly income ₩3M → about ₩600K–800K per month
  Average monthly income ₩5M → about ₩1M–1.2M per month

Prepare the difference from personal assets
```

## Simulation Output Format

```markdown
## Asset Growth Simulation

**Initial investment**: ₩X | **Monthly contribution**: ₩X | **Expected return**: X%
**Investment period**: X years

| Year | Cumulative Principal | Asset Value | Gain | Return |
|------|---------------------|-------------|------|--------|
| 5 | ₩X | ₩X | ₩X | X% |
| 10 | ₩X | ₩X | ₩X | X% |
| 15 | ₩X | ₩X | ₩X | X% |
| 20 | ₩X | ₩X | ₩X | X% |
| 30 | ₩X | ₩X | ₩X | X% |

**Key insight**: [When the compounding effect becomes pronounced, additional effect of using tax-advantaged products, etc.]
```

## Notes

- Past returns do not guarantee future results
- Detailed simulation models: see `references/simulation-models.md`
