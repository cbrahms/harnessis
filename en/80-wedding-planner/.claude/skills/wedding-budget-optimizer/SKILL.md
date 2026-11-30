---
name: wedding-budget-optimizer
description: "Budget management tool that optimizes per-item allocation of the wedding budget and cost-saving strategies. The 'budget-controller' and 'wedding-reviewer' agents must use this skill's budget allocation formulas, cost benchmarks, and saving strategies when allocating the budget and verifying costs. Use for 'wedding budget allocation', 'cost savings', 'budget simulation', etc. Note: vendor comparison and timeline design are outside this skill's scope."
---

# Wedding Budget Optimizer — Wedding Budget Optimizer

Provides per-item allocation ratios, cost benchmarks, and saving strategies for the wedding budget.

## Wedding Cost Structure (Korea 2024–2025)

### Overall Average Costs

```
Average Korean wedding cost (2024):
  Total: about ₩250M–350M (both families combined)

Breakdown:
  Housing (jeonse lease/purchase): ₩150M–250M (50–70%)
  Ceremony & party: ₩20M–50M (10–15%)
  Yemul & yedan: ₩10M–30M (5–10%)
  Household goods (honsu): ₩10M–20M (3–7%)
  Honeymoon: ₩2M–6M (2–3%)
```

### Ceremony Cost Breakdown (based on a ₩30M ceremony)

| Item | Share | Amount | Notes |
|------|-------|--------|-------|
| Catering (meals) | 40–50% | ₩12M–15M | 200 guests × ₩60K–75K |
| Studio-dress-makeup | 15–25% | ₩4.5M–7.5M | Studio + dress + makeup |
| Venue | 5–10% | ₩1.5M–3M | Rental fee (if catering is separate) |
| Invitations | 2–3% | ₩600K–900K | For 250 |
| MC & singer | 1–3% | ₩300K–900K | |
| Flowers & decor | 3–5% | ₩900K–1.5M | Bouquet, venue flowers |
| Thank-you gifts | 2–3% | ₩600K–900K | For guests |
| Pyebaek | 1–2% | ₩300K–600K | Pyebaek food, costume rental |
| Contingency | 5–10% | ₩1.5M–3M | Emergency fund |

## Budget Allocation Formulas

### Catering Cost from Guest Count

```
Total catering = expected guests × per-person catering × (1 + VAT rate)

Adjustment factors:
  Invite 200 → expected attendance: 160–180 (80–90%)
  Invite 300 → expected attendance: 230–260 (77–87%)

Safety margin: guaranteed minimum = expected attendance × 0.9 (err on the low side)
```

### Cash Gift Forecast

```
Expected cash gifts = Σ(guests per relationship × expected amount)

Average cash gift by relationship (2024):
  Relatives: ₩100K–300K
  Coworkers: ₩50K–100K
  Friends: ₩50K–70K
  Acquaintances: ₩30K–50K

Cash gift coverage = cash gifts / total catering
  Typical: 60–80%
  With many guests: 80–100% (can offset catering)
```

## Top 10 Cost-Saving Strategies

### Big Savings (₩1M+)

```
1. Off-season or weekend-morning ceremony (10–15% catering discount + lower rental)
   Savings: ₩1.5M–3M

2. Book studio-dress-makeup separately (compare value vs. packages)
   Savings: ₩1M–2M (situation-dependent)

3. Optimize guest count (cut unnecessary invitations)
   Savings: 50 fewer invitations × ₩70K = ₩3.5M

4. Add self-wedding elements (partial DIY)
   - Invitations: mobile invitations (80–90% savings)
   - Thank-you gifts: buy directly (50% savings)
   - Video: filmed by a friend (₩1M savings)
```

### Medium Savings (₩300K–1M)

```
5. Wedding fair contract discounts (10–20% special pricing)
   Savings: ₩500K–1M

6. Referral discounts (through friends who are already married)
   Savings: ₩300K–500K

7. Use seasonal flowers (instead of imported)
   Savings: ₩300K–500K

8. Buy thank-you gifts directly online
   Savings: ₩200K–400K
```

### Small Savings (₩300K or less)

```
9. Mobile invitations (replacing paper)
   Savings: ₩200K–300K

10. Prepare pyebaek food yourselves (with family help)
    Savings: ₩150K–250K
```

## Scenarios by Budget Level

### Frugal (₩20M)

```
Catering: 150 × ₩60K = ₩9M
Studio-dress-makeup: ₩1.5M (mid-to-low-priced package)
Venue: ₩1M (standard wedding hall, off-season)
Invitations: ₩100K (mobile)
Flowers & decor: ₩500K
Other: ₩1.5M
Contingency: ₩1.4M
→ Cash gifts can offset much of the catering
```

### Standard (₩35M)

```
Catering: 200 × ₩80K = ₩16M
Studio-dress-makeup: ₩4M (mid-tier package)
Venue: ₩2M
Invitations: ₩500K (print + mobile)
Flowers & decor: ₩1M
MC & singer: ₩500K
Thank-you gifts: ₩500K
Pyebaek: ₩400K
Video: ₩800K
Contingency: ₩3.3M
```

### Premium (₩50M)

```
Catering: 250 × ₩120K = ₩30M (hotel)
Studio-dress-makeup: ₩7M (premium)
Venue: ₩3M (hotel rental)
Invitations: ₩800K
Flowers & decor: ₩2M
MC: ₩800K
Thank-you gifts: ₩800K
Video (director): ₩1.5M
Other: ₩2M
Contingency: ₩2.1M
```

## Budget Tracking Sheet

```markdown
## Wedding Budget Tracker

**Total budget**: ₩X | **Spent**: ₩X | **Remaining**: ₩X | **Progress**: X%

| Item | Budget | Deposit | Balance | Total Spent | Status |
|------|--------|---------|---------|-------------|--------|
| Venue | ₩X | ₩X | ₩X | ₩X | ✅ Signed |
| Studio-dress-makeup | ₩X | - | - | - | 🔍 Comparing |
| Honeymoon | ₩X | - | - | - | ⏳ Not started |

### Payment Schedule
| Date | Vendor | Amount | Type | Memo |
|------|--------|--------|------|------|
| D-180 | Venue | ₩X | Deposit | |
| D-30 | Venue | ₩X | Balance | After guest count is final |
```

## Notes

- Based on the Korean wedding market 2024–2025
- Detailed cost data: see `references/wedding-cost-data.md`
