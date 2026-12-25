# Lesson 21: Safe Monthly Spending Breakdown — Copy-and-Paste Prompts Pack

**Course:** Practical AI for Everyday People (2027 Edition) — Stage 6, Lesson 21
**Instructor:** Emmanuel Corels (Emmanuel Corels Academy)

> **Golden Privacy Rule:** NEVER paste raw bank statements with account numbers, card digits, full names, routing numbers, or home addresses into any AI chat. Always strip your CSV down to **3 safe columns only (`Date, Merchant, Amount`)** and turn on **Temporary Chat** (or disable chat-history training) first.

---

## Step 1 — Pre-Upload 3-Column Privacy Verification (2-Minute Check)

Before uploading or pasting, open your exported CSV in Excel, Google Sheets, or LibreOffice Calc and delete every column except:
- `Date`
- `Merchant`
- `Amount`

Then check the merchant text for any personal names, account numbers, or addresses. Use `privacy-scrub-checklist.md` to confirm zero PII remains.

---

## Step 2 — 6-Bucket Category Classifier + `[NEEDS REVIEW]` Rule

```text
Role: You are a calm, practical personal-finance organizer helping an everyday beginner understand one month of spending.

Context: Below is a redacted 3-column CSV (Date, Merchant, Amount) containing 36 anonymized sample transactions.

Task:
1. Sort every single row into ONE of these 6 plain-English buckets:
   - Fixed Essentials (rent, utilities, internet, phone, insurance)
   - Groceries (supermarkets, produce, grocery stores)
   - Dining & Coffee (cafes, restaurants, takeout, coffee shops)
   - Subscriptions (recurring monthly streaming, apps, gym, memberships)
   - Transport (transit pass, gas, parking, rideshare)
   - Discretionary (entertainment, books, non-essential clear purchases)
2. STRICT AMBIGUITY RULE: If a merchant could belong to multiple categories (such as Amazon, Target, Walmart, Venmo, Cash App, or generic POS codes), DO NOT GUESS. Tag that row as [NEEDS REVIEW] and list it separately so I can label it myself in 30 seconds.
3. Return a clean Markdown table with columns: Date | Merchant | Amount | Category | Flag.
4. Do NOT invent or skip any rows. Confirm the exact row count at the bottom.

Data:
[PASTE YOUR 3-COLUMN REDACTED CSV HERE]
```

---

## Step 3 — Hidden Budget Leak & Trap Audit

```text
Role: You are a sharp, friendly spending auditor reviewing my categorized 3-column monthly transactions.

Task: Scan the categorized table above and flag ONLY real patterns using these exact tags:
1. [DUPLICATE SUB] — Any recurring subscription that appears twice or looks like overlapping plans (calculate both the monthly and annual cost).
2. [NEEDS REVIEW] — Group all ambiguous merchants (Amazon, Target, Venmo, etc.) into one clear list and note how much hidden spending is sitting inside that catch-all lump.
3. [SMALL-DRIP PATTERN] — Point out any frequent small purchases (like coffee or takeout) that quietly add up over 30 days.
4. [VERIFY TOTALS IN SPREADSHEET] — Remind me which category totals I must verify with a real spreadsheet formula (=SUMIF) instead of trusting AI mental arithmetic.

Format: Short bullet list grouped by tag. Keep it calm, factual, and zero guilt.
```

---

## Step 4 — 1-Page Calm Monthly Money Snapshot (<220 Words) + 3 Small Tweaks

```text
Role: You are a supportive everyday budget coach.

Context: Here are my SPREADSHEET-VERIFIED category totals for the month:
- Fixed Essentials: $[AMOUNT]
- Groceries: $[AMOUNT]
- Dining & Coffee: $[AMOUNT]
- Subscriptions: $[AMOUNT]
- Transport: $[AMOUNT]
- Discretionary: $[AMOUNT]
- Needs Review (Amazon/Target/Venmo): $[AMOUNT]
- Verified Grand Total: $[AMOUNT]

Task: Write a calm, printable Monthly Money Snapshot strictly under 220 words with:
1. A 2-sentence plain-English summary of where the money actually went.
2. Top 3 Spending Buckets (percentage of total).
3. Exactly 3 Small, Realistic Tweaks for next month (no extreme deprivation — practical wins like canceling a duplicate sub or setting a weekly coffee/Amazon cap).
4. One encouraging 1-line check-in question for next month.

Tone: Warm, practical, non-judgmental. Remind me at the bottom that this is for personal clarity, not licensed financial or tax advice.
```

---

## Bonus — 60-Second Payday Reset Prompt

```text
I just got paid today. Based on my verified Monthly Money Snapshot above, give me a 5-bullet 60-Second Payday Reset checklist:
1. Bills to leave untouched (Fixed Essentials)
2. Weekly grocery target
3. Weekly dining/coffee cap
4. One subscription or impulse leak to watch this week
5. One 2-minute check-in to do on Friday evening.
Keep the entire reply under 120 words.
```
