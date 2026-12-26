# Assignment 08: Strategic decisions, engineering roadmap, sustainability

**Lecture / file:** Strategic Planning Methods for Software Engineering Projects  ·  **Rubric:** 3.4, 3.5, 2.4  ·  **Due:** 27 Dec 2026  ·  **Status:** First draft, each owner checks their part
**Issues:** #42, #43  ·  **Languages:** Hebrew + English

This continues [[Assignment 07|Assignment-07-PESTLE-SWOT]]. PESTLE, SWOT and TOWS are there. This page does the last three steps of the lecture's process.

## What the lecturer asked
- The full chain: PESTLE → SWOT → TOWS → **Strategic Decisions → Engineering Roadmap → KPIs & Validation**.
- "PESTLE and SWOT are not the end product": evidence → insight → decision → experiment.
- Sustainability as an engineering consideration: 3 dimensions and the **8 principles of sustainable software engineering**.

## Parts (for checking and presenting)

| Issue | Part | Who |
| --- | --- | --- |
| #42 | 1 Strategic decisions, 2 Roadmap, 3 KPIs and validation | Joelle |
| #43 | 4 Sustainability: 3 dimensions and 8 principles | Hiba |

## Our answer (in Hebrew)

<div dir="rtl">

### 1. החלטות אסטרטגיות (ג'ואל, #42)

| TOWS | ראיה | תובנה | החלטה | ניסוי |
| --- | --- | --- | --- | --- |
| SO | סימולציה במרכז שבץ אחד קיצרה את זמן המחט מ-39.4 ל-23.0 דקות במודל [6] | אפשר לבדוק שינוי בלי לסכן מטופלים | מובילים עם הסימולציה, לא עם ההסלמה | השוואה של שני כללי הסלמה על אותם נתונים סינתטיים |
| ST | TigerConnect, Spok ו-PerfectServe כבר מסלימים התראות [29], [30], [46] | לא ננצח בשליחת הודעות | שכבה ניטרלית שמתחברת לכל מערכת | אותו אירוע עובר דרך שני מתאמים שונים ונותן אותה תוצאה |
| WO | בשישה מתוך 11 מרכזי הצנתור בישראל יש מומחה אחד [42] | שם התראה בלי מענה היא הסיכון הגדול ביותר | הפיילוט מכוון למרכז צנתור, דרך מרכז החדשנות שלו | 3 שיחות עם מנהלי יחידות שבץ, לפני כתיבת קוד לחיבור אמיתי |
| WT | ה-FDA אישר מערכת דומה כ"התראה משנית" ב-Class II [14] | הגדרת המוצר קובעת את מסלול האישור | גרסה 1 היא התראה משנית: בלי אבחון, בלי תמונות, רק זמנים ותפקידים | ייעוץ רגולטורי לפני הפיילוט |

ההחלטה שמשתנה לעומת מטלה 07: שם ההסלמה הייתה במרכז. אחרי בדיקת המתחרים ([[מטלה 09|Assignment-09-Marketing-Strategy]]) ברור שהיא כבר קיימת, ולכן היא הבסיס והסימולציה היא הבידול.

### 2. מפת דרכים הנדסית (ג'ואל, #42)

| שלב | מתי | מה בונים | איזו החלטה זה משרת | תנאי מעבר לשלב הבא |
| --- | --- | --- | --- | --- |
| 1. אב-טיפוס | חודשים 1–6 | פורמט אירוע, התראה מדומה, טיימר, העברה לתורן הבא, יומן זמנים | WT, ST | 100% מהתראות הבדיקה שלא אושרו עוברות בזמן |
| 2. לוח בקרה וסימולציה | חודשים 7–12 | לוח זמנים, סימולציה עם אותו מנוע כללים, השוואת שני כללים | SO | שני כללים מושווים על אותם נתונים |
| 3. הכנה לפיילוט | במקביל, עד חודש 12 | מתאם אמיתי ראשון, אבטחה, ייעוץ רגולטורי, אישור אתיקה | WO, WT | בית חולים אחד חתם, ויש מסלול רגולטורי ברור |
| 4. פיילוט | שנה 2 | הפעלה במקביל בלי הסלמה אמיתית, ואז הפעלה מלאה במרכז אחד ובבית חולים מעביר אחד | WO | המדדים בסעיף 3 |
| 5. מכירה | שנה 3 | חיבור עצמאי, דוח ערך, מתאם שני | SO, ST | 3 בתי חולים משלמים |

