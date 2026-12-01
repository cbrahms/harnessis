---
name: techstack-decision-matrix
description: "Decision matrix for systematically comparing and selecting a side project's tech stack. The 'techstack-analyst' agent must use this skill's evaluation criteria, cost calculations, and stack combination patterns when comparing and recommending tech stacks. Use for 'tech stack comparison', 'infrastructure cost calculation', 'stack selection', etc. Note: market analysis and MVP design are outside this skill's scope."
---

# TechStack Decision Matrix — Tech Stack Decision Matrix

Tech stack comparisons, cost estimates, and recommended combinations optimized for side projects.

## Evaluation Framework (5 Axes)

```
1. Learning Curve: Time needed to learn something new
2. Development Speed: Time to reach an MVP
3. Operating Cost: Monthly infrastructure cost
4. Scalability: Ease of handling user growth
5. Ecosystem: Libraries, community, job market
```

## Frontend Comparison

| Framework | Learning | Speed | Ecosystem | Best For | Notes |
|-----------|----------|-------|-----------|----------|-------|
| Next.js | 3/5 | 5/5 | 5/5 | Web apps, SaaS | SSR + API integrated |
| React (Vite) | 3/5 | 4/5 | 5/5 | SPAs, dashboards | Most flexible |
| Vue.js | 4/5 | 4/5 | 4/5 | Small-to-medium projects | Easy to learn |
| Svelte | 4/5 | 4/5 | 3/5 | Performance-focused | Smallest bundles |
| Astro | 4/5 | 5/5 | 3/5 | Content/blogs | Static sites |
| Flutter Web | 3/5 | 3/5 | 3/5 | Cross-platform | Doubles as mobile |

## Backend Comparison

| Framework | Learning | Speed | Performance | Best For | Notes |
|-----------|----------|-------|-------------|----------|-------|
| Next.js API | 4/5 | 5/5 | 3/5 | Full-stack, BFF | Integrated with frontend |
| FastAPI (Python) | 4/5 | 4/5 | 4/5 | APIs, AI/ML | Type hints |
| Express (Node) | 4/5 | 4/5 | 3/5 | General-purpose APIs | Flexible |
| Django | 3/5 | 4/5 | 4/5 | When an admin is needed | Batteries included |
| Spring Boot | 2/5 | 3/5 | 5/5 | Large-scale systems | Beware of over-investment |
| Go (Fiber) | 3/5 | 3/5 | 5/5 | High-performance APIs | Strong concurrency |

## Database Comparison

| DB | Type | Free Tier | Best For | Notes |
|----|------|-----------|----------|-------|
| Supabase (PostgreSQL) | SQL | 500MB, 50K MAU | CRUD apps, auth included | Firebase alternative |
| PlanetScale (MySQL) | SQL | 1GB, 1B reads | When scalability is needed | Branching feature |
| Firebase Firestore | NoSQL | 1GB, 50K reads/day | Real-time, mobile | Google ecosystem |
| MongoDB Atlas | NoSQL | 512MB | Flexible schemas | JSON-native |
| Turso (SQLite) | SQL | 9GB, 500 DBs | Edge, quick start | Serverless |
| Neon (PostgreSQL) | SQL | 3GB | Pairs well with Next.js | Serverless Postgres |

## Infrastructure & Deployment Cost Comparison

### Free-Tier Stack

```
$0/month stack:
  Hosting: Vercel Free (100GB bandwidth)
  DB: Supabase Free (500MB)
  Auth: Supabase Auth (50K MAU)
  Storage: Supabase Storage (1GB)
  Domain: Subdomain (*.vercel.app)
  Email: Resend Free (100/day)

Best for: MVP validation, up to ~100 early users
```

### Low-Cost Stack ($10-30/month)

```
Hosting: Vercel Pro ($20/month) or Railway ($5+)
DB: Supabase Pro ($25/month) or PlanetScale Scaler ($29/month)
Domain: $12-15/year
Email: Resend ($20/month)
Monitoring: Sentry Free

Total: $25-50/month (about ₩30K–70K)
Best for: 100–1,000 paying users
```

### Stack ROI Calculation

```
Break-even = monthly operating cost / (ARPU × paid conversion rate × MAU)

Example:
  Monthly operating cost: ₩50K
  Subscription: ₩9,900/month
  Paid conversion: 3%
  Required MAU: ₩50K / (₩9,900 × 0.03) = 168

168 active users are needed
```

## Recommended Stack Combinations

### Web SaaS (solo developer)

```
✅ Recommended: Next.js + Supabase + Vercel + Tailwind CSS
  - Full-stack integration
  - Start free → scale on paid tiers
  - Auth, DB, and storage all-in-one
  - Moderate learning curve, top productivity
```

### Mobile App

```
✅ Recommended: Flutter + Firebase + Google Play/App Store
  - iOS + Android at once
  - Real-time DB and push notifications built in
  - Start free → scale on paid tiers

Alternative: React Native + Expo + Supabase
```

### AI/ML Product

```
✅ Recommended: Next.js + FastAPI + OpenAI API + Vercel + Railway
  - Frontend: Next.js (Vercel)
  - AI backend: FastAPI (Railway)
  - LLM: OpenAI/Anthropic API
  - DB: Supabase (vector search via pgvector)
```

### Content/Blog

```
✅ Recommended: Astro + Markdown + Vercel + free CMS
  - Static generation at build time (fast, low cost)
  - Built-in SEO optimization
  - Can run at $0/month
```

## Decision Matrix Output Format

```markdown
## Tech Stack Comparison Matrix

| Criterion (weight) | Option A | Option B | Option C |
|-------------------|----------|----------|----------|
| Learning curve (20%) | 4/5 | 3/5 | 5/5 |
| Development speed (30%) | 5/5 | 4/5 | 3/5 |
| Operating cost (20%) | 5/5 | 3/5 | 4/5 |
| Scalability (15%) | 4/5 | 5/5 | 3/5 |
| Ecosystem (15%) | 5/5 | 5/5 | 3/5 |
| **Weighted total** | **4.6** | **3.9** | **3.7** |
| **Recommendation** | ✅ 1st | 2nd | 3rd |
```

## Notes

- Based on the 2024–2025 market; prices and free tiers may change
- Detailed stack guide: see `references/techstack-details.md`
