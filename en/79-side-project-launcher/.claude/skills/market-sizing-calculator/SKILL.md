---
name: market-sizing-calculator
description: "Market sizing calculator for estimating a side project's market size and validating its revenue model. The 'idea-validator' agent must use this skill's TAM/SAM/SOM framework, revenue model calculations, and competitive analysis matrix when validating an idea's market potential. Use for 'market size estimation', 'revenue model validation', 'competitive analysis', etc. Note: tech stack selection and MVP design are outside this skill's scope."
---

# Market Sizing Calculator — Market Sizing Calculator

Quantitatively estimates a side project's market opportunity and validates its revenue potential.

## TAM/SAM/SOM Framework

### Definitions and Calculation

```
TAM (Total Addressable Market): Total market size
  → All potential customers with the problem × annual willingness to spend

SAM (Serviceable Addressable Market): Reachable market
  → TAM × region/language/platform constraint filters

SOM (Serviceable Obtainable Market): Realistically obtainable market
  → SAM × realistic market share (solo side project: 0.1-1%)
```

### Top-Down Approach

```
Example: A web app for developer interview prep

TAM: 27M software developers worldwide × $50/year willingness to spend
   = $1.35B

SAM: Korean-speaking users (about 500K developers in Korea) × $50
   = $25M

SOM: 1% achievable market share (solo operation)
   = $250K (about ₩330M/year)
```

### Bottom-Up Approach

```
Example: A web app for developer interview prep

Expected monthly paid conversions:
  Blog/social → visitors: 10,000/month
  Sign-up conversion: 10% = 1,000
  Paid conversion: 5% = 50
  Monthly subscription: ₩9,900

MRR = 50 × ₩9,900 = ₩495,000
ARR = ₩5.94M

Growth scenario (after 12 months):
  3× visitors → MRR ₩1.5M → ARR ₩18M
```

## Calculations by Revenue Model

### Subscription Model (SaaS)

```
Key metrics:
  MRR = paying users × monthly subscription
  ARR = MRR × 12
  LTV = ARPU / churn rate
  CAC = marketing spend / new paying subscribers

Health benchmarks:
  LTV/CAC > 3 (good)
  Churn < 5%/month (good)
  Payback period < 12 months

Example:
  100 users × ₩9,900/month = MRR ₩990K
  5% monthly churn → average lifetime 20 months
  LTV = ₩9,900 × 20 = ₩198,000
  Ad CAC ₩30,000 → LTV/CAC = 6.6 ✅
```

### Freemium Model

```
Free user → paid conversion: 2-5% (typical)
Premium pricing: differentiated features vs. free

Example:
  10,000 free → 3% paid conversion = 300
  ₩19,900/month → MRR ₩5.97M
```

### One-Time Purchase

```
Expected sales = exposure × conversion rate

Example (digital product):
  10,000 blog visits/month × 1% purchase conversion = 100 sales
  Price ₩29,000 → ₩2.9M/month
```

## Competitive Analysis Matrix

### Positioning Map

```
Price
  High ┌─────────┐
       │ [Comp B]│ [?Opportunity]
       │         │
       │         │
  Low  │ [Comp A]│ [Us]
       └─────────┘
       Low      High
         Features/differentiation
```

### Competitor Comparison Table

```markdown
| Item | Us | Comp A | Comp B | Comp C |
|------|----|--------|--------|--------|
| Price | Free/₩9.9K | Free | $19/month | Free |
| Core feature 1 | ✅ | ✅ | ✅ | ❌ |
| Core feature 2 | ✅ | ❌ | ✅ | ✅ |
| Differentiating feature | ✅ | ❌ | ❌ | ❌ |
| Korean language support | ✅ | ❌ | ❌ | ✅ |
| Mobile | ✅ | ❌ | ✅ | ❌ |
```

## Side Project Revenue Feasibility Score

```
Feasibility = (market_size × 0.2) + (differentiation × 0.25) + (executability × 0.3) + (revenue_model × 0.25)

Market size: SOM > ₩100M: 5, ₩50M+: 4, ₩10M+: 3, below: 2
Differentiation: unique: 5, strong: 4, moderate: 3, weak: 2, none: 1
Executability: have the skills + enough time: 5, learning needed: 3, difficult: 1
Revenue model: proven: 5, similar precedents: 4, experimental: 3, uncertain: 2

Grades:
  4.0+: 🟢 Promising — start right away
  3.0-3.9: 🟡 Review — validate with an MVP
  2.0-2.9: 🟠 Reconsider — consider pivoting
  Below 2.0: 🔴 Risky — explore other ideas
```

## Notes

- Use realistic figures appropriate to side-project scale
- Detailed market analysis: see `references/market-analysis-guide.md`
