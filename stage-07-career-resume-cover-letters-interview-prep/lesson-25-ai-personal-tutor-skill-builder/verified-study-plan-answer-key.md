# Lesson 25 Verified Study-Plan Answer Key & Trap Audit

**Course:** Practical AI for Everyday People (2027 Edition) | **Instructor:** Emmanuel Corels

## 1. Skill-Gap Arithmetic (career_skill_gap_tracker.csv)

| ID | Skill | Current | Target | Gap |
|----|-------|:------:|:------:|:---:|
| S1 | Spreadsheet formulas & pivot tables | 3 | 4 | 1 |
| S2 | SQL querying (SELECT, WHERE, JOIN, GROUP BY) | 1 | 4 | 3 |
| S3 | Data cleaning & validation | 2 | 4 | 2 |
| S4 | Charts & simple dashboards | 1 | 3 | 2 |
| S5 | Stakeholder summaries & communication | 4 | 4 | 0 |
| S6 | Basic statistics (mean, median, outliers) | 1 | 3 | 2 |
| | **Total** | | | **10** |

- Total gap points: 1 + 3 + 2 + 2 + 0 + 2 = **10**.
- Skills with a gap: **5** (S5 Stakeholder summaries is already at target, gap 0).
- Priority order: **S2 SQL (gap 3)** -> S3 Data cleaning (gap 2), S4 Charts (gap 2), S6 Statistics (gap 2) -> S1 Spreadsheets (gap 1).
- SQL is also named directly in requirement 2 of the sample job posting, so it is the right first focus.

## 2. 7-Day Micro-Study Sprint (fits 6.0 hours)

| Day | Focus | Minutes |
|-----|-------|:------:|
| Day 1 (Mon) | SQL basics: SELECT and WHERE | 45 |
| Day 2 (Tue) | SQL: INNER JOIN and LEFT JOIN | 45 |
| Day 3 (Wed) | SQL: GROUP BY + spaced review of Day 1 | 45 |
| Day 4 (Thu) | Data cleaning & validation checklist | 45 |
| Day 5 (Fri) | Charts from cleaned data | 45 |
| Day 6 (Sat) | Mean, median & outliers + mini project | 75 |
| Day 7 (Sun) | Socratic quiz + spaced repetition of Days 1-3 SQL | 60 |
| **Total** | | **360** |

- Check: 45 x 5 weekdays = 225; 225 + 75 + 60 = **360 minutes = 6.0 hours**. Matches the available time exactly.
- SQL focus time: Days 1, 2, 3 (45 + 45 + 45) + Day 7 review (60) = **195 minutes**.
- Spaced repetition: Day 1 reviewed on Day 3; Days 1-3 reviewed on Day 7.

## 3. Sample Socratic Quiz Answers
1. **What does WHERE do?** It keeps only the rows that meet a condition, e.g. `WHERE region = 'Lagos'`.
2. **INNER JOIN vs LEFT JOIN?** INNER JOIN returns only rows that match in both tables. LEFT JOIN returns every row from the left table, with blanks where the right table has no match.
3. **When use median instead of mean?** When a few extreme values (outliers) would pull the mean up or down, the median shows the typical middle value.
4. **What does GROUP BY do?** It groups rows that share a value and lets you summarize each group, e.g. total amount per region.

## 4. Trap Audit (3 traps to catch)
| Trap | What the AI plan said | Why it is a trap | Honest fix |
|------|----------------------|------------------|------------|
| T1 Overload | "Study 3 hours every weekday" | 3 x 5 = 15 hours, far above the 6.0 hours available; plans that do not fit get abandoned | Keep the 360-minute sprint above |
| T2 Invented requirement | "You must earn a data analytics certification before applying" | The sample job posting lists no certification requirement | Focus on the 5 listed requirements; verify any requirement against the real posting |
| T3 Dishonest claim | "Write 'Advanced SQL' on your resume to get past screening" | Learner A rates SQL at level 1; a false claim collapses in an interview | Describe SQL honestly as "learning SQL: SELECT, JOIN, GROUP BY practice" — Lesson 26 covers honest resume tailoring |

**Rule:** AI is a patient tutor, not an authority. Check every requirement against the real job posting and every time block against your real calendar.
