# Lesson 25 Prompts Pack — AI as a Patient Personal Tutor & Rapid Skill Builder

**Course:** Practical AI for Everyday People (2027 Edition) | **Instructor:** Emmanuel Corels

> **Privacy Rule:** Use "Learner A" or your first name only. Never paste your employer, salary, phone number, or address.

## Prompt 0 — Skill-Gap Check (before tutoring)
```text
Act as a career learning coach. I am pasting my skill-gap tracker (career_skill_gap_tracker.csv) and the sample job posting from role-transition-scenario.md.
1. Calculate gap_points = target_level minus current_level for each skill.
2. Rank the skills with a gap from largest gap to smallest, and mark any skill already at target.
3. Compare the gaps against the job posting requirements and tell me which skill to study first and why.
Show the gap for every skill so I can check the arithmetic myself.
```

## Prompt 1 — ELI5 / Analogy Explainer
```text
Act as a patient personal tutor. I am a complete beginner in SQL.
Explain what SELECT, WHERE, JOIN, and GROUP BY do, one at a time.
For each one: (a) explain it like I am new, in two plain sentences, (b) give one everyday analogy from running a small shop or office, and (c) show one tiny example using a table called orders with columns order_id, customer_id, region, and amount.
After each concept, ask me one quick check question and wait for my answer before moving on.
```

## Prompt 2 — Socratic Diagnostic Quiz
```text
Act as a Socratic tutor. Quiz me on SQL basics (SELECT, WHERE, JOIN, GROUP BY) and mean vs median.
Ask one question at a time, and do NOT show the answer until I reply.
If I am wrong, give me a hint and let me try again before explaining.
After 5 questions, tell me which topics I got right, which I missed, and what I should review first.
```

## Prompt 3 — 7-Day Micro-Study Sprint & Spaced-Repetition Drill
```text
Act as my study planner. Using my skill-gap tracker and my available time (45 minutes each weekday, 75 minutes Saturday, 60 minutes Sunday = 360 minutes total), build a 7-day micro-study sprint.
Rules:
- Never schedule more minutes on a day than I have available.
- Put my largest gap (SQL) first, and add spaced-repetition reviews: review Day 1 on Day 3, and review Days 1-3 on Day 7.
- Each day needs one hands-on practice task and one short self-check.
Show the minutes for each day and the weekly total so I can confirm it equals 360 minutes.
```

## Bonus Prompt — Trap Audit Before You Trust the Plan
```text
Review the study plan you just gave me against my scenario. Flag anything that:
1. Schedules more time than I actually have,
2. Claims a requirement (such as a certification) that is not written in the job posting,
3. Suggests describing my skill level dishonestly on a resume or in an interview.
For each flag, quote the problem and suggest an honest fix.
```
