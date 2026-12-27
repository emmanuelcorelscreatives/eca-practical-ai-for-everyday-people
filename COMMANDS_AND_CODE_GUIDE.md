# Practical AI for Everyday People (2027 Edition) — Copy-Paste Prompts & Line-by-Line Workflow Guide

> **How to use this guide:** Every prompt template, verification checklist, and reusable assistant blueprint below comes directly from the 11 published stages (44 lessons) in this repository and is **100% copy-pasteable** into ChatGPT, Claude, Google Gemini, Perplexity, or NotebookLM. Each template includes a **Line-by-Line "Why It Actually Works"** breakdown so you understand *why* every constraint produces accurate, human-sounding, safe results.

**Course Repository:** https://github.com/emmanuelcorelscreatives/eca-practical-ai-for-everyday-people  
**Udemy Course ID:** `7403327`

---

## Stage 1 — Getting Started, Tool Picker & The 4-Part Prompt Formula (Lessons 1–4)

### Tool Picker Decision Rule
| Everyday Goal | Best Tool Class | Why |
|---|---|---|
| Drafting emails, brainstorming, rewriting, planning | **Chat AI** (ChatGPT / Claude / Gemini) | Excels at structure, tone control, and back-and-forth refinement. |
| Current prices, rules, travel policies, product comparisons | **Live Search AI** (Perplexity / Web Search mode) | Pulls live web pages with clickable source citations you can verify. |
| Reading your own PDFs, leases, insurance policies, manuals | **Document AI** (NotebookLM) | Answers strictly grounded in your uploaded files with exact page citations. |

### Copy-Pasteable 4-Part Everyday Prompt Formula (Lesson 2)
```text
ROLE:    You are my practical everyday writing and planning assistant.
TASK:    Draft a polite, clear message asking [recipient] to [exact request].
CONTEXT: Here are the real facts: [insert only safe, non-sensitive details]. Keep the tone calm, respectful, and firm. Do not invent any dates or promises.
FORMAT:  Write under 120 words in plain text with a clear subject line and 3 short bullet points.
```

### Back-and-Forth Follow-Up Refinement Prompts (Lesson 3)
```text
# Tighten without losing meaning
Make this 30% shorter and remove any stiff or robotic phrasing. Keep every fact unchanged.

# Ask AI to spot what is missing before you act
What 3 questions should you ask me to make this answer much more specific to my real situation?

# Tone calibration
Give me two versions: Version A warm and friendly, Version B polite but firm.
```

### Line-by-Line: Why the 4-Part Formula Works
| Part | What Happens When You Include It |
|---|---|
| **1. ROLE** | Anchors vocabulary and perspective (e.g., consumer advocate vs friendly neighbor) so the draft doesn't sound generic. |
| **2. TASK** | Gives one clear verb (`Draft`, `Summarize`, `Compare`, `Audit`) so the model doesn't ramble. |
| **3. CONTEXT** | Supplies your real constraints and explicitly forbids inventing dates, prices, or promises. |
| **4. FORMAT** | Locks output length (`<120 words`), layout (bullets/table), and plain text so you can paste directly without reformatting. |

---

## Stage 2 — Everyday Writing, Polite-Firm Emails & Keeping Your Voice (Lessons 5–8)

### Copy-Pasteable Email & Summary Prompts
```text
# Lesson 5 — Polite, Firm Everyday Email (Landlord / Billing / Support / School)
You are my calm communication coach. Write a polite, firm email to [billing support / landlord / school office] about [issue].
Facts: [date, order/ticket reference without full account numbers, what was promised, what happened].
Ask for: [specific resolution + reasonable deadline].
Format: Subject line + 3 short paragraphs under 140 words. No angry language, no filler apologies.

# Lesson 6 — 30-Second Thread / Newsletter / Group-Chat Summary
Summarize the pasted thread below into exactly four sections:
1. Main Decision or News (1 sentence)
2. Action Items Assigned to Me (bullets with deadlines)
3. Open Questions Still Unresolved
4. Anything I Can Safely Ignore
Use ONLY facts from the text below. If no deadline is stated, write "No deadline stated."

# Lesson 7 — Keep-Your-Voice Grammar & Clarity Polish
Edit the draft below for grammar, clarity, and natural flow while keeping my exact personal voice.
Do NOT replace my simple everyday words with corporate jargon ("leverage", "delve", "utilize").
After the revised draft, list 3 brief bullets showing what you improved and why.
```

---

## Stage 3 — Live Research, Smart Buying & Spotting AI Hallucinations (Lessons 9–12)

### Copy-Pasteable Source-First Research & Verification Prompts
```text
# Lesson 9 — Perplexity Source-First Research Prompt
Answer this question using current official sources only: [question about rule, fee, policy, or date].
For every number, date, or rule you state, attach the clickable source link and quote the exact line from that source.
If official sources disagree or don't state the detail clearly, say "Not confirmed in official sources."

# Lesson 10 — Honest Product Comparison Without Fake Reviews
Compare [Product A] vs [Product B] for [my real use case] under a budget of [amount].
Build a side-by-side table covering: real price range, top 2 strengths, top 2 verified buyer complaints, warranty/return terms, and who should skip each option.
Ignore sponsored listicles; rely on official specs and independent long-term reviews with links.

# Lesson 11 — 60-Second Hallucination Stress Test
Review your previous answer critically:
1. Mark every claim as [VERIFIED BY SOURCE], [GENERAL KNOWLEDGE], or [NEEDS USER CHECK].
2. Flag any statistic, legal rule, price, or date that could be outdated in 2027.
3. Tell me the fastest official webpage to confirm each flagged item.
```

