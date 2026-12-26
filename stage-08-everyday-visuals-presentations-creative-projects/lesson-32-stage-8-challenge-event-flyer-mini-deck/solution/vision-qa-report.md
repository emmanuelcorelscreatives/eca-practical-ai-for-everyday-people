# Vision QA Verification Report
Practical AI for Everyday People (2027 Edition) — Lesson 32 — Emmanuel Corels Academy

Fictional practice event. The exported flyer and all five slides were submitted to an AI vision model (grok-4.20-0309-non-reasoning), followed by manual checks. The supply receipt was reviewed separately.

## Manual verification
| Check | Result |
| --- | --- |
| 1. Correct event details | Pass. Flyer, welcome slide, and speaker-notes header state Saturday, June 12, 2027, 10 AM – 1 PM, Maple Community Hall. Other slides do not contradict these details. |
| 2. Readable text | Pass. Slide word counts, including titles: 18, 20, 14, 15, 15. Maximum allowed: 25. |
| 3. Consistent design | Pass. Deep green, cream, and orange, with matching vector artwork throughout. |
| 4. Suitable layout | Pass. Flyer is 1200 × 1600 (3:4); slides are 1600 × 900 (16:9). PowerPoint text and notes match the HTML deck. |
| 5. Privacy and permissions | Pass. Original vector artwork contains no people. Receipt contains no payment or personal details. |

## Calculated contrast ratios
Calculated from the specified foreground and background colors using the WCAG relative-luminance formula.

| Colors | Ratio |
| --- | --- |
| #123F35 on #FFF4DC | 10.75:1 |
| #123F35 on #F29A45 | 5.3:1 |
| #F29A45 on #123F35 | 5.3:1 |
| #FFF9E8 on #F1E3C5 | 1.21:1 |
| #123F35 on #F1E3C5 | 9.25:1 |
| #FFF4DC on #1D5144 | 8.31:1 |

The pale cream-on-beige pair belongs only to the intentional audit exercise.

## AI observations and human decisions
- The welcome slide shortens the event name to "Repair & Swap Cafe". This is an intentional shortening; the full name appears on the flyer.
- Slides 2–5 focus on one topic each and do not repeat every event detail. The welcome slide and the speaker notes establish the full details. No conflicting date, time, or venue was found.
- After the AI review, the decorative artwork on the slides was resized slightly so that the lamp and sewing basket fit completely inside the oval. The text did not change.
- AI vision does not replace a physical print, phone, or projector test. Perform those tests before sharing a real event kit.

## Three-trap audit answers
1. The audit welcome slide says Sunday, June 13, 2027. Change it to Saturday, June 12, 2027.
2. The audit activities slide uses pale text on beige (1.21:1). Use deep green text instead.
3. The audit final slide depicts a recognizable volunteer without permission (shown here with an illustrated stand-in). Obtain permission or use an illustration without people.

## Original AI responses

### flyer
Images: event-flyer.png

**Transcription:**  
- Event name: "Saturday Neighborhood Repair & Swap Cafe" (top banner) and "Repair & Swap Cafe" (large central title).  
- Date: "Saturday, June 12, 2027".  
- Time: "10 AM – 1 PM".  
- Venue: "Maple Community Hall".

**Comparison with fact sheet:** All details match exactly (name, date, time, venue, free entry).

**Review:**  
- **Readability:** Strong hierarchy and large, clear typography for key info.  
- **Consistency:** Uniform deep green, cream, and orange color scheme with paper-cut style illustrations (lamp, books, basket, teapot, bunting).  
- **Layout:** Balanced and inviting; central illustration sits cleanly above event details.  
- **Privacy:** No visible privacy issues (no personal data, addresses, or contacts shown).  

All elements appear consistent and legible. The bottom note ("Fictional practice event · Emmanuel Corels Academy") is clearly marked as fictional. (148 words)

### slides_1_3
Images: slide-1.png, slide-2.png, slide-3.png

**Transcription:**  
- **Event Name:** "Repair & Swap Cafe" (first image); "Three Ways for You to Join" and "Where Everything Happens" (subsequent images).  
- **Date:** Saturday, June 12, 2027 (first image only).  
- **Time:** 10 AM – 1 PM (first image only).  
- **Venue:** Maple Community Hall (first image only).  

**Comparison to Fact Sheet:** Matches confirmed details ("Saturday Neighborhood Repair & Swap Cafe", date, time, venue, free entry). "Neighborhood" is omitted in designs.

**Review:**  
- **Readability:** Clear hierarchy and legible sans-serif fonts; text is well-spaced.  
- **Consistency:** Uniform deep green, cream, and orange color scheme with consistent paper-cut lamp/basket icon across all three images.  
- **Layout:** Balanced with left-aligned text and right-side circular illustrations; logical flow from welcome to participation to venue map.  
- **Privacy:** No visible privacy issues (no personal data, addresses, or contacts shown).  

All elements appear intentional and consistent. No uncertainties noted. (148 words)

### slides_4_5
Images: slide-4.png, slide-5.png

**Transcription:**  
Both designs are titled “Our Morning Schedule” and “Before the Doors Open.” No event name, date (June 12, 2027), or venue (Maple Community Hall) appears anywhere. The first image lists times 9:30 AM (Volunteers arrive), 10 AM (Doors open), and 1 PM (Event ends). The second image contains only instructions for “Stations” and “Photos.”

**Comparison to fact sheet:**  
The schedule times (10 AM–1 PM) match the confirmed Saturday, June 12, 2027 event window, but the event name “Saturday Neighborhood Repair & Swap Cafe,” venue, and “free entry” are entirely absent.

**Review:**  
- **Readability:** All text is clear and legible.  
- **Consistency:** Both images share the same deep green, cream, and orange color scheme plus identical paper-cut lamp-and-basket artwork, creating strong visual unity.  
- **Layout:** Clean, well-balanced hierarchy with left-aligned text blocks and right-side circular illustration.  
- **Privacy:** The “Photos – Ask before taking any photos” instruction is clearly visible; this is the only privacy-related element present.

No uncertain items. (148 words)

### receipt
Images: supply-receipt.png

**Extracted Items Table**

| Item                  | Amount (USD) |
|-----------------------|--------------|
| Sewing kits           | 24.00        |
| Labels                | 12.00        |
| Tea and cups          | 18.00        |
| Printed flyers        | 20.00        |
| Cleaning supplies     | 10.00        |
| **TOTAL**             | **84.00**    |

**Verification:**
- Sum of line items: 24 + 12 + 18 + 20 + 10 = **84.00**
- Printed total on receipt: **84.00**
- The amounts match exactly. No discrepancies.

**Budget Calculation (from a $100 budget):**
- Amount spent: $84.00
- Amount remaining: **$16.00**
