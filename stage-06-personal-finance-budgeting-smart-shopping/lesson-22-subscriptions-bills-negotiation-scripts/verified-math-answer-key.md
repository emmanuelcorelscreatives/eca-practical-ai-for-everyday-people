# Lesson 22 — Verified Math Answer Key

**Course:** Practical AI for Everyday People (2027 Edition) — Stage 6, Lesson 22
**Instructor:** Emmanuel Corels (Emmanuel Corels Academy)
**Practice file:** `sample-redacted-subscriptions-and-bills.csv` (all figures are sample household data, in USD)

Use this key to check AI's arithmetic. AI is great at spotting patterns and drafting scripts, but **you** confirm every total in a spreadsheet or calculator.

## 1. Subscription & Recurring Charge Audit (8 subscriptions)

| Service | Monthly Cost | Last Used | Renewal / Contract | Audit Flag |
|---|---:|---|---|---|
| StreamPlus | $15.99 | 2 days ago | Monthly — renews 2027-01-04 | KEEP |
| StreamPlus Family | $15.99 | Never | Monthly — renews 2027-01-19 | DUPLICATE |
| CloudBox Storage 2TB | $9.99 | 11 months ago | Annual — auto-renews 2027-02-01 ($119.88/yr) | UNUSED + ANNUAL RENEWAL |
| FitTrack Premium | $12.99 | 6 months ago | Monthly — cancel anytime | UNUSED |
| NewsDaily Digital | $8.00 | Yesterday | Intro $8.00 ends 2027-01-15, then $16.00 | INTRO PRICE DOUBLES |
| MusicWave Family | $16.99 | 3 days ago | Monthly — renews 2027-01-08 | KEEP |
| PhotoVault Plus | $4.99 | 9 months ago | Monthly — renews 2027-01-11 | UNUSED |
| LanguageLab | $19.99 | 4 months ago | 12-month contract — $49.00 early cancellation fee | UNUSED + CONTRACT FEE |

- **Total subscriptions per month:** 15.99 + 15.99 + 9.99 + 12.99 + 8.00 + 16.99 + 4.99 + 19.99 = **$104.93**
- **Cancel candidates (duplicate + unused, no contract fee):** StreamPlus Family $15.99 + CloudBox $9.99 + FitTrack $12.99 + PhotoVault $4.99 = **$43.96 / month**
- **Annual value of those 4 cancellations:** 43.96 × 12 = **$527.52 / year**
- **Remaining subscriptions after those 4 cancellations:** 104.93 − 43.96 = **$60.97 / month** (StreamPlus $15.99 + NewsDaily $8.00 + MusicWave $16.99 + LanguageLab $19.99)
- **NewsDaily intro price jump:** 16.00 − 8.00 = **+$8.00 / month** = **+$96.00 / year** if you do nothing
- **LanguageLab:** unused for 4 months, but cancelling early costs **$49.00**. Compare $49.00 with the remaining contract months before deciding; otherwise set a reminder before 2027-06-30.

## 2. Utility, Internet & Mobile Plan Comparison

| Bill | What you pay today (all-in) | Sneaky change coming | Competitor offer (all-in) | Monthly savings vs today |
|---|---:|---|---:|---:|
| FiberHome Internet 300 Mbps | 49.99 + 12.00 equipment = **$61.99** | Promo ends 2027-02-28 → 79.99 + 12.00 = **$91.99** | CityLink 300 Mbps **$54.99** (equipment included, 24-month lock) | 61.99 − 54.99 = **$7.00** (37.00 vs the post-promo price) |
| TalkMore Mobile Unlimited | 65.00 + 10.00 line + 5.00 admin = **$80.00** | Fees hidden below the advertised price | MetroMobile Unlimited **$45.00** all-in | 80.00 − 45.00 = **$35.00** |
| CityPower Electric | 820 × 0.184 = 150.88 + 22.50 delivery = **$173.38** | Variable rate can rise | CityPower Fixed: 820 × 0.149 = 122.18 + 22.50 = **$144.68** | 173.38 − 144.68 = **$28.70** |

- Internet savings once the promo ends: 91.99 − 54.99 = **$37.00 / month** = **$444.00 / year**
- Mobile annual savings: 35.00 × 12 = **$420.00 / year**
- Electric annual savings: 28.70 × 12 = **$344.40 / year**

## 3. Total Realistic Monthly Savings

- Subscriptions $43.96 + Internet $7.00 + Mobile $35.00 + Electric $28.70 = **$114.66 / month**
- Annual: 114.66 × 12 = **$1,375.92 / year**
- After the internet promo ends, the same plan adds another $30.00 / month of internet savings (37.00 − 7.00), for **$144.66 / month**.

## Pause & Predict — The 3 Sneaky Traps
1. **NewsDaily Digital** intro price doubles from $8.00 to $16.00 on 2027-01-15.
2. **FiberHome Internet** promo ends 2027-02-28 and jumps to $79.99, plus a separate **$12.00 equipment fee**.
3. **LanguageLab** charges a **$49.00 early cancellation fee** on its 12-month contract.
