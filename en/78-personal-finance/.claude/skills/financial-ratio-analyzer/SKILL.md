---
name: financial-ratio-analyzer
description: "Financial ratio analysis tool for diagnosing personal financial health. The 'financial-analyst' and 'finance-reviewer' agents must use this skill's financial ratio formulas, health benchmarks, and diagnostic framework when diagnosing financial status and verifying figures. Use for 'financial health diagnosis', 'financial ratio analysis', 'household financial checkup', etc. Note: investment strategy and tax-saving measures are outside this skill's scope."
---

# Financial Ratio Analyzer — Personal Financial Ratio Analyzer

Diagnoses the financial health of an individual/household using key ratios and suggests directions for improvement.

## 8 Core Financial Ratios

### 1. Savings Rate

```
Savings rate = (monthly savings + investments) / after-tax monthly income × 100

Good: 20%+    Adequate: 10-20%    At risk: below 10%

Benchmarks by age:
  20s: 15%+ (asset-building phase)
  30s: 20%+ (preparing to buy a home)
  40s: 25%+ (education costs, retirement prep)
  50s: 30%+ (retirement focus)
```

### 2. Consumption Ratio

```
Consumption ratio = monthly consumption spending / after-tax monthly income × 100

Good: 60% or less    Adequate: 60-80%    At risk: over 80%

50/30/20 rule:
  Essential spending (housing, food, transportation): 50% or less
  Discretionary spending (leisure, shopping): 30% or less
  Savings, investment, debt repayment: 20% or more
```

### 3. Emergency Fund Ratio

```
Emergency fund ratio = liquid assets / monthly essential spending

Good: 6+ months    Adequate: 3-6 months    At risk: under 3 months

Liquid assets: demand deposits + CMA + MMF (immediately convertible to cash)
Essential spending: housing + food + transportation + insurance + phone/internet + loan repayment
```

### 4. Debt-to-Asset Ratio

```
Debt ratio = total debt / total assets × 100

Good: 40% or less    Adequate: 40-60%    At risk: over 60%

Debts included: mortgages, personal loans, student loans, card loans, installments
Assets included: real estate, financial assets, severance pay, rental deposits, etc.
```

### 5. Debt-to-Income Ratio (DTI)

```
DTI = annual debt principal + interest payments / annual income × 100

Good: 30% or less    Adequate: 30-40%    At risk: over 40%

Bank loan screening criteria:
  Mortgage DTI limit: 40-60% (varies by region)
  DSR (all loans): within 40%
```

### 6. Housing Cost Ratio

```
Housing cost ratio = (monthly rent or loan interest + maintenance fees) / after-tax monthly income × 100

Good: 25% or less    Adequate: 25-30%    At risk: over 30%

Included: monthly rent/loan interest, maintenance fees, home insurance
Excluded: principal repayment (it builds assets)
```

### 7. Insurance Adequacy Ratio

```
Insurance ratio = total monthly premiums / after-tax monthly income × 100

Good: 7-10%    Excessive: over 15%    Insufficient: under 5%

Recommended coverage:
  Death benefit: 5-10× annual income
  Medical/indemnity: essential
  Three major illnesses: diagnosis benefit ₩30M+
```

### 8. Investment Asset Ratio

```
Investment asset ratio = (stocks + funds + ETFs + bonds) / total financial assets × 100

Recommended ratio = 100 - age (%)
  Age 25: 75% invested / 25% safe
  Age 35: 65% / 35%
  Age 45: 55% / 45%
  Age 55: 45% / 55%
```

## Overall Financial Health Score

```
Overall score = Σ(score per ratio × weight) / Σ(weights)

Score per ratio:
  Good: 100 points
  Adequate: 60 points
  At risk: 20 points

Weights:
  Savings rate: 3.0
  Emergency fund: 2.5
  Debt ratio: 2.5
  DTI: 2.0
  Consumption ratio: 1.5
  Housing cost: 1.5
  Insurance: 1.0
  Investment: 1.0

Grades:
  A (85+): Very healthy — aggressive asset building possible
  B (70-84): Healthy — balanced state
  C (55-69): Average — some improvement needed
  D (40-54): Vulnerable — systematic improvement needed
  F (under 40): At risk — urgent financial restructuring
```

## Financial Diagnosis Report Output Format

```markdown
## Personal Financial Health Diagnosis

**Diagnosis date**: [date] | **Overall grade**: [A/B/C/D/F] | **Score**: [XX/100]

### Key Ratio Dashboard
| Ratio | Current | Benchmark | Verdict | Improvement Direction |
|-------|---------|-----------|---------|----------------------|
| Savings rate | X% | 20%+ | 🟢/🟡/🔴 | - |
| Emergency fund | X months | 6+ months | 🟢/🟡/🔴 | - |
| Debt ratio | X% | 40% or less | 🟢/🟡/🔴 | - |
| DTI | X% | 30% or less | 🟢/🟡/🔴 | - |

### Needs Immediate Improvement (🔴)
1. [Item]: Current X% → Target X% (how to improve)

### Recommended Improvements (🟡)
1. [Item]: Current X% → Target X%

### Healthy Items (🟢)
1. [Item]: Meets benchmark
```

## Notes

- Reflects the Bank of Korea Survey of Household Finances and Living Conditions and Financial Supervisory Service standards
- Detailed diagnostic model: see `references/financial-diagnosis.md`