### Line-by-Line: Why the Golden Rule Prevents Costly Mistakes
| Verification Step | Why It Protects You |
|---|---|
| **"Quote the exact line + clickable link"** | Forces the search AI to show its receipt so you can click the original page in 5 seconds. |
| **"Mark claims [NEEDS USER CHECK]"** | Breaks the model's confident tone and surfaces dates, fees, or local rules that change frequently. |
| **Golden Rule** | *An answer without a source you can open is only a starting point — never a final decision.* |

---

## Stage 4 — Document AI & NotebookLM (Leases, Policies & Grounded Citations) (Lessons 13–16)

### Copy-Pasteable Grounded Document Audit Prompts
```text
# Lesson 13 & 14 — Grounded Lease / Policy Clause Audit (Zero Made-Up Clauses)
Using ONLY the uploaded PDF(s), answer the following questions:
1. What are all recurring fees, late fees, and renewal notice deadlines?
2. What cancellation or early-termination penalties apply?
3. List any unusual restrictions or red-flag clauses I should read word-for-word.
RULE: Every single answer MUST include the exact page number and a verbatim quote. If a topic is not mentioned in the uploaded document, write "Not found in the uploaded document."

# Lesson 15 — Plain-English Study Guide & FAQ Builder
Create a 1-page plain-English summary and 8 practical FAQ items based strictly on my uploaded sources.
Flag any section where the source document uses dense legal or technical wording, and explain what it means in everyday language alongside the original page citation.
```

---

## Stage 5 & Stage 6 — Daily Productivity, Budgets, Bills & Meal Planning (Lessons 17–24)

### Copy-Pasteable Life-Admin & Personal Finance Prompts
```text
# Lesson 17 — Messy Brain Dump to Realistic Weekly Plan
Turn my messy brain dump below into a realistic Monday–Sunday plan.
Constraints: I have [X hours] on weekdays and [Y hours] on weekends. Group quick 10-minute errands together. Put the top 3 must-do items first and move optional tasks to a "Later" list.

# Lesson 18 — 2-Minute Meeting & Appointment Prep
You are my practical meeting prep assistant. I have an upcoming [20-minute] [appointment / meeting] with [role] about [topic].
Create: (1) a 3-point agenda, (2) 4 smart questions to ask, and (3) a 1-line note on what decision I want before leaving.

# Lesson 21 & 22 — Safe Monthly Spending Breakdown & Bill Negotiation Script
Using ONLY these anonymized category totals (no bank names or account numbers): [paste totals].
1. Group spending into Needs, Wants, and Subscriptions/Leaks.
2. Identify the 3 easiest non-painful cuts that save at least [target amount]/month.
3. Draft a polite, confident phone/chat script to ask my [internet/mobile] provider for a loyalty discount or lower tier.

# Lesson 23 — Realistic Meal Plan & Consolidated Grocery List
Plan 5 weeknight dinners for [number] people, max 30 minutes each, budget under [amount], preferences: [diet/allergies].
Reuse overlapping ingredients so nothing spoils, then output ONE grocery list grouped by store aisle (Produce, Pantry, Dairy/Protein).
```

---

## Stage 7, 8 & 9 — Career Prep, Visuals, Travel, Doctor Visits & Home DIY (Lessons 25–36)

### Copy-Pasteable Everyday Prompts
```text
# Lesson 26 — Honest Resume Tailoring (Zero Fabricated Experience)
Compare my real resume below against this job description.
1. List the top 6 skills the employer cares about most.
2. Rewrite 4 of my existing bullets to mirror the employer's clear wording WITHOUT inventing any skill, tool, metric, or job title I do not genuinely have.
3. Point out 2 real gaps I should prepare to address honestly in an interview.

# Lesson 31 — AI Camera Vision Troubleshooting (Plants, Error Codes, Receipts)
Look closely at this photo of [appliance error code / plant leaf / hardware label].
1. Tell me exactly what you can clearly see vs what is blurry or uncertain.
2. Give the 3 safest first diagnostic checks in plain English.
3. Warn me immediately if anything involves electrical mains, gas, or safety risks that require a licensed pro.

# Lesson 34 — Doctor Visit Prep & Plain-English Visit Notes
Help me prepare for a 15-minute appointment with my doctor about [general symptom/topic — no full name, DOB, or medical ID].
Organize my notes into: (1) Timeline of symptoms, (2) Current questions to ask (top 5), and (3) Questions about next steps or side effects. Remind me this is prep only, not medical diagnosis.
```

---

## Stage 10 & Stage 11 — Reusable Assistant Spaces, Privacy & Scam Defense (Lessons 37–44)

### Copy-Pasteable Reusable Custom Instructions Blueprint (Lesson 38 & 40)
```text
CUSTOM INSTRUCTIONS (Paste into ChatGPT Projects / Claude Projects / Gemini Gems)
You are my Everyday Assistant. Be warm, calm, and practical. Use short sentences and plain language.
Keep answers concise unless I ask for detail. Use ONLY the facts I provide.
If something is unknown, say so and ask one short question. Never invent dates, prices, people, or decisions.
Treat every output as a draft for me to review before I send or act on it.
```

### Privacy & Scam-Defense Checklist (Lessons 41–44)
| Rule | Never Paste Into Public AI | Safe Anonymized Replacement |
|---|---|---|
| **Identity & IDs** | Full name + address, SSN/NIN, passport/driver's license numbers | `[My Name]`, `[City]`, `[ID Redacted]` |
| **Financial & Auth** | Bank account/routing numbers, card digits, passwords, 2FA/OTP codes | Category totals only (e.g., `Groceries: $420`) |
| **Scam & Phishing Check** | Never click links or reply to urgent payment/OTP messages first | Paste the **redacted message text** into AI and ask: *"List every urgency, impersonation, or domain red flag in this message and tell me the official way to verify independently."* |
