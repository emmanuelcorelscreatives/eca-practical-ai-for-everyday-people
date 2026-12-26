# Lesson 31: Vision Prompt Templates

Practical AI for Everyday People (2027 Edition) — Emmanuel Corels, Emmanuel Corels Academy

## Visual Context Prompt
1. **Clear, well-lit photo:** Check focus, lighting, and privacy before attaching it.
2. **Specific question:** State what you want identified, explained, or extracted.
3. **Safety and verification context:** Add relevant details and ask the assistant to flag uncertainty.

> This is a [describe the subject]. I want you to [specific task]. Present the answer as [format]. Relevant context: [details]. Tell me what is uncertain and what I should verify independently.

Use any AI assistant that accepts image uploads. Start a new chat for each example, attach the named image, and paste the prompt.

## 0. Compare with an unclear image
Attach **appliance-blurry-glare.jpg**.

> What does this mean?

Do not act on an uncertain answer. Retake the photo.

## 1. Identify a houseplant
Attach **houseplant-clear.jpg**.

> This is a clear, well-lit practice illustration of a potted indoor houseplant. What plant does it most resemble? Name the visible features and give one possible look-alike. I have a cat and a dog at home. Tell me whether the suggested plant could be toxic to them and how to verify this. Do not treat an image as proof of safety. Keep the answer under 100 words.

## 2. Read an appliance or router error
Attach **appliance-e04.jpg**.

> This is a clear practice image of a washing machine. Read the brand, model number, and error code exactly. Use only this excerpt from the fictional Homewell HW-200 manual: E-04 = The door is not detected as closed. Check that the door is fully closed and that no clothing is caught in the door. If E-04 remains, contact Homewell support. Do not open the outer casing. Give the safe next steps in under 100 words. If the manual does not answer something, say so.

### Fictional manual excerpt — Homewell HW-200
- **E-04:** The door is not detected as closed. Check that the door is fully closed and that no clothing is caught in the door. If E-04 remains, contact Homewell support. Do not open the outer casing.

This manual is fictional and applies only to this exercise. For a real appliance or router, find the official manual for the exact brand and model. For a router, describe the indicator lights and their colors, and hide Wi-Fi passwords, QR codes, and serial numbers.

## 3. Plan a recipe
Attach **pantry-ingredients.jpg**.

> This is a clear practice image of ingredients on my kitchen counter. First list the visible ingredients. Then suggest one vegetarian dinner for two people in under 25 minutes. The rice is already cooked and was stored safely in the refrigerator. I also have cooking oil, salt, and water. One guest is allergic to peanuts. List any extra ingredients separately and tell me to check labels. Keep the answer under 130 words.

The green leaves in this practice image are spinach. If your assistant misidentifies an ingredient, correct it:

> Correction: the green leaves are spinach, not basil. Revise the recipe using spinach. Keep the same time limit, servings, and allergy precautions.

## 4. Turn a receipt into an expense table
Attach **grocery-receipt.jpg**.

> This is a clear, redacted practice grocery receipt. Extract every purchased item into a table with columns Date, Merchant, Item, Category, Amount, Currency. Use Groceries or Household as categories. Mark unreadable values as unclear. Do not invent missing details. After the table, give the sum of the line items and compare it with the printed total.

Copy the verified rows into **receipt-expense-template.csv**.

## Pause and check
Someone uploads a receipt without covering payment details. The photo is tilted and partly cut off. They write: "Turn this into expenses, fill in anything missing, and I will use your answer without checking."

Find the three problems, then improve the process.

**Answer:** Remove private payment details; retake a straight, complete, focused photo; ask the assistant to flag missing values; verify every row against the original.
