# Pre-Upload Financial Privacy Scrub Checklist (2-Minute Safety Gate)

**Course:** Practical AI for Everyday People (2027 Edition) — Stage 6, Lesson 21
**Instructor:** Emmanuel Corels (Emmanuel Corels Academy)

Run this quick 6-point check **before** pasting or uploading any spending file into an AI chat:

- [ ] **1. Delete Account & Card Identifiers:** Remove columns for Account Number, Last 4 Card Digits, Routing Number, IBAN, and Customer ID.
- [ ] **2. Delete Personal Identity Fields:** Remove Full Name, Home Address, Email, Phone Number, and Bank Branch Name.
- [ ] **3. Delete Running Balance & Reference Codes:** Remove Balance, Check Number, Transaction ID, and Bank Internal Memo columns.
- [ ] **4. Keep ONLY the 3 Safe Columns:** Your file should contain strictly `Date | Merchant | Amount`.
- [ ] **5. Quick-Scan Merchant Strings:** Replace any real family member's full name in Venmo/Zelle rows (e.g., change `VENMO *ALEXANDER SMITH` to `VENMO *ALEX`).
- [ ] **6. Turn On Privacy Mode Before Pasting:** Enable **Temporary Chat** (or opt out of "Improve the model for everyone" in AI Settings), and **always verify final dollar sums in a spreadsheet (`=SUMIF`) or calculator**.

---

### Three Golden Rules of Everyday Financial AI
1. **Privacy First:** Strip all PII down to 3 columns and use Temporary Chat.
2. **Spreadsheet Math, AI Clarity:** Use AI to classify messy merchant codes and spot patterns — use a spreadsheet to verify every exact dollar total.
3. **Clarity Tool, Not an Advisor:** AI helps you organize everyday spending; it is not a licensed financial planner, CPA, or tax advisor.
