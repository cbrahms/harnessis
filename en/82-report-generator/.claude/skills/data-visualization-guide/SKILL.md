---
name: data-visualization-guide
description: "Data visualization guide. Visualization principles and a chart selection framework that the visualizer agent references when designing charts and graphs. Use for requests such as 'chart selection' or 'visualization guide'. Note: operating actual BI tools and building dashboards are out of scope."
---

# Data Visualization Guide — Data Visualization Guide

Visualization principles and patterns that raise the quality of the visualizer agent's chart designs.

## Chart Selection Framework

### Charts by Data Purpose

| Purpose | Recommended Charts | Data Conditions |
|---------|-------------------|-----------------|
| Comparison (across items) | Bar chart, heatmap | 2–15 categories |
| Comparison (over time) | Line, area chart | Time axis required |
| Composition/proportion | Donut, stacked bar, treemap | Sums to 100% |
| Distribution | Histogram, box plot, scatter plot | Continuous values |
| Relationship | Scatter plot, bubble chart, heatmap | 2–3 variables |
| Flow/process | Sankey, waterfall | Values per stage |
| Geography | Choropleth, bubble map | Location data |

### Chart Selection Decision Tree

```
Q1: How many data variables are there?
├── 1 → Checking distribution? → Histogram/box plot
├── 2 → Time axis?   → Line/area
│       Categorical? → Bar chart
│       Continuous?  → Scatter plot
└── 3+ → Bubble chart/heatmap/parallel coordinates
```

## Mermaid-Based Chart Spec Patterns

### Bar Chart

```mermaid
xychart-beta
    title "Monthly Revenue Trend"
    x-axis ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
    y-axis "Revenue (₩100M)" 0 --> 50
    bar [15, 22, 28, 35, 30, 45]
```

### Pie/Donut Chart Spec Template

```mermaid
pie title Budget Allocation by Department
    "Engineering" : 40
    "Marketing" : 25
    "Operations" : 20
    "HR" : 15
```

## Visualization Principles

### Applying Edward Tufte's Principles

| Principle | Description | How to Apply |
|-----------|-------------|--------------|
| Data-ink ratio | Remove unnecessary decoration | No 3D effects or background patterns |
| Small multiples | Repeat the same chart by condition | Separate panels by department/period |
| Lie factor | No axis manipulation | Y-axis must start at 0 (bar charts) |
| Data density | Maximize information per space | Minimize whitespace, consolidate legends |

### Color Rules

| Use | Rule |
|-----|------|
| Ordinal data | Lightness steps within one hue (e.g., light blue → dark blue) |
| Categorical data | At most 7 distinguishable colors |
| Emphasis | Color only the key data; gray for the rest |
| Positive/negative | Blue = positive, red = negative (cultural convention) |
| Accessibility | Account for color vision deficiency; pair with patterns/shapes |

## Table Design Standards

### Comparison Table

| Item | Q1 | Q2 | Q3 | Q4 | YoY Change |
|------|-----|-----|-----|-----|-----------|
| Revenue | 120 | 135 | 142 | 155 | +15.2% |
| Operating profit | 18 | 22 | 25 | 28 | +22.1% |

**Rules**:
- Right-align numbers, left-align text
- Color-code rates of change (increase = green, decrease = red)
- Insert thousands separators
- State units once in the header

## Visualization Sets by Report Type

### Monthly Performance Report

```
Required chart set:
1. Revenue trend — line (target vs. actual, same period last year)
2. Revenue by segment — stacked bar
3. KPI attainment — bullet chart or gauge
4. Cost structure — donut chart
5. Key metrics — scorecard (number + month-over-month change)
```

### Market Analysis Report

```
Required chart set:
1. Market size trend — area chart (with CAGR)
2. Competitor share — stacked area or donut
3. Price comparison — horizontal bar (by competitor)
4. SWOT — 2x2 matrix table
5. Positioning map — scatter plot (2 axes: price vs. quality)
```

## Quality Checklist

| Item | Standard |
|------|---------|
| Title | Meaningful title on every chart |
| Axis labels | Include units |
| Source | Data source stated |
| Legend | Required with 3+ series |
| Value labels | Shown directly on key data points |
| Accessibility | Distinguishable even in black-and-white print |
