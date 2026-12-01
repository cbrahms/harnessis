---
name: data-visualization-guide
description: "An info-architect extension skill providing a chart selection guide for data visualization, information hierarchy design principles, and a number-to-chart mapping matrix. Use when presenting data visually — 'chart selection,' 'data visualization,' 'graph types,' 'information design,' 'chart colors,' 'data storytelling,' and similar requests. Note: actual chart rendering and BI tool integration are outside this skill's scope."
---

# Data Visualization Guide — Chart Selection & Information Design Guide

The chart selection matrix, information hierarchy principles, and visualization best practices the info-architect agent applies when designing data visualizations.

## Target Agents

`info-architect` — applies this skill's chart selection logic and information design principles directly to data visualization.

## Chart Selection Matrix

### Chart Type by Purpose

| Purpose | Recommended Charts | Data Conditions | When to Avoid |
|---------|-------------------|-----------------|---------------|
| **Comparison** | Bar (vertical/horizontal) | 3–12 categories | Fewer than 2 categories |
| **Trend** | Line, area | Time series with 5+ points | Fewer than 3 data points |
| **Composition** | Pie, donut, treemap | Sums to 100%, 3–6 slices | 7+ slices → use bars |
| **Distribution** | Histogram, box plot | Continuous data | Categorical data |
| **Correlation** | Scatter, bubble | Relationship between two variables | Only one variable |
| **Flow** | Sankey, waterfall | Stage-by-stage change | Simple comparison |
| **Geographic** | Map, choropleth | Location-based data | Location-irrelevant data |
| **Ranking** | Horizontal bar, lollipop | Order matters | Order irrelevant |

### Selection by Number of Data Points

| Data Points | Recommended | Avoid |
|-------------|-------------|-------|
| 1 | Number highlight (Big Number) | Any chart |
| 2–3 | Comparison cards, donut | Line |
| 4–12 | Bar, line, pie (up to 6) | - |
| 13–50 | Line, heatmap | Pie |
| 50+ | Scatter, heatmap, small multiples | Bar, pie |

## Design Rules by Chart

### Bar Charts
- Y axis: always start at 0 (no truncation)
- Bar width: 1.5–2x the gap
- Sorting: by value or natural order (time, alphabet)
- Color: accent color on one highlighted bar only; the rest neutral
- Max 12 categories; beyond that, top N + "Other"

### Line Charts
- Lines: max 4–5 (beyond that, use small multiples)
- Line weight: 2–3px; emphasized line only 3–4px
- Data point markers: show if ≤10 points, hide otherwise
- Y-axis range: data min–max with 10% headroom

### Pie/Donut Charts
- Slices: 3–6 (7+ → switch to bar chart)
- Start angle: 12 o'clock
- Largest slice: clockwise from 12 o'clock
- Labels: on slices or with leader lines; absolute value + percentage
- Never use 3D effects

### Data Tables
- Numbers: right-aligned, thousands separators
- Text: left-aligned
- Headers: distinct background color, bold
- Rows: max 7 (beyond that, split or filter)
- Key cells: bold + color highlight

## Color Principles

### Sequential Data
Lightness variation of a single hue — low values (light) → high values (dark)

### Diverging Data
Two hues around a midpoint — negative (red) ← neutral (white) → positive (blue)

### Categorical Data
Mutually distinguishable colors — max 6, considering color-vision deficiency

### Color Accessibility
| Rule | Description |
|------|-------------|
| Never distinguish by color alone | Combine with patterns, labels, weights |
| Luminance contrast 4.5:1+ | WCAG AA standard |
| Avoid red–green combinations | Color-vision deficiency affects 8% of men |
| Pattern alternatives | Hatching, dashed lines, dot patterns |

## Information Hierarchy Design (LATCH)

| Principle | Sort Criterion | Example |
|-----------|----------------|---------|
| **L** Location | Position/region | Regional sales → map |
| **A** Alphabet | Alphabetical | Glossaries, name lists |
| **T** Time | Chronological | Roadmaps, timelines, trends |
| **C** Category | Type/class | By product, by department |
| **H** Hierarchy | Size/importance | Sales rankings, priorities |

## Data Storytelling Structure

### Three-Act Structure
1. **Set the context**: "Last quarter we..." (background data)
2. **Conflict/discovery**: "But then metric X..." (key insight)
3. **Resolution/proposal**: "Therefore we should..." (action items)

### Slide Sequence Patterns
| Pattern | Slide Flow |
|---------|-----------|
| **Zoom in** | Overview → segment → detail |
| **Zoom out** | Individual case → pattern → overall implication |
| **Contrast** | Situation A → situation B → highlight the difference |
| **Chronological** | Past → present → future forecast |
| **Problem–solution** | Problem data → cause analysis → solution data |

## Number Formatting Rules

| Data Type | Format | Example |
|-----------|--------|---------|
| Currency (KRW) | Thousands separators, 억/만 units | ₩1.25B, ₩34M |
| Percentages | One decimal place | 23.4% |
| Large numbers | K/M/B abbreviations | 1.2M, 350K |
| Change rates | +/- sign + color | +12.3% (green) |
| Dates | YYYY.MM or Q1'25 | 2025.03, Q1'25 |

## Visualization Anti-Patterns (always avoid)

| Anti-Pattern | Problem | Alternative |
|--------------|---------|-------------|
| 3D charts | Distortion, poor readability | 2D charts |
| Truncated Y axis | Exaggerates differences | Start at 0 |
| Dual Y axes | Confusion, misreading | Separate charts |
| Pie with 7+ slices | Unreadable | Horizontal bars |
| Spaghetti lines (5+) | Indistinguishable | Small multiples |
| Rainbow colors | Meaningless flashiness | Purpose-fit palette |
| Decorated charts (chartjunk) | Noise vs information | Minimal ink principle |