**החלטות ירוקות במפת הדרכים (הבה, #43):** שלב 1: עיבוד מונע אירועים, ושמירת מזהה, זמנים ותפקידים בלבד. שלב 2: סימולציות ודוחות רצים בשעות של חשמל נקי, וזמן עיבוד ועלות לכל 100 התראות מוצגים בלוח הבקרה. שלב 3: אזור הענן נבחר לפי פרטיות ומהירות, ואז לפי עוצמת פחמן. רכיב ההתראה עצמו לעולם לא מחכה.

### 3. מדדים ואימות (ג'ואל, #42)

| שלב | מדד | יעד שלנו (הצעה, לא עובדה) | איך מאמתים | מה עושים אם לא עומדים |
| --- | --- | --- | --- | --- |
| 1 | התראות בדיקה שהוסלמו בזמן | 100% | בדיקות אוטומטיות | לא ממשיכים לפיילוט |
| 1 | זמן מסירת התראה | פחות מ-5 שניות | מדידה ביומן | משנים את רכיב השליחה |
| 4 | זמן חציוני עד אישור | פחות מ-5 דקות בפיילוט | לפני ואחרי, באותו בית חולים | משנים את X או את סדר התורנים |
| 4 | התראות שאושרו תוך 10 דקות | 98% בפיילוט | יומן האירועים | בודקים כל התראה שלא נענתה |
| 2, 4 | הודעות נוספות ל-100 התראות | נקבע אחרי הסימולציה | השוואה עם ובלי הסלמה | מאריכים את זמן ההמתנה |
| 4 | דיוק הסימולציה | עד 10% מהזמנים האמיתיים | השוואה לנתוני הפיילוט | לא משתמשים בסימולציה להחלטות |
| 3 | בית חולים לפיילוט | אחד, עם מסלול רגולטורי ברור | הסכם חתום וייעוץ רגולטורי כתוב | הפיילוט לא מתחיל |
| 5 | בתי חולים משלמים | 3 עד סוף שנה 3 | מספר החוזים החתומים | אם אין אפילו אחד, לא ממשיכים להשקיע בצורה הזו |

מדד ההודעות הוא הבלם: אם ההסלמה משפרת את זמן האישור אבל מציפה את הצוות, היא נכשלה [7].

### 4. קיימות (הבה, #43)

שלושת הממדים:
- סביבתי: מערכת קטנה, בלי תמונות ובלי אימון של מודל AI.
- כלכלי: משלמים על ענן לפי שימוש, וקוד אחד לכל בתי החולים.
- חברתי: כל 10 דקות מוקדמות יותר של צנתור מוסיפות בממוצע 39 ימי חיים בלי נכות (טווח חיזוי 95%: 23–53 ימים) [9], ובודקים שזמני התגובה הוגנים בין קבוצות מטופלים.

| עיקרון מההרצאה | אצלנו | בשלב |
| --- | --- | --- |
| 1. Carbon – יעילות פחמן | מודדים זמן עיבוד ועלות ענן לכל 100 התראות מיומן האירועים שלנו, מעריכים מהם את הפחמן ומציגים אותו בלוח הבקרה. כלי הפחמן של ספקי הענן מדווחים פעם בחודש, באיחור של כ-3 חודשים וברזולוציה של 1 ק"ג, ולכן בעומס שלנו יראו 0 [57] | 2 |
| 2. Electricity – חשמל | מונע אירועים: המערכת פועלת כשמגיעה התראה ולא בודקת כל שנייה | 1 |
| 3. Carbon intensity – חשמל נקי | אזור הענן נבחר קודם לפי חוקי פרטיות ומהירות, ורק אז לפי עוצמת פחמן | 3 |
| 4. Embodied carbon – חומרה | בלי חומרה חדשה: עובדים על הטלפונים והמחשבים הקיימים | 1 |
| 5. Energy proportionality – ניצול | לכל היותר כ-50 מקרי שבץ ביום בכל ישראל (18,373 / 365) [42], ורק חלקם יפעילו התראה, ולכן שירות משותף לכמה בתי חולים במקום שרת לכל אחד | 4 |
| 6. Networking – רשת | שולחים רק מזהה, זמן ותפקיד. סריקת ה-CT נשארת ב-Viz.ai | 1 |
| 7. Demand shaping – התאמת ביקוש | סימולציות ודוחות רצים בשעות של חשמל נקי. התראה לעולם לא מחכה | 2 |
| 8. Measurement and optimization – מדידה ושיפור | מודדים קודם, ואז משפרים את הרכיב הכי יקר בכל גרסה | 2–5 |

איפה הקיימות מתנגשת עם הבטיחות: רכיב ההתראה נשאר פעיל תמיד, גם אם זה פחות חסכוני, כי איחור עולה בבריאות. אצלנו הבטיחות קודמת.

שלוש החלטות ירוקות שנכנסות למפת הדרכים: (1) עיבוד מונע אירועים, (2) שמירת זמנים ותפקידים בלבד, (3) סימולציות בשעות של חשמל נקי.

</div>

---

## Our answer (in English)

### 1. Strategic decisions (Joelle, #42)

| TOWS | Evidence | Insight | Decision | Experiment |
| --- | --- | --- | --- | --- |
| **SO** | A simulation of one stroke centre cut door-to-needle time from 39.4 to 23.0 min in the model [6] | A change can be tested without risking patients | **Lead with the simulation, not with the escalation** | Compare two escalation rules on the same synthetic data |
| **ST** | TigerConnect, Spok and PerfectServe already escalate alerts [29], [30], [46] | We won't win on sending messages | A neutral layer that connects to any system | The same event goes through two different adapters and gives the same result |
| **WO** | Six of Israel's 11 thrombectomy centres have one specialist [42] | That is where an unanswered alert is most dangerous | Aim the pilot at a thrombectomy centre, through its innovation centre | 3 conversations with stroke-unit heads before writing code for a live connection |
| **WT** | The FDA cleared a similar system as a "secondary alert" in Class II [14] | How we define the product sets the approval route | Version 1 is a secondary alert: no diagnosis, no images, only times and roles | Regulatory advice before the pilot |

**What changed since Assignment 07:** there, escalation was the centre. After the competitor check ([[Assignment 09|Assignment-09-Marketing-Strategy]]) it is clear that escalation already exists, so it is the foundation and the simulation is the difference.

### 2. Engineering roadmap (Joelle, #42)

| Stage | When | What we build | Decision it serves | Gate to the next stage |
| --- | --- | --- | --- | --- |
| 1. Prototype | Months 1–6 | Event format, simulated alert, timer, hand-over to the next doctor, time log | WT, ST | 100% of unacknowledged test alerts are passed on in time |
| 2. Dashboard and simulation | Months 7–12 | Time dashboard, simulation using the same rules engine, comparison of two rules | SO | Two rules compared on the same data |
| 3. Pilot preparation | In parallel, by month 12 | First real adapter, security, regulatory advice, ethics approval | WO, WT | One hospital has signed, and the regulatory route is clear |
| 4. Pilot | Year 2 | Run in parallel with no live escalation, then go live at one centre and one referring hospital | WO | The KPIs in section 3 |
| 5. Sales | Year 3 | Self-service connection, value report, second adapter | SO, ST | 3 paying hospitals |

**Green decisions in the roadmap (Hiba, #43):** Stage 1: event-driven processing, and storing only an ID, times and roles. Stage 2: simulations and reports run when electricity is cleaner, and compute time and cost per 100 alerts are shown on the dashboard. Stage 3: the cloud region is chosen by privacy and speed first, then by carbon intensity. The alert component itself never waits.

### 3. KPIs and validation (Joelle, #42)

| Stage | KPI | Our target (a proposal, not a fact) | How we validate it | What we do if we miss it |
| --- | --- | --- | --- | --- |
| 1 | Test alerts escalated on time | 100% | Automated tests | No pilot |
| 1 | Alert delivery time | Under 5 seconds | Measured in the log | Change the sending component |
| 4 | Median time to acknowledge | Under 5 min in the pilot | Before and after, same hospital | Change X or the on-call order |
| 4 | Alerts acknowledged within 10 min | 98% in the pilot | Event log | Review every unanswered alert |
| 2, 4 | Extra messages per 100 alerts | Set after the simulation | With vs. without escalation | Lengthen the waiting time |
| 4 | Simulation accuracy | Within 10% of the real times | Compare with pilot data | Don't use the simulation for decisions |
| 3 | Pilot hospital | One, with a clear regulatory route | A signed agreement and written regulatory advice | The pilot does not start |
| 5 | Paying hospitals | 3 by the end of year 3 | Count of signed contracts | If there is not even one, we stop investing in this form |

**Extra messages is the brake:** if escalation improves acknowledgement time but floods the staff, it has failed [7].

### 4. Sustainability (Hiba, #43)

**The three dimensions:**
- **Environmental:** a small system, with no images and no AI model training.
- **Economic:** we pay for cloud by use, and one code base serves all hospitals.
- **Social:** every 10 minutes of earlier thrombectomy adds 39 days of disability-free life on average (95% prediction interval 23–53 days) [9], and we check that response times are fair across patient groups.

| Principle from the lecture | In our system | Stage |
| --- | --- | --- |
| 1. Carbon | Measure compute time and cloud cost per 100 alerts from our own event log, estimate carbon from them, and show it on the dashboard. Provider carbon tools report monthly, about 3 months late, at 1 kg resolution, so at our load they would show 0 [57] | 2 |
| 2. Electricity | Event-driven: the system works when an alert arrives instead of checking every second | 1 |
| 3. Carbon intensity | The cloud region is chosen by privacy law and speed first, then by carbon intensity | 3 |
| 4. Embodied carbon | No new hardware: we run on existing phones and computers | 1 |
| 5. Energy proportionality | At most about 50 stroke cases a day in all of Israel (18,373 / 365) [42]; only some of them will trigger an alert, so one shared service for several hospitals instead of a server for each | 4 |
| 6. Networking | We send only an ID, a time and a role. The CT scan stays in Viz.ai | 1 |
| 7. Demand shaping | Simulations and reports run when electricity is cleaner. An alert never waits | 2 |
| 8. Measurement and optimization | Measure first, then improve the most expensive component in each version | 2–5 |

**Where sustainability conflicts with safety:** the alert component is always on, even though that saves less energy, because a delay costs health. For us, safety comes first.

**Three green decisions that go into the roadmap:** (1) event-driven processing, (2) storing only times and roles, (3) running simulations when electricity is cleaner.

## Sources
Numbers follow `docs/references.md`. New for this page: [42], [46], [57].

[57] Amazon Web Services, "Understanding the Customer Carbon Footprint Tool (CCFT)," AWS Billing User Guide. [Online]. Available: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/ccft-overview.html (vendor documentation: monthly data, about 3 months delay, 1 kgCO2e resolution). Number to confirm with Joelle: docs/references.md ends at [51], the wiki uses [52]-[56]. The timeline and targets come from [our goals page](https://github.com/Azrael29Joelle/Viz-AI/blob/main/docs/vision/vision-mission-values-goals.md). The 8 principles are from the lecture slides.

## AI use
Claude (Anthropic) read the lecture file and wrote this first draft on 14 Dec 2026. Each owner must check, correct and rewrite their part, then add a row to Appendix C.

## Open items
- [x] Roadmap timeline matches the goals page, which is built on Cleo's 2.4/2.5 plan (year 1 build, year 2 pilot, 3 paying hospitals by the end of year 3). KPIs linked to roadmap stages (26 Dec 2026)
- [ ] Joelle: read sections 1-3 and put them in your own words
- [ ] Hiba: check the 8 principle names against the lecture slides. Cloud carbon per 100 alerts cannot be read directly from the provider tool (monthly, 1 kg resolution [57]), so we estimate it from compute time and cost in our own log (16 Dec 2026)
- [ ] Update the TOWS slide if the team agrees that the simulation leads
