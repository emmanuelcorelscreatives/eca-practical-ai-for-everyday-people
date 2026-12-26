# Lesson 23 — Copy-and-Paste Prompts Pack
**Meal Planning & Grocery Lists Built Around Your Budget and Pantry**

**Course:** Practical AI for Everyday People (2027 Edition) — Stage 6, Lesson 23  
**Instructor:** Emmanuel Corels (Emmanuel Corels Academy)  
**Practice file:** `sample_pantry_and_budget.csv`

Paste the matching rows from the practice CSV under each prompt. Ask AI to show every multiplication and every running total. Then check those totals yourself with the verified answer key.

---

## Step 1: Pantry-First Meal Plan Prompt

Use what is expiring or already on hand first, so the week starts with zero food waste.

```
You are a practical home meal planner. I will paste my pantry inventory and the foods that expire soon.

Household: 3 people (2 adults and 1 teenager).
Weekly grocery budget: $85.00.
Goal: plan 7 days of breakfast, lunch, and dinner.

Rules:
1. Use foods marked "USE FIRST" before suggesting anything new. Those are the items that expire soon.
2. Build meals around pantry staples already on hand (rice, beans, pasta, oats, oil, onions, tomato paste, flour, frozen mixed vegetables).
3. Do not tell me to buy anything that is already on hand.
4. Aim for zero food waste: every expiring item must appear in a meal within its use-by window.
5. Keep meals realistic for a busy household. Note which meal uses which expiring item.
6. Do not create the shopping list yet. First show the pantry-first meal ideas only.

Output:
- A short "use first" list with the use-by window for each expiring item.
- 7 days of meal ideas that consume those items and the pantry staples.
- A note of any expiring item you could not place, and why.

Here is my inventory:
[paste the Pantry On Hand and Use First (Expiring) rows]
```

---

## Step 2: Aisle-Grouped Grocery List & Budget Cap Prompt

Exact quantities, unit prices, a running total strictly under the budget, plus swap options if the list goes over.

```
Continue from the pantry-first meal plan. Now build the grocery list for anything we still need to buy.

Weekly budget cap: $85.00. The running total must stay strictly under $85.00.

Rules:
1. Do not include items already on hand, and do not rebuy the expiring foods we are using first.
2. Group the list by store aisle: Produce, Protein, Dairy, Bakery, Canned & Pantry, Frozen.
3. For every item, give the exact quantity, the unit price, and the line total (quantity × unit price).
4. Show a running total after every item, and an aisle subtotal after each aisle.
5. Show the final total and how many dollars remain under the $85.00 cap.
6. If the running total would go over $85.00, stop and offer cheaper swap options with the new line totals. Do not silently drop a meal.
7. Show your arithmetic. I will check every line.

Here are the sample store prices and the tempting add-ons:
[paste the Planned Buy rows, and the Tempting Add-On rows if you want AI to test them]
```

---

## Step 3: Batch-Prep & Leftover Reuse Schedule Prompt

Turn 3 core cooks into 7 days of varied meals.

```
Using the pantry-first plan and the grocery list that stayed under $85.00, build a batch-prep and leftover reuse schedule.

Rules:
1. Choose exactly 3 core cooks for the week.
2. Turn those 3 core cooks into 7 days of varied meals. Leftovers must be reused in a different form (bowls, wraps, soup, fried rice, lunch boxes), not served as the identical plate every day.
3. Schedule the expiring foods in the first cooks: chicken thighs and baby spinach within 2 days, ripe bananas and milk within 3 days, plain yogurt within 4 days.
4. For each day, list breakfast, lunch, and dinner, and name which core cook or leftover it comes from.
5. Include a short prep note: what to cook, what to portion, and what to freeze or refrigerate.
6. Confirm that the plan does not require any grocery item outside the under-budget list.

Output a 7-day table with columns: Day | Breakfast | Lunch | Dinner | Source (core cook or leftover).
```

---

## Guardrails to add to any of the three prompts
- Show every multiplication and every addition.
- If a price is missing, say so instead of inventing one.
- Flag allergies before suggesting a swap.
- Remind me that local store prices can differ from this sample file.
