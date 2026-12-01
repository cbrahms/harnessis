---
name: kpi-dashboard-patterns
description: "KPI dashboard design patterns. Referenced when the analyst agent analyzes key metrics and the executive-summarizer builds dashboards for executive reporting. Use for requests such as 'KPI analysis', 'dashboard design', or 'management metrics'. Note: building real-time BI systems is out of scope."
---

# KPI Dashboard Patterns — KPI Dashboard Design Patterns

Patterns that standardize metric analysis and dashboard construction for the analyst / executive-summarizer agents.

## KPI Definition Framework (SMART-R)

| Element | Description | Example |
|---------|-------------|---------|
| **S**pecific | Specific measurement target | "Monthly new sign-ups" |
| **M**easurable | Quantitatively measurable | Clear figures (count, ₩, %) |
| **A**chievable | Attainable target | +20% year over year |
| **R**elevant | Linked to business goals | Revenue → customer acquisition → sign-ups |
| **T**ime-bound | Period stated | Monthly, quarterly, annual |
| **R**esponsible | Owner/department assigned | Team Lead Kim, Marketing |

## Dashboard Layout Patterns

### Pattern 1: Executive Dashboard

```
┌─────────────────────────────────────────┐
│  Scorecard (4–6 key KPIs)               │
│  [Revenue] [Op. profit] [Customers] [NPS]│
├──────────────────┬──────────────────────┤
│  Revenue trend   │  Results by segment  │
│  (line)          │  (stacked bar)       │
├──────────────────┼──────────────────────┤
│  Cost structure  │  Risks/issues        │
│  (donut)         │  (table)             │
└──────────────────┴──────────────────────┘
```

**Principles**:
- Top → bottom: summary → detail (inverted pyramid)
- Scorecard: current value + change vs. prior period + attainment vs. target
- Only the essentials on one page; details via drill-down

### Pattern 2: Operational Dashboard

```
┌─────────────────────────────────────────┐
│  Live status (traffic, error rate, latency)│
├──────────┬──────────┬───────────────────┤
│  Hourly  │  Daily   │  Weekly trend     │
│  trend   │  compare │                   │
├──────────┴──────────┴───────────────────┤
│  Alerts/anomaly detection log           │
└─────────────────────────────────────────┘
```

## KPI Analysis Methods

### Variance Analysis

```
Actual vs. target variance:
  Variance = actual - target
  Variance % = (actual - target) / target × 100

Variance grades:
  🟢 Within ±5%: Normal
  🟡 ±5–15%: Caution
  🔴 Over 15%: Warning → root cause analysis required
```

### Trend Analysis

| Analysis | Formula | Purpose |
|----------|---------|---------|
| MoM (month over month) | (this month - last month) / last month × 100 | Short-term trend |
| YoY (year over year) | (this month - same month last year) / same month last year × 100 | Removes seasonality |
| CAGR | (final value / initial value)^(1/n) - 1 | Long-term growth rate |
| Moving average | Average of the last N periods | Smooths volatility |

### Waterfall Analysis (Bridge Analysis)

```
Prior-period revenue: ₩10B
  (+) Price increase effect: +₩500M
  (+) Volume growth: +₩1.2B
  (-) FX impact: -₩300M
  (-) Increased discounts: -₩200M
  (=) Current-period revenue: ₩11.2B
```

Visualize each driver's contribution with a bridge chart.

## Scorecard Design

### Single-KPI Scorecard

```
┌──────────────────────┐
│  Revenue             │  ← metric name
│  ₩14.52B             │  ← current value (large font)
│  ▲ 12.3% vs. last mo.│  ← change (color-coded)
│  96.8% of target     │  ← attainment
│  ████████░░ 96.8%    │  ← progress bar
└──────────────────────┘
```

### Multi-KPI Comparison

| KPI | Actual | Target | Attainment | Trend |
|-----|--------|--------|-----------|-------|
| Revenue | ₩14.52B | ₩15B | 96.8% | ↗ |
| Operating margin | 12.3% | 15% | 82.0% | → |
| New customers | 1,234 | 1,000 | 123.4% | ↗ |
| NPS | 72 | 75 | 96.0% | ↘ |

## KPI Sets by Report Type

### Monthly Management Report

| Category | Core KPIs | Supporting KPIs |
|----------|----------|-----------------|
| Financial | Revenue, operating profit | Cost of sales ratio, EBITDA |
| Customer | New customers, churn | CAC, LTV, NPS |
| Operations | Productivity, quality | Utilization, defect rate |
| HR | Turnover, hiring | Training hours, satisfaction |

## Quality Checklist

| Item | Standard |
|------|---------|
| KPI definition | Meets all 6 SMART-R elements |
| Comparison basis | At least one of target/prior period/competitor |
| Direction of change | Immediately visible via arrows/color |
| Consistent units | Units match within the same chart |
| Data reference date | Date of latest data stated |
| Source | Source system for the data stated |
