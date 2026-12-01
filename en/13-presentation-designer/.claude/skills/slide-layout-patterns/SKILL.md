---
name: slide-layout-patterns
description: "A presentation slide layout pattern library. A visual-designer extension skill providing optimal layouts for 20 slide types (title/content/data/comparison/timeline and more), whitespace/grid rules, and color/typography systems. Use during slide visual design — 'slide layouts,' 'slide patterns,' 'design system,' 'grid,' 'typography,' 'color palette,' and similar requests. Note: generating actual PPT/Keynote files or animations is outside this skill's scope."
---

# Slide Layout Patterns — Slide Layout Pattern Library

The layout patterns, grid system, and design token reference the visual-designer agent applies when building slide decks.

## Target Agents

`visual-designer` — applies this skill's layout patterns and design tokens directly to slide design.

## Grid System

### Base Grid (16:9 = 1920x1080px)
- **Margins**: 80px on all sides
- **Columns**: 12 (127px each, 20px gutters)
- **Rows**: 6 (153px each, 20px gutters)
- **Safe Zone**: 120px inset (prevents projector cropping)

### Content Area Allocation
| Element | Position | Height |
|---------|----------|--------|
| Title area | Top 80–230px | 150px |
| Content area | Middle 250–880px | 630px |
| Bottom bar | Bottom 900–1000px | 100px (page number, logo) |

## The 20 Slide Layout Patterns

### 1. Title Slide
- Center-aligned, title 56–72px, subtitle 24–32px
- Background: solid/gradient/full-bleed image + overlay
- Logo: bottom-left or bottom-right

### 2. Section Divider
- Section name centered 48–56px, section number top-left as a 120px numeral
- Background: brand accent color or image

### 3. Text Only (Big Idea)
- One sentence centered, 36–48px
- Maximize whitespace; impact through font weight
- 20 words maximum

### 4. Text + Image (split)
- 6 columns text left + 6 columns image right (or reversed)
- Image: full height, flush to the corner
- Text: vertically centered

### 5. Bullet List
- Title + 3–5 bullets (never more than 7)
- Each bullet: icon (24px) + heading (20px bold) + description (16px regular)
- Line height: 1.6–1.8

### 6. Number Highlight (Key Metric)
- 1–3 key numbers in large type (80–120px)
- Units/context in small type (18px) below
- Emphasized with a background color

### 7. Two-Way Comparison
- Split left/right or top/bottom, symmetric identical structure
- vs icon or divider in the center
- Suited to before/after and competitor comparisons

### 8. Three-Column Cards
- 3 equal cards (4 columns each)
- Card: icon/image on top + title + description
- Suited to feature intros and team introductions

### 9. Timeline (horizontal)
- Horizontal line + 3–6 nodes
- Node: date/stage + description
- Time flows left → right

### 10. Process Flow
- 3–5 steps connected by arrows
- Each step: number + icon + title
- Linear or circular structure

### 11. Matrix (2x2)
- Four quadrants, X/Y axis labels
- Items placed per quadrant
- Positioning maps, priority matrices

### 12. Full-Bleed Image + Text Overlay
- Image at 100%, translucent overlay (40–60% opacity)
- Text: bottom-left or centered, white

### 13. Quote/Testimonial
- Large quotation mark icon (60px)
- Quote 28–36px italic
- Attribution: name, title, company (16px)

### 14. Data Table
- Max 5 columns x 7 rows
- Header row with background emphasis
- Cell padding 12px, left-aligned (numbers right-aligned)

### 15. Agenda/Contents
- Number + section name, current section highlighted
- Vertical list on the left or a centered grid

### 16. Icon Grid
- 4–9 icon+label grid (2x2, 3x3)
- Unified icon size (48–64px)
- Feature overviews, service lineups

### 17. Pyramid/Hierarchy
- 3–5 level pyramid shape
- Top: narrow core → bottom: broad base
- Strategy hierarchies, frameworks

### 18. Closing/CTA
- Core message centered
- Contact/URL/QR code at the bottom
- Thank you + next steps

### 19. App UI/Mockup Showcase
- Device mockup centered (phone/tablet/laptop)
- Feature callout arrows on both sides

### 20. Roadmap
- Horizontal or diagonal timeline
- Past (gray) → present (accent color) → future (dashed)
- Quarterly milestones marked

## Design Token System

### Typography Scale
| Role | Size | Weight | Line Height |
|------|------|--------|-------------|
| Slide title | 36–44px | Bold | 1.2 |
| Section heading | 28–32px | SemiBold | 1.3 |
| Body | 18–22px | Regular | 1.6 |
| Caption/note | 14–16px | Light | 1.4 |
| Data numerals | 72–120px | Bold | 1.0 |

### Font Recommendations
| Use | Korean | Latin |
|-----|--------|-------|
| Titles | Pretendard Bold | Inter Bold |
| Body | Pretendard Regular | Inter Regular |
| Data | Pretendard Bold | DM Sans Bold |
| Code | D2Coding | JetBrains Mono |

### Color System
| Role | Token | Example |
|------|-------|---------|
| Primary | Brand main color | Main emphasis, CTAs |
| Secondary | Supporting color | Section dividers, icons |
| Neutral-900 | Near black | Title text |
| Neutral-600 | Mid gray | Body text |
| Neutral-200 | Light gray | Backgrounds, dividers |
| Success | Green family | Positive data |
| Warning | Orange family | Caution data |
| Danger | Red family | Negative data |

### Slide Density Rules
| Rule | Standard |
|------|----------|
| Text | Max 40 words per slide (6 lines) |
| Bullets | Max 5, one concept per line |
| Colors | Max 3 per slide (primary + neutral + accent) |
| Font size | Min 16px (back-row readability) |
| Whitespace | 60% content area, 40% whitespace |
