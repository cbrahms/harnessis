---
name: risk-scoring-matrix
description: "Risk scoring matrix and quantitative analysis tools. Referenced by the assessment-analyst agent when systematically assessing risk probability and impact. Use for requests such as 'risk matrix', 'probability-impact analysis', or 'risk score'. Note: actuarial work and financial risk modeling are out of scope."
---

# Risk Scoring Matrix — Risk Scoring Matrix

Standardizes the assessment-analyst agent's quantitative/qualitative risk assessment.

## 5x5 Probability–Impact Matrix

### Probability Levels

| Level | Score | Probability Range | Description |
|-------|-------|------------------|-------------|
| Very low | 1 | <5% | Rarely occurs |
| Low | 2 | 5–20% | Unlikely |
| Medium | 3 | 20–50% | Could occur |
| High | 4 | 50–80% | Likely |
| Very high | 5 | >80% | Almost certain |

### Impact Levels

| Level | Score | Schedule | Cost | Quality | Scope |
|-------|-------|----------|------|---------|-------|
| Negligible | 1 | <1 week | <1% | Negligible | Negligible |
| Minor | 2 | 1–2 weeks | 1–5% | Some areas | Some features |
| Moderate | 3 | 2–4 weeks | 5–10% | Major areas | Major features |
| Severe | 4 | 1–3 months | 10–25% | Across the board | Core features |
| Critical | 5 | >3 months | >25% | Unusable | Project failure |

### Risk Score = Probability × Impact

```
           Impact
     1   2   3   4   5
  ┌───┬───┬───┬───┬───┐
5 │ 5 │10 │15 │20 │25 │  P
4 │ 4 │ 8 │12 │16 │20 │  r
3 │ 3 │ 6 │ 9 │12 │15 │  o
2 │ 2 │ 4 │ 6 │ 8 │10 │  b
1 │ 1 │ 2 │ 3 │ 4 │ 5 │
  └───┴───┴───┴───┴───┘

Ratings: 🟢 1–4 Low | 🟡 5–9 Moderate | 🟠 10–15 High | 🔴 16–25 Extreme
```

## Risk Categories (RBS)

### Risk Breakdown Structure

```
Project risks
├── Technical risks
│   ├── Technical complexity
│   ├── Technology maturity
│   ├── Integration issues
│   └── Performance/quality
├── Management risks
│   ├── Schedule estimation
│   ├── Resource availability
│   ├── Scope changes
│   └── Communication
├── External risks
│   ├── Vendors/supply
│   ├── Regulatory changes
│   ├── Market shifts
│   └── Environment/disasters
└── Organizational risks
    ├── Staff turnover
    ├── Priority changes
    ├── Budget cuts
    └── Organizational change
```

## Quantitative Risk Analysis

### EMV (Expected Monetary Value)

```
EMV = probability × impact (amount)

Threat: EMV = 30% × (-₩500M) = -₩150M
Opportunity: EMV = 40% × (+₩300M) = +₩120M

Total project EMV = Σ individual EMVs
→ Basis for the contingency reserve
```

### Sensitivity Analysis (Tornado Diagram)

```
Impact range by variable (on project cost):

FX fluctuation    ████████████████████ ±₩300M
Labor costs       ███████████████ ±₩220M
Delivery delays   ██████████ ±₩150M
Quality issues    ████████ ±₩120M
Regulatory change ██████ ±₩80M

→ FX fluctuation is the most sensitive variable → manage it first
```

## Risk Register Template

| ID | Risk | Category | Probability | Impact | Score | Rating | Response | Owner | Status |
|----|------|----------|------------|--------|-------|--------|----------|-------|--------|
| R01 | [description] | Technical | 4 | 5 | 20 | 🔴 | Mitigate | [name] | Active |
| R02 | [description] | Management | 3 | 3 | 9 | 🟡 | Accept | [name] | Monitoring |

## KRI (Key Risk Indicator) Design

| KRI | Threshold | Measurement Frequency | Trigger |
|-----|-----------|----------------------|---------|
| Schedule SPI | <0.9 | Weekly | Reassess schedule risks |
| Cost CPI | <0.9 | Monthly | Reassess budget risks |
| Defect rate | >5% | Per sprint | Reassess quality risks |
| Turnover rate | >15% | Monthly | Reassess staffing risks |

## Quality Checklist

| Item | Standard |
|------|---------|
| Matrix | 5x5 probability–impact applied |
| Categories | All 4 RBS categories covered |
| Quantitative analysis | EMV or scenario analysis |
| KRIs | At least 1 per risk |
| Rating criteria | 4-level color coding |
| Update cycle | Risk reassessment schedule stated |
