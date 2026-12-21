# MPS Silks CRM

## Update — December 2026

### What changed
| File | Change |
|---|---|
| `app.html` | New **Action Board dashboard**: Period + From/To dates, section filter, action cards (overdue coming-back customers, aging 8+ days, biggest leak), **Download PDF** button (A4 month-end report: key points, **this month vs last month** comparison with going-well / needs-attention points, all cards and every customer comment in full; birthdays/anniversaries and the Day End Report are left out), KPIs vs previous period, **CSI and NPS cards** (score ring vs target, CSI by question with the weakest marked, promoters / passives / detractors, day-by-day line), section × reason chart and heat map, divert trend, **Today's celebrations** (customer birthdays and wedding anniversaries today: **WhatsApp + card** copies the greeting card and opens the chat with the wish typed in (Ctrl+V attaches the card; on a phone both go together; the message has no emojis because WhatsApp on Windows shows them as ? boxes), **Card** makes a Zari Border greeting card JPEG with the customer's name, **Download all cards** saves every card as a separate JPEG), **What customers said** (happy / neutral / unhappy split, topics customers talk about, search, sort, call unhappy customers), **Peak footfall hours**, **Where customers come from**, Day End Report at the bottom. A day with 0 bills now shows as entered. |
| `feedback.html` | Optional **Wedding Anniversary** in Customer Details |
| `feedback-list.html` | Extra date buttons: Yesterday, Last 30 Days, Last Month (plus Today, Last 7 Days, This Month, From/To). Shows who collected each feedback and the anniversary; both are also in the CSV download. Time always shows as HH:MM |
| `divert.html` | **Others** for Reason (Section and Product already had it). **Download PDF / Excel** button in the top bar: section-wise Excel and PDF with section / status / date filters; the PDF prints Tamil, Hindi and English correctly. Expected return date must be between today and one year ahead |
| `mrm-report.html` | Staff-wise feedback table (page 9) |
| all pages | **Language button only translates the app's own labels** — sheet data (sections, reasons, products, names, remarks, questions, answers) always shows exactly as typed in the sheet (`escNT()` in `config.js`) |
| `backend/crm/Code.gs` | **Bills count fix**: editing a day's bills count now saves (before, an edit said "saved" but the sheet kept the old number). New `get_insights` and `get_staff_feedback` for the dashboard. Saves `cust_anniversary` and `collected_by` (the staff member's Name from User Management) with each feedback. Section names always come from the Sections sheet. Conversion uses only days that have both footfall and bills. |

### Deploy
1. Replace the site files in git and push.
2. Apps Script: replace `Code.gs` → **Deploy → New Deployment**.
3. Nothing to add in the sheet: the `feedback` tab gets `cust_anniversary` and `collected_by` columns automatically on the next save.

### Notes
- Feedback saved before this update shows as "Not recorded" in staff-wise views; QR self-fills show as "Customer (QR)".
- CSI / NPS rules are unchanged. They read the rating questions by position on the form: Q2 Overall, Q3 Staff, Q4 Variety, Q5 Pricing, Q6 Visit again. If the form's questions are re-ordered, update `SCORE_QUESTIONS` in `Code.gs`.
- Today's celebrations uses the date of birth and anniversary customers give in feedback (all feedback, not only the selected period); a customer who gave feedback twice shows once.
