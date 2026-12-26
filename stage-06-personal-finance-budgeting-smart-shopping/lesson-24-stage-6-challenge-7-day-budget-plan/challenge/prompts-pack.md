# Lesson 24 Prompts Pack — Stage 6 Capstone Challenge
**Course:** Practical AI for Everyday People (2027 Edition) | **Instructor:** Emmanuel Corels

> **Privacy Rule (Lesson 21):** Never upload account numbers, card digits, or real household names. Use redacted CSV rows only.

## Prompt 1 — Budget & Leak Audit (Lessons 21 + 22)
```text
Act as a careful household budget assistant. I am pasting redacted monthly food spending and recurring bill rows from stage6_capstone_household.csv.
1. Sum the 4-week food spending and compute the weekly average.
2. Calculate the monthly and annual savings from the 3 recurring bill/subscription fixes.
3. Show how much monthly and annual cash is freed if we set a strict $90.00/week ($360.00/month) grocery cap.
Show every addition step explicitly so I can verify the math.
```

## Prompt 2 — Pantry-First 7-Day Meal Plan (3 Core Batch Cooks)
```text
Using the pantry_on_hand rows from stage6_capstone_household.csv, build a 7-day meal plan for 3 people:
- Schedule items expiring in 2-4 days FIRST (chicken drumsticks, kale, ripe plantains, Greek yogurt).
- Design exactly 3 core batch cooks (Sunday, Tuesday, Thursday) that repurpose leftovers into varied lunches and dinners across all 7 days.
- Keep breakfasts fast using oats, yogurt, berries, eggs, apples, and peanut butter.
```

## Prompt 3 — Aisle-Grouped Shopping List Strictly Under $90.00
```text
Using the planned_buy rows from stage6_capstone_household.csv, group all 18 items by supermarket aisle (Produce, Protein, Dairy, Bakery, Canned & Pantry, Frozen).
For each item show quantity, unit price, and line total.
Show every aisle subtotal, the grand total, the remaining buffer under our $90.00 weekly cap, and the weekly savings compared to our old $162.50/week food spend.
```

## Prompt 4 — Trap & Waste Audit (Pause & Predict Check)
```text
Review the tempting_addon_trap rows against our pantry_on_hand list, expiry dates, and $90.00 cap.
Flag every duplicate staple, fake bulk spoilage risk, or forgotten recurring charge.
Calculate the exact dollar amount saved by rejecting those traps and show what the total would have been if we had missed them.
```
