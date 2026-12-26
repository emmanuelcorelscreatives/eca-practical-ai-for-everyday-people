# Lesson 23 — Verified Answer Key

**Course:** Practical AI for Everyday People (2027 Edition) — Stage 6, Lesson 23  
**Instructor:** Emmanuel Corels (Emmanuel Corels Academy)  
**Practice file:** `sample_pantry_and_budget.csv`  
**Household:** 3 people (2 adults and 1 teenager)  
**Weekly grocery budget:** **$85.00**

Every line total below was recomputed in Python from quantity × unit price, with half-up rounding to the cent. Use this key to check AI's arithmetic.

## 1. Already on hand (not purchased this week)

### Pantry staples — replacement value if you bought them again

| Item | Quantity | Unit price | Line total |
|---|---|---:|---:|
| Long grain rice | 2 kg | $3.40/kg | $6.80 |
| Dried black beans | 0.9 kg | $2.80/kg | $2.52 |
| Spaghetti | 500 g | $1.49 | $1.49 |
| Vegetable oil | 1 L | $3.29 | $3.29 |
| Rolled oats | 800 g | $2.49 | $2.49 |
| Tomato paste | 2 cans | $0.89 | $1.78 |
| Onions | 4 | $0.60 | $2.40 |
| All-purpose flour | 1 kg | $1.29 | $1.29 |
| Frozen mixed vegetables | 500 g | $1.79 | $1.79 |
| Salt and everyday spices | 1 set | — | $0.00 |

**Pantry staples replacement value:** 6.80 + 2.52 + 1.49 + 3.29 + 2.49 + 1.78 + 2.40 + 1.29 + 1.79 = **$23.85**

### Use first (expiring) — replacement value

| Item | Quantity | Unit price | Line total | Use by |
|---|---|---:|---:|---|
| Baby spinach | 200 g | $2.49 | $2.49 | within 2 days |
| Ripe bananas | 5 | $0.28 | $1.40 | within 3 days |
| Plain yogurt | 500 g | $2.19 | $2.19 | within 4 days |
| Chicken thighs | 1.2 kg | $4.49/kg | $5.39 | within 2 days |
| Whole milk | 1 L | $1.39 | $1.39 | within 3 days |

**Expiring food replacement value:** 2.49 + 1.40 + 2.19 + 5.39 + 1.39 = **$12.86**

**Already on hand, combined replacement value:** 23.85 + 12.86 = **$36.71**

## 2. Planned aisle-grouped grocery list

### Produce — subtotal $18.99

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Carrots | 1 kg | $1.49 | $1.49 | $1.49 |
| Sweet potatoes | 1.5 kg | $1.79/kg | $2.69 | $4.18 |
| Green cabbage | 1 head | $1.29 | $1.29 | $5.47 |
| Tomatoes | 1 kg | $2.49 | $2.49 | $7.96 |
| Bell peppers | 3 | $0.89 | $2.67 | $10.63 |
| Garlic | 1 bulb | $0.69 | $0.69 | $11.32 |
| Lemons | 3 | $0.50 | $1.50 | $12.82 |
| Apples | 1.5 kg | $2.99/kg | $4.49 | $17.31 |
| Bananas for later in the week | 6 | $0.28 | $1.68 | $18.99 |

1.79 × 1.5 = 2.685 → **$2.69**. 2.99 × 1.5 = 4.485 → **$4.49**. 0.89 × 3 = **$2.67**. 0.28 × 6 = **$1.68**.

### Protein — subtotal $18.83

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Eggs | 18-count | $4.99 | $4.99 | $23.98 |
| Canned tuna | 4 cans | $1.29 | $5.16 | $29.14 |
| Dry lentils | 500 g | $2.19 | $2.19 | $31.33 |
| Chicken breast | 1 kg | $6.49 | $6.49 | $37.82 |

### Dairy — subtotal $9.07

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Cheddar cheese | 200 g | $2.79 | $2.79 | $40.61 |
| Whole milk top-up | 2 L | $2.29 | $2.29 | $42.90 |
| Plain yogurt top-up | 1 kg | $3.99 | $3.99 | $46.89 |

### Bakery — subtotal $4.78

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Whole wheat bread | 1 loaf | $2.49 | $2.49 | $49.38 |
| Flour tortillas | 10-pack | $2.29 | $2.29 | $51.67 |

### Canned & Pantry — subtotal $5.67

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Canned tomatoes | 2 cans | $1.09 | $2.18 | $53.85 |
| Peanut butter | 500 g | $3.49 | $3.49 | $57.34 |

### Frozen — subtotal $4.88

| Item | Quantity | Unit price | Line total | Running total |
|---|---|---:|---:|---:|
| Frozen green peas | 500 g | $1.59 | $1.59 | $58.93 |
| Frozen berries | 400 g | $3.29 | $3.29 | $62.22 |

**Aisle check:** 18.99 + 18.83 + 9.07 + 4.78 + 5.67 + 4.88 = **$62.22**

**Planned grocery total: $62.22**  
**Remaining under the $85.00 cap:** 85.00 − 62.22 = **$22.78**

