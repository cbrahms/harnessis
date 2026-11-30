---
name: media-mix-calculator
description: "A media-planner extension skill providing calculation formulas for core media metrics (GRP/CPM/CPC/CPA/ROAS), budget allocation models, and per-channel benchmark data for media mix design. Use when quantitative media planning analysis is needed — 'calculate media metrics,' 'CPM calculation,' 'ROAS analysis,' 'budget allocation,' 'media efficiency comparison,' 'per-channel benchmarks,' and similar requests. Note: actual ad platform integration and real-time bid optimization are outside this skill's scope."
---

# Media Mix Calculator — Media Metrics & Budget Allocation Models

Core metric formulas, budget allocation frameworks, and per-channel benchmark data that the media-planner agent applies when building media plans.

## Target Agents

`media-planner` — applies this skill's formulas and benchmarks directly to media planning.

## Core Media Metric Formulas

### Reach & Frequency Metrics

| Metric | Formula | Description |
|--------|---------|-------------|
| **GRP** | `reach(%) x frequency` | Total ad exposure volume |
| **TRP** | `target reach(%) x frequency` | Exposure volume within the target |
| **Reach** | `unique exposed users / target population x 100` | Share exposed at least once |
| **Frequency** | `total impressions / reached users` | Average exposures per person |
| **Effective Frequency** | typically 3–7 | Minimum exposures needed for message recall |

### Cost Efficiency Metrics

| Metric | Formula | Interpretation |
|--------|---------|----------------|
| **CPM** | `ad spend / impressions x 1,000` | Cost per 1,000 impressions |
| **CPC** | `ad spend / clicks` | Cost per click |
| **CTR** | `clicks / impressions x 100` | Click-through rate |
| **CPA** | `ad spend / conversions` | Cost per conversion |
| **CPL** | `ad spend / leads` | Cost per lead |
| **CPI** | `ad spend / installs` | Cost per app install |

### Profitability Metrics

| Metric | Formula | Interpretation |
|--------|---------|----------------|
| **ROAS** | `ad revenue / ad spend x 100` | Revenue vs ad spend (target 300%+) |
| **ROI** | `(revenue - cost) / cost x 100` | Return based on net profit |
| **LTV:CAC** | `customer lifetime value / customer acquisition cost` | 3:1 or higher is healthy |
| **Payback Period** | `CAC / monthly ARPU` | Months to recover CAC |

## Budget Allocation Models

### Model 1: Funnel-Based Allocation

| Campaign Goal | Awareness (Top) | Consideration (Mid) | Conversion (Bot) | Retention |
|---------------|-----------------|--------------------|--------------------|-----------|
| **Brand launch** | 50% | 30% | 15% | 5% |
| **Growth stage** | 30% | 35% | 25% | 10% |
| **Performance** | 10% | 20% | 55% | 15% |
| **Retention** | 10% | 15% | 25% | 50% |

### Model 2: The 70-20-10 Rule

| Category | Share | Purpose |
|----------|-------|---------|
| **Proven channels** | 70% | Channels with demonstrated past performance |
| **Expansion channels** | 20% | Channels with growth potential |
| **Experimental channels** | 10% | Testing new channels/formats |

### Model 3: SOV (Share of Voice) Based

- SOV > SOM (market share) → market share growth (Excess SOV rule)
- SOV 10%p above SOM → roughly 0.7%p annual SOM growth (FMCG basis)
- New brands: recommend SOV at 2x the target SOM

## Per-Channel Benchmarks (Korean market)

### Digital Advertising

| Channel | Avg CPM | Avg CPC | Avg CTR | Avg CPA |
|---------|---------|---------|---------|---------|
| Google Search | - | ₩500–2,000 | 3–8% | ₩10,000–50,000 |
| Google GDN | ₩1,000–3,000 | ₩100–500 | 0.3–1.0% | ₩20,000–80,000 |
| Naver SA | - | ₩300–3,000 | 5–12% | ₩8,000–40,000 |
| Meta (FB/IG) | ₩3,000–10,000 | ₩200–1,500 | 0.8–2.5% | ₩15,000–60,000 |
| YouTube | ₩2,000–5,000 | CPV ₩15–50 | VTR 15–35% | ₩20,000–100,000 |
| Kakao Moment | ₩2,000–6,000 | ₩150–800 | 0.5–2.0% | ₩15,000–50,000 |
| TikTok | ₩1,500–5,000 | ₩100–600 | 1.0–3.0% | ₩10,000–40,000 |

### Average CPA by Industry

| Industry | Search CPA | Social CPA | Avg ROAS |
|----------|-----------|------------|----------|
| E-commerce (fashion) | ₩15,000–30,000 | ₩10,000–25,000 | 300–500% |
| SaaS/IT | ₩30,000–80,000 | ₩20,000–60,000 | 200–400% |
| Education | ₩20,000–50,000 | ₩15,000–40,000 | 250–450% |
| F&B | ₩5,000–15,000 | ₩3,000–10,000 | 400–700% |
| Finance/Insurance | ₩50,000–150,000 | ₩30,000–100,000 | 150–300% |

## Budget Simulation Formula

```
[Input] Total budget X, duration N weeks, target conversions Z

Daily budget = X / (N x 7)
Required clicks = Z / conversion rate(%)
Required impressions = required clicks / CTR(%)
Required CPM = daily budget / (daily required impressions / 1,000)

[Validation]
Actual CPM <= required CPM? → feasible
Actual CPA x Z <= X? → budget sufficient
ROAS = (Z x AOV) / X x 100 → target met?
```

## Media Calendar Pacing Patterns

### Front-loading (launch campaigns)
W1–W2: 40% | W3: 30% | W4: 30%

### Even pacing (always-on campaigns)
25% evenly per week

### Flighting (long duration + limited budget)
W1–W2: ON 35% | W3: OFF | W4–W5: ON 35% | W6: OFF | W7–W8: ON 30%

## Channel Synergy Matrix

| Combination | Synergy Effect | Recommended Situation |
|-------------|----------------|----------------------|
| Search + Display | Display builds awareness → search converts | Performance campaigns |
| Social + Influencer | Influencer builds trust → social ads convert | Brand launches |
| Video + Retargeting | Video sparks interest → banners drive revisits | High-involvement products |
| Search + Social | Search captures intent → social builds relationships | Services/SaaS |
| OOH + Digital | Offline awareness → online conversion | O2O businesses |