The later-week bananas are not a duplicate of the ripe bananas. The ripe bananas are used in the first 3 days; the 6 fresh bananas cover the rest of the week.

## 3. Unplanned shopping comparison

| Item | Line total | Why it is unplanned |
|---|---:|---|
| Long grain rice, 2 kg | $6.80 | Duplicate of rice already on hand |
| Vegetable oil, 1 L | $3.29 | Duplicate of oil already on hand |
| Spaghetti | $1.49 | Duplicate of pasta already on hand |
| Onions, 4 | $2.40 | Duplicate of onions already on hand |
| Brand cereal | $5.99 | Oats already on hand |
| Potato chips | $3.99 | Impulse snack |
| Soda, 6-pack | $4.49 | Impulse drink |
| Salad kit | $4.99 | Overlaps spinach already in the fridge |
| Chicken breast, 1.5 kg at $7.99/kg | $11.99 | Larger and dearer than the planned 1 kg |
| Bottled water | $3.49 | Not needed for the meal plan |
| Cookies | $3.79 | Impulse snack |
| Sliced cheese | $4.29 | Overlaps planned cheddar |
| Yogurt cups, 8-pack | $5.49 | Duplicate of yogurt already expiring |
| Bananas, 5 | $1.40 | Duplicate of ripe bananas on the counter |
| Baby spinach, 200 g | $2.49 | Duplicate of spinach that expires in 2 days |
| Chicken thighs, 1.2 kg | $5.39 | Duplicate of thighs that must be used in 2 days |
| Frozen pizza | $6.49 | Convenience add-on |
| Ice cream | $5.29 | Impulse treat |
| Granola bars | $4.79 | Impulse snack |
| Deli sandwich platter | $8.99 | Convenience lunch |
| Sparkling juice | $3.99 | Impulse drink |

**Unplanned basket total: $101.32**  
**Over the $85.00 budget:** 101.32 − 85.00 = **$16.32**  
**Savings of the planned list versus unplanned shopping:** 101.32 − 62.22 = **$39.10**

## 4. Pause & Predict — three hidden traps

| Trap | Line total | What goes wrong |
|---|---:|---|
| Family-pack chicken breast, 2.5 kg at $5.49/kg | $13.73 | Cheaper per kg than $6.49, but costs $7.24 more than the planned 1 kg (13.73 − 6.49) and the extra 1.5 kg may spoil |
| Pre-washed salad kit | $4.99 | Waste trap: baby spinach already expires in 2 days |
| Flavored yogurt cups, 8-pack | $5.49 | Waste and nutrition trap: plain yogurt already expires in 4 days, and the cups are sweetened |

**Trap add-ons together:** 13.73 + 4.99 + 5.49 = **$24.21**  
**Planned list plus the three traps:** 62.22 + 24.21 = **$86.43**  
**Over budget:** 86.43 − 85.00 = **$1.43**

Swap back to the planned 1 kg chicken breast, skip the salad kit, and use the plain yogurt already in the fridge. The list returns to **$62.22**.

## 5. Batch-prep: 3 core cooks into 7 days

| Core cook | When | What it uses first |
|---|---|---|
| Cook A — Chicken thigh and spinach rice | Sunday | Chicken thighs, baby spinach, rice, onions |
| Cook B — Lentil and tomato stew with cabbage | Tuesday | Dry lentils, canned tomatoes, cabbage, carrots, tomato paste |
| Cook C — Chicken breast, pepper, and sweet potato tray | Thursday | Chicken breast, bell peppers, sweet potatoes |

| Day | Breakfast | Lunch | Dinner | Source |
|---|---|---|---|---|
| Sunday | Banana oat porridge (ripe bananas, oats, milk) | Chicken thigh and spinach rice bowls | Same cook, family dinner portion | Cook A |
| Monday | Yogurt with ripe banana | Leftover chicken thigh rice bowls | Spaghetti with tomato paste and frozen mixed vegetables | Cook A leftover |
| Tuesday | Eggs and whole wheat toast | Tuna and cabbage wrap | Lentil and tomato stew with cabbage | Cook B |
| Wednesday | Peanut butter toast and apple | Leftover lentil stew over rice | Bean and rice skillet with peppers | Cook B leftover |
| Thursday | Yogurt and frozen berries | Egg fried rice with peas | Chicken breast, pepper, and sweet potato tray | Cook C |
| Friday | Oat porridge and apple | Chicken breast tortilla wraps with cheddar | Leftover tray vegetables with lentils | Cook C leftover |
| Saturday | Banana oat pancakes (later-week bananas) | Tuna pasta salad | Black bean and sweet potato tacos | Pantry staples + planned buys |

## 6. Quick totals to remember

- Weekly budget: **$85.00**
- Planned list: **$62.22**
- Left under budget: **$22.78**
- Unplanned basket: **$101.32** (**$16.32** over budget)
- Saved versus unplanned shopping: **$39.10**
- Three tempting add-ons: **$24.21**, which would push the planned list to **$86.43**
