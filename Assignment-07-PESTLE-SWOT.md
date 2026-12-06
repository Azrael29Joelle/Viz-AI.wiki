# Assignment 07: PESTLE + SWOT (+ TOWS strategies)

**Lecture / file:** Strategic Planning Methods for Software Engineering Projects (SWOT, PESTLE, sustainability)  ·  **Rubric:** 3.4  ·  **Status:** Drafted
**Issues:** #19, #36-#39  ·  **Owner(s):** Joelle, Doaa, Hiba, Cleo (parts below)  ·  **Languages:** Hebrew + English

## What the lecturer asked
- **PESTLE** first (external): Political, Economic, Social, Technological, Legal, Environmental/sustainability. Every factor must lead to a question about the product.
- **SWOT**: strengths and weaknesses are internal (the product itself, compared with the main competitors). Opportunities and threats come from the PESTLE.
- **TOWS** cross-strategies: SO, ST, WO, WT.
- **Actionable steps** for the backlog, plus KPIs.
- Sustainability counts as an engineering consideration.
- "PESTLE and SWOT are not the end product. They are the basis for choosing a strategy."

## Parts (for checking and presenting)
Move your issue to *In Progress* when you start.

| Issue | Part | Who |
| --- | --- | --- |
| #36 | PESTLE: Legal + Technological; TOWS | Joelle |
| #37 | PESTLE: Political + Economic | Doaa |
| #38 | PESTLE: Social + Environmental; check the sources | Hiba |
| #39 | SWOT strengths/weaknesses vs. competitors; backlog + KPIs | Cleo |

## Our answer (in Hebrew)

<div dir="rtl">

ניתוח PESTLE ו-SWOT – No Alert Left Unanswered

ראש הצוות: ג'ואל
חברי הצוות: הבה, דועאא, קליופטרה

המיזם: תוסף ל-Viz.ai, מערכת שמזהה חשד לשבץ מוחי בסריקת CT ושולחת התראה לצוות. התוסף:
- מעביר באופן אוטומטי התראה שלא נענתה לרופא הבא ברשימת התורנים.
- מציג בלוח בקרה היכן אובדות דקות בין הגעת המטופל לטיפול.
- מדמה את בית החולים (תאום דיגיטלי) כדי לבדוק שינויים לפני שמיישמים אותם.
- מתרגם דקות שנחסכו לערך כספי (מחשבון ROI).

התהליך (לפי ההרצאה): PESTLE → הזדמנויות ואיומים → SWOT → אסטרטגיות מצלבות (TOWS) → משימות פיתוח → מדדים.

---

### שלב 1: ניתוח PESTLE (הסביבה החיצונית)

P – פוליטי (דועאא, #37)
- תמיכה ממשלתית ברפואה דיגיטלית: ב-25.3.2018 אישרה הממשלה תוכנית לאומית לקידום תחום הבריאות הדיגיטלית (כ-922 מיליון ש"ח לחמש שנים). התוכנית כוללת פיתוח תשתיות ושיתוף מאובטח של מידע רפואי [31], [32]. דוגמה: פרויקט "איתן" של משרד הבריאות, הדור הבא של מערכת "אופק", שמטרתו לשפר את העברת המידע הרפואי בין ארגוני הבריאות [35].
- רכש בבתי חולים ציבוריים: הכנסת פתרון דיגיטלי חדש לבית חולים ציבורי עשויה לדרוש אישור רכש, הקצאת תקציב, בדיקה טכנית ועמידה בנוהלי הרכש. משרד הבריאות מפרסם מכרזים פומביים לשירותים, לטובין ולמחשוב [33]. לכן תהליך הרכישה מובנה ועשוי להיות ארוך.
→ השאלה למוצר: האם נפנה לכל בית חולים בנפרד, או נחפש שיתוף פעולה עם ארגון בריאות גדול או גוף ארצי? איך נוכיח את ערך המוצר ונעמוד בדרישות הטכניות והרכש של בתי החולים?

E – כלכלי (דועאא, #37; המספרים נבדקו על ידי הבה, #38)
- תקציב ומחסור בכוח אדם: בתי חולים צריכים לאזן בין משאבים מוגבלים לבין טיפול בזמן. תקציב משרד הבריאות נקבע במסגרת תקציב המדינה [34]. זמינות הצוות וארגון התורנויות משפיעים על מהירות אישור הקבלה של התראות שבץ. לכן הפתרון צריך להיות זול, קל לשילוב ולא להוסיף עומס על הצוות.
- הערך הכלכלי של טיפול מהיר: מודל הולנדי מצא שצנתור (EVT) מוקדם יותר בדקה אחת קשור לתועלת כספית נטו (NMB) חציונית של €309 ול-1.3 ימי חיים נוספים ללא נכות, בעוד העלויות המצטברות על פני חמש שנים כמעט לא השתנו [8]. מודל אמריקאי מצא שכל 10 דקות של צנתור מוקדם יותר מעלות את ה-NMB ב-$10,593 (מנקודת המבט של מערכת הבריאות) ומוסיפות בממוצע 39 ימי חיים ללא נכות [9].
- צנתור וחיסכון לטווח ארוך: מחקר בריטי מ-2026 העריך שצנתור חוסך בממוצע £2,297 למטופל על פני חמש שנים לעומת טיפול רגיל (מערכת בריאות ורווחה) [10]. זה מראה את הערך של טיפול יעיל בשבץ, אבל זה לא חיסכון שהתוכנה שלנו יוצרת ישירות.
→ השאלה למוצר: האם מחשבון ה-ROI יכול לעזור להנהלה להעריך את הערך של קיצור עיכובים בתגובה להתראות ובטיפול, ובמקביל להביא בחשבון את עלויות ההטמעה, השילוב, ההדרכה, התחזוקה והרישוי?

S – חברתי
- מחסור בנוירולוגים: בארה"ב נמצא חוסר של כ-11% בנוירולוגים, עם תחזית לעלייה ל-16%–19% עד 2025 [18]. בצוותי שבץ זה אומר פחות רופאים תורנים, ולכן לכל התראה שלא נענתה יש מחיר גבוה יותר. (מחסור בצוות סיעודי: עדיין צריך מקור.)
- עייפות מהתראות (alarm fatigue): מטא-אנליזה של 15 מחקרים ו-4,084 אחיות טיפול נמרץ מצאה ציון ממוצע של 25.93 בעייפות מהתראות, בסולם ICU Nurses Alarm Fatigue Scale שנע בין 0 ל-52. לפי המחברים, זו רמה בינונית (21–32 נקודות), אבל יש לפרש בזהירות כי השונות בין המחקרים גבוהה מאוד (I² = 99.4%) [7]. המחקר עוסק בהתראות של מכשירי ניטור, אבל המנגנון דומה: יותר מדי התראות מובילות להתעלמות.
→ השאלה למוצר: איך נוסיף הסלמה בלי להגדיל את עומס ההתראות על הצוות?

T – טכנולוגי
- כלי AI לזיהוי שבץ כבר בשימוש ומקצרים זמני טיפול [3], [4].
- תקן HL7 FHIR מאפשר חיבור בין מערכות בית החולים.
- התראות push, ענן מאובטח וסימולציה בפייתון (DES) הן טכנולוגיות בשלות [6].
- הסלמה של התראה שלא נענתה היא כבר טכנולוגיה קיימת: פלטפורמות תקשורת קלינית כמו Spok ו-TigerConnect מעבירות התראה שלא אושרה לאדם הבא תוך זמן מוגדר [13], [14]. כלומר, ההסלמה עצמה אינה המצאה. הערך שלנו הוא בחיבור שלה להתראת AI על שבץ, ובלוח הבקרה והסימולציה שמסביב.
- מנגד, קיים איום סייבר גובר על בתי חולים.
→ השאלה למוצר: האם נוכל להתחבר לכמה מערכות התראה, ולא רק ל-Viz.ai, ומה נותן לנו יתרון על פני פלטפורמות התקשורת הקיימות?

L – משפטי
- פרטיות:
  - בישראל נכנס לתוקף ב-14.8.2025 תיקון 13 לחוק הגנת הפרטיות. מידע רפואי מוגדר בו "מידע בעל רגישות מיוחדת", ומאגר שמעבד מידע כזה עשוי לחייב מינוי ממונה הגנת פרטיות [15].
  - בארה"ב חל HIPAA, ובאירופה GDPR.
- רגולציה על תוכנה רפואית:
  - ב-FDA, מערכת שמעבירה התראות לאנשי צוות כ"התראה משנית" כבר אושרה כמכשיר רפואי Class II. דוגמה: TigerConnect Alarm Management, שאושרה ב-30.9.2025 (K243270) כ"מנגנון העברה מקביל ועודף" שאינו מחליף את ההתראה של המכשיר הראשי [14].
  - לכן סביר שגם התוסף שלנו ייבחן כמכשיר רפואי, ולא רק כאפליקציית מסרים.
  - הנחיית ה-FDA לתוכנות תומכות החלטה (CDS) פורסמה בגרסה סופית מעודכנת בינואר 2026 (6.1, ופורסמה מחדש ב-29.1) והחליפה את גרסת 2022 [36]. היא עוסקת בתוכנה שממליצה לרופא על החלטה. התוסף שלנו לא ממליץ על טיפול אלא מעביר התראה, ולכן הדוגמה הקרובה יותר היא מסלול ה-Class II של TigerConnect [14].
  - בישראל, אמ"ר (אגף המכשור הרפואי במשרד הבריאות) מטפל ברישום. אין בחוק הגדרה נפרדת לתוכנה רפואית, והיא נחשבת מכשיר לפי ייעודה. לפי מקורות ייעוץ, הרישום נשען בדרך כלל על אישור קודם במדינת ייחוס (ארה"ב, אירופה, קנדה, אוסטרליה) [37]. לכן הסדר הסביר: FDA או CE קודם, ואז אמ"ר.
- ה-EU AI Act חל על מערכות AI כמו Viz.ai עצמה. לפי דיווחים, חבילת ה-Digital Omnibus דחתה את חובות "סיכון גבוה" למוצרים כמו מכשירים רפואיים ל-2.8.2028 [16]. לאמת מול הנוסח הרשמי.
- פטנטים: רעיון ההסלמה (טיימר והעברה לרופא שני) מופיע בפטנט של Baxter מ-2002–2003 (US 8,775,196) [17]. Google Patents מסמן אותו כפקע (Expired – Fee Related, 2026), ויש פרסומים ישנים נוספים על אותו רעיון. תביעה 1 צרה: היא דורשת מכשיר רפואי (משאבה) ששולח התראה, מסך רשימת מטופלים עם קישורים צבעוניים לפרטי התראת המשאבה, ורק אז טיימר שמעביר לרופא שני ושומר את ההתראה אצל הראשון [17]. התוסף שלנו מקבל התראת AI על סריקת CT ולא התראת משאבה, ולכן נראה רחוק מהתביעה. ההסלמה הבסיסית נראית חופשית לשימוש, אבל ההכרעה הסופית היא של עורך פטנטים.
→ השאלה למוצר: איך נגדיר את המערכת כהתראה משנית שאינה מחליפה את Viz.ai ואינה מקבלת החלטה רפואית, ומה מסלול האישור שנצטרך?

E – סביבתי / קיימות
- מערכת הבריאות אחראית לכ-4.4% מפליטות גזי החממה בעולם, ודיגיטציה מוסיפה צריכת אנרגיה משלה (שרתים, אחסון, עיבוד) [19]. לכן יש דרישה גוברת ל-Green IT ולמדידת צריכת האנרגיה של מערכות ענן.
- קיימות חברתית: כל 10 דקות של טיפול מוקדם יותר מוסיפות בממוצע 39 ימי חיים ללא נכות [9]. פחות נכות פירושה פחות אשפוז ממושך ופחות עומס על המערכת.
→ השאלה למוצר: איך נבנה מערכת קלה וחסכונית (מבוססת אירועים, בלי polling, שומרת רק חותמות זמן)?

---

### שלב 2: מטריצת SWOT

**השוואה למתחרים לפי תיעוד ציבורי**

| מתחרה | התראות | הודעות לצוות | הסלמה אוטומטית ללא אישור קבלה | לוח בקרה / אנליטיקה |
| --- | --- | --- | --- | --- |
| Viz.ai | התראות על חשד לשבץ | הודעות אישיות וקבוצתיות | לא אומת | Viz Analytics למדדי תוכנית השבץ |
| RapidAI | התראות בזמן אמת על מקרים חדשים | הודעות בתוך האפליקציה | לא אומת | RapidAI Insights למדדים תפעוליים וקליניים |
| Brainomix | התראות לנייד על חשד לחסימת כלי דם גדול או לדימום תוך־גולגולתי | צ׳אט לפי מקרה | לא אומת | Brainomix 360 Vantage למדדים ברמת הרשת |
| Aidoc | התראות לצוות במסגרת פתרון השבץ | תקשורת ותיאום בין צוותים בנייד ובמחשב | לא אומת | Aidoc Analytics למדדי שימוש וביצועי AI |

בטבלה, הסלמה אוטומטית פירושה העברת התראת שבץ לגורם הבא בסבב הכוננות כאשר לא התקבל אישור מפורש בתוך פרק זמן מוגדר. הסימון ״לא אומת״ מתייחס לתיעוד הציבורי שנבדק. יכולת זו עדיין טעונה אימות מול הספקים, ובפרט מול Viz.ai (Issue #11).

**מקורות לטבלה (קליופטרה, #39)**

- Viz.ai: התראות והודעות לצוות [20], Viz Analytics [21].
- RapidAI: Rapid Workflow for Stroke ו־RapidAI Insights [22].
- Brainomix: התראות לנייד [23], צ׳אט לפי מקרה [24], Vantage Analytics [25].
- Aidoc: התראות שבץ [26], תקשורת ותיאום צוות [27], Aidoc Analytics [28].

**S – חוזקות (פנימי)**

1. **מיקוד באישור קבלה של התראות שבץ.** התוסף מתוכנן להעביר התראה דחופה לגורם הבא בסבב הכוננות כאשר לא התקבל אישור בזמן. Spok ו־TigerConnect כבר מתעדות מנגנוני הסלמה אוטומטיים. הבידול המוצע הוא החיבור בין הסלמת התראת שבץ, מעקב אחר זמני אישור הקבלה וסימולציה של כללי ניתוב [29], [30].
2. **שילוב של ארבע יכולות בתהליך אחד.** ההסלמה ולוח הבקרה מאפשרים לעקוב אחר התראות שלא אושרו. התאום הדיגיטלי מאפשר להשוות כללי ניתוב, ומחשבון ה־ROI מציג אומדן כלכלי לפי הנחות מפורשות.
3. **אפשרות לבחון את התהליך בסימולציה.** סימולציית אירועים בדידים שימשה למידול תהליכי טיפול בשבץ: במרכז שבץ בקנדה, שילוב של תשעה שינויים בתהליך קיצר בסימולציה את הזמן מהדלת למחט מ-39.4 ל-23.0 דקות [6]. נשתמש בה כדי להשוות כללי הסלמה על נתונים סינתטיים.
4. **אב־טיפוס מבוסס תוכנה.** אפשר להדגים את התהליך באמצעות מקור התראות מדומה, ללא רכישת חומרה ייעודית.

**W – חולשות (פנימי)**

1. אין בצוות מומחה קליני או מומחה רגולציה.
2. אין עדיין בית חולים שותף או נתוני אמת. הבדיקות הראשונות יתבססו על נתונים סינתטיים.
3. חיבור לסביבת אמת תלוי בגישה לממשקי הספקים ובתמיכתם באירועי התראה ואישור קבלה. הגישה והיכולות האלה טרם אומתו.
4. לצוות הסטודנטים משאבי פיתוח מוגבלים ואין עדיין מימון לפיילוט.
5. הערכת הבידול מבוססת על תיעוד ציבורי. נדרש אימות ישיר של יכולות המתחרים ושל ההגדרות הזמינות לבתי חולים.


O – הזדמנויות (חיצוני, מתוך ה-PESTLE)
1. (E) לחץ תקציבי: בתי חולים מחפשים כלים שחוסכים זמן וכסף [8]–[10].
2. (T) אימוץ מהיר של כלי AI ותקן FHIR שמקל על חיבור.
3. (P) מדיניות לקידום רפואה דיגיטלית [31] ומדדי איכות לזמני טיפול [12].
4. (S) מודעות גוברת לעייפות מהתראות: יש ביקוש להתראות חכמות ולא רק ליותר התראות [7].

T – איומים (חיצוני, מתוך ה-PESTLE)
1. Viz.ai, RapidAI, Brainomix ו-Aidoc יכולות להוסיף הסלמה בעצמן.
2. (T) פלטפורמות תקשורת קלינית (Spok, TigerConnect, Vocera של Stryker) כבר מסלימות התראות שלא נענו, וכבר מותקנות בבתי חולים רבים [13], [14].
3. (L) סביר שנידרש לאישור FDA כמכשיר Class II, כמו מערכות העברת התראות דומות [14], ולעמוד בתיקון 13 לחוק הפרטיות [15]. זה יאט את הכניסה לשוק ויעלה את העלות.
4. (L) פטנטים: הפטנט הבסיסי (US 8,775,196) מסומן כפקע [17], אבל ייתכנו פטנטים חדשים יותר על מימושים ספציפיים.
5. (S) עייפות מהתראות: אם ההסלמה לא תכוונן נכון, היא תוסיף רעש [7].
6. (P/E) רכש איטי בבתי חולים ציבוריים [33].
7. (T) מתקפות סייבר על בתי חולים.

---

### מטריצת TOWS – אסטרטגיות מצלבות

SO – אסטרטגיית צמיחה (חוזקות × הזדמנויות)
נשתמש במחשבון ה-ROI ובתאום הדיגיטלי כדי להראות להנהלה, לפני הרכישה, כמה דקות וכמה כסף ייחסכו. כך נענה על הלחץ התקציבי (O1) בעזרת השילוב הייחודי שלנו (S2).

ST – אסטרטגיית חסינות (חוזקות × איומים)
נבנה את המוצר כשכבה ניטרלית שמתחברת דרך FHIR לכל מערכת התראה (Viz.ai, RapidAI ועוד), ולא רק ל-Viz.ai. מול פלטפורמות התקשורת (T2) לא נתחרה על שליחת ההודעה עצמה. נוכל להשתמש בהן כערוץ המסירה, ולהתמקד במה שאין להן:
- ציר זמן של שבץ
- לוח בקרה
- תאום דיגיטלי
- ROI

כך, גם אם מתחרה יוסיף הסלמה משלו (T1, T2), הערך שלנו נשאר. במקביל נאמת שהפטנט פקע ונבקש בדיקת פטנטים מקצועית (T4).

WO – אסטרטגיית שיפור (חולשות × הזדמנויות)
נתגבר על היעדר מומחיות ונתונים (W1, W2) בשיתוף פעולה עם מרכזי חדשנות בבתי חולים ועם רכזי שבץ. נתחיל בפיילוט על נתונים סינתטיים ובסימולציה, ונעבור לנתונים אמיתיים רק אחרי אישור.

WT – אסטרטגיית הגנה (חולשות × איומים)
כדי לצמצם סיכון רגולטורי בלי מומחה בצוות (W1 × T3), הגרסה הראשונה תוגדר כ"התראה משנית", בדומה למערכות שכבר אושרו [14]:
- היא לא מחליפה את ההתראה של Viz.ai ולא משנה אותה.
- היא לא מאבחנת ולא ממליצה על טיפול, וההחלטה הרפואית נשארת אצל הרופא.
- היא שומרת רק חותמות זמן ותפקידים, בלי תמונות ובלי פרטי מטופל.
- לפני הפיילוט נתייעץ עם יועץ רגולציה על מסלול האישור (FDA, אמ"ר בישראל, CE באירופה) ועל הדרישות של תיקון 13.

---

### שלב 3: תובנות יישומיות (משימות ל-Backlog)

| עדיפות | משימה | תנאי השלמה |
| --- | --- | --- |
| 1 | להגדיר פורמט אירועים אחיד ולבנות מתאם למקור התראות מדומה (ST). לבדוק מול הספקים אילו אירועי התראה ואישור קבלה זמינים בממשק שלהם והאם הוא תומך ב־FHIR. | האב־טיפוס קולט התראה ואישור קבלה ומקשר ביניהם לפי מזהה אירוע פנימי. |
| 2 | לבנות מנגנון הסלמה להתראות דחופות עם זמן המתנה וסדר כוננות ניתנים להגדרה, מניעת כפילויות ותיעוד כשלי מסירה (T5). | בסימולציה, אישור בזמן מבטל את ההסלמה. אם לא מתקבל אישור בזמן, ההתראה מועברת פעם אחת לגורם הבא לפי סדר הכוננות. |
| 3 | ליישם פרטיות כברירת מחדל באמצעות תיעוד מינימלי של מזהה אירוע פנימי, חותמות זמן, תפקיד וסטטוס, לצד הצפנה ובקרת גישה (WT). | ניתן לחשב את המדדים מיומן האירועים הסינתטי, ללא שמירת תמונות או פרטי זיהוי של מטופלים. |
| 4 | לבנות עיבוד מבוסס אירועים, לוח בקרה וסימולציה להשוואת תרחיש בסיס לתרחיש עם הסלמה (S2, קיימות). | שני התרחישים משתמשים באותם נתונים סינתטיים. לוח הבקרה מציג את זמני אישור הקבלה ואת עומס ההודעות בכל תרחיש. |
| 5 | להכין דוח ROI ראשוני לפי תרחישים (SO). | הדוח מציג את השינוי בזמני אישור הקבלה שנמדד בסימולציה ומפרט את ההנחות שעליהן מבוסס האומדן הכספי. |

**מדדים לבדיקה (KPIs)**

| מדד | אופן המדידה |
| --- | --- |
| שיעור אישור קבלה בתוך X דקות | מספר ההתראות הדחופות שאושרו במפורש בתוך X דקות ממועד הקליטה, חלקי כלל ההתראות הדחופות שנקלטו. את X קובעים לפני הרצת הסימולציה. |
| זמן עד אישור קבלה | החציון ואחוזון 90 של הזמן מהקליטה ועד האישור בקרב ההתראות שאושרו. בנוסף, מדווחים על שיעור ההתראות שנותרו ללא אישור בתום חלון המדידה. |
| עומס הודעות | מספר ההודעות הכולל לצוות ומספר הודעות ההסלמה, לכל 100 התראות דחופות ובכל משמרת. משווים את התוצאות בין שני התרחישים. |
| התקדמות לפיילוט | מספר בתי החולים שבהם החל פיילוט בפועל. |

המסקנה היישומית היא להתחיל באב־טיפוס להסלמת התראות דחופות שלא אושרו בזמן. בסימולציה נבדוק אם ההסלמה משפרת את שיעור אישורי הקבלה בזמן וכמה הודעות נוספות היא מוסיפה לצוות.

---

מקורות (IEEE, לפי המספור הקבוע של הצוות ב-docs/references.md)
[3] Sarhan et al., Transl. Stroke Res., 2025.
[4] Elijovich et al., J. NeuroInterv. Surg., 2022.
[6] Koca et al., J. Neurol. Sci., 2024.
[7] Wang et al., Intensive Crit. Care Nurs., 2026.
[8] van Voorst et al., J. NeuroInterv. Surg., 2021.
[9] Kunz et al., Neurology, 2020.
[10] Balami et al., J. Stroke Cerebrovasc. Dis., 2026.
[12] Fonarow et al., JAMA, 2014.
[13] Spok, "Clinical alerting software," product page. Available: https://resources.spok.com/clinical-alerting (vendor source).
[14] U.S. FDA, 510(k) K243270, "TigerConnect Alarm Management," Class II, 21 CFR 870.2300, Sept. 30, 2025. Available: https://www.accessdata.fda.gov/cdrh_docs/pdf24/K243270.pdf
[15] Library of Congress, "Israel: Amendment to Privacy Protection Law goes into effect," Global Legal Monitor, Nov. 17, 2025. Available: https://www.loc.gov/item/global-legal-monitor/2025-11-17/israel-amendment-to-privacy-protection-law-goes-into-effect/
[16] Gibson Dunn, "EU AI Act Omnibus Agreement: Postponed high-risk deadlines," 2026. Available: https://www.gibsondunn.com/eu-ai-act-omnibus-agreement (law-firm summary; verify in the Official Journal).
[17] Baxter International Inc., "System and method for notification and escalation of medical data," U.S. Patent 8,775,196 B2, Jul. 8, 2014. Available: https://patents.google.com/patent/US8775196B2/en
[18] T. M. Dall et al., "Supply and demand analysis of the current and future US neurology workforce," Neurology, vol. 81, no. 5, pp. 470–478, 2013, doi: 10.1212/WNL.0b013e318294b1cf.
[19] Nissinen et al., "The climate impacts of healthcare digitalization: A scoping review," Digital Health, vol. 11, 2025, doi: 10.1177/20552076251364666.
[20]–[30] מקורות המתחרים (Viz.ai, RapidAI, Brainomix, Aidoc, Spok, TigerConnect), הרשימה המלאה ב-docs/references.md.
[31] Israeli Ministry of Health, "The Government has Approved a National Program for Promoting the Digital Health Field," Mar. 25, 2018. Available: https://www.gov.il/en/pages/25032018_2
[32] Government of Israel, "The National Digital Program of the Government of Israel," 2017, sec. "Improve Health by Digital Means."
[33] Israeli Ministry of Health, "Tenders." Available: https://www.gov.il/he/departments/topics/tenders-sub
[34] Israeli Ministry of Health, "Ministry of Health Budget Proposal for 2026."
[35] MobiHealthNews, "A 'gold mine' of data is driving Israel's billion-shekel bet on digital health," 2018. Available: https://www.mobihealthnews.com/content/gold-mine-data-driving-israels-billion-shekel-bet-digital-health
[36] U.S. FDA, "Clinical Decision Support Software: Guidance for Industry and FDA Staff," final guidance, Jan. 2026. Available: https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
[37] Emergo by UL, "Medical device registration and approval in Israel" (consultancy source; check AMAR's own pages). Available: https://www.emergobyul.com/services/medical-device-registration-and-approval-israel


</div>

## Our answer (in English)

**PESTLE and SWOT analysis: No Alert Left Unanswered**
Team leader: Joelle · Team members: Hiba, Doaa, Cleopatra

**The venture:** an add-on to Viz.ai, a system that detects a suspected stroke on a CT scan and alerts the team. The add-on:
- automatically passes an unanswered alert to the next doctor on the on-call list
- shows on a dashboard where minutes are lost between the patient's arrival and treatment
- simulates the hospital (a digital twin) to test changes before they are made
- turns the minutes saved into money (an ROI calculator)

**The process (from the lecture):** PESTLE → opportunities and threats → SWOT → TOWS cross-strategies → development tasks → KPIs.

### Step 1: PESTLE (the external environment)

**P – Political (Doaa, #37)**
- **Government support for digital health:** on 25 March 2018 the government approved a national program to promote digital health (about NIS 922 million over five years). It includes building infrastructure and the secure sharing of medical data [31], [32]. One example is the Ministry of Health's EITAN project, the next generation of the OFEK system, which aims to improve how medical data moves between healthcare organizations [35].
- **Public hospital procurement:** bringing a new digital solution into a public hospital may need procurement approval, a budget, a technical review and compliance with purchasing rules. The Ministry of Health publishes public tenders for services, goods and computing [33], so buying is structured and can be slow.
- → **Question for the product:** do we approach each hospital separately, or look for a partnership with a large health organization or national body? How do we prove the product's value and meet hospitals' technical and procurement requirements?

**E – Economic (Doaa, #37; figures checked by Hiba, #38)**
- **Budget and staffing:** hospitals must balance limited resources against timely care. The Ministry of Health budget is set within the state budget [34]. Staff availability and how on-call teams are organized affect how quickly stroke alerts are acknowledged. The solution must therefore be affordable, easy to integrate and must not add to the staff's workload.
- **The value of faster treatment:** a Dutch model found that endovascular treatment (EVT) one minute earlier was linked to a median net monetary benefit (NMB) of €309 and 1.3 extra days of disability-free life, while five-year costs stayed about the same [8]. A US model found that every 10 minutes of earlier thrombectomy raised NMB by $10,593 (healthcare perspective) and added on average 39 days of disability-free life [9].
- **Thrombectomy and long-term savings:** a 2026 UK study estimated average savings of £2,297 per patient over five years with thrombectomy compared with standard care (health and social care perspective) [10]. This shows the value of effective stroke treatment, but it is not a saving our software creates directly.
- → **Question for the product:** can the ROI calculator help managers estimate the value of shorter alert-response and treatment delays, while also counting the costs of implementation, integration, training, maintenance and licensing?

**S – Social (Hiba, #38)**
- **Neurologist shortage:** a US study found a shortfall of about 11% in neurologists, projected to grow to 16%–19% by 2025 [18]. For stroke teams this means fewer doctors on call, so every unanswered alert costs more. (Nursing shortage: a source is still needed.)
- **Alarm fatigue:** a meta-analysis of 15 studies and 4,084 ICU nurses found a mean alarm-fatigue score of 25.93 on the ICU Nurses Alarm Fatigue Scale (range 0–52). The authors call this a moderate level (21–32 points), but warn it should be read with caution because the studies differ very widely (I² = 99.4%) [7]. The study is about monitor alarms, but the mechanism is similar: too many alerts lead to alerts being ignored.
- → **Question for the product:** how do we add escalation without increasing the alert load on staff?

**T – Technological (Joelle, #36)**
- AI tools for stroke detection are already in use and shorten treatment times [3], [4].
- The HL7 FHIR standard lets hospital systems connect.
- Push notifications, secure cloud and discrete-event simulation (DES) in Python are mature technologies [6].
- Escalating an unanswered alert already exists: clinical communication platforms such as Spok and TigerConnect pass an unacknowledged alert to the next person after a set time [13], [14]. So escalation itself is not an invention. Our value is in connecting it to the AI stroke alert, and in the dashboard and simulation around it.
- Cyber threats against hospitals are growing.
- → **Question for the product:** can we connect to several alert systems, not only Viz.ai, and what advantage do we have over the existing communication platforms?

**L – Legal (Joelle, #36)**
- **Privacy:**
  - Israel's Amendment 13 to the Privacy Protection Law took effect on 14 Aug 2025. Medical data is "information of special sensitivity", and a database that processes it may need a privacy protection officer [15].
  - HIPAA applies in the US, GDPR in Europe.
- **Medical software regulation:**
  - The FDA has already cleared a system that forwards alerts to staff as a "secondary alert" as a Class II medical device: TigerConnect Alarm Management, cleared 30 Sept 2025 (K243270) as a "parallel, redundant forwarding mechanism" that does not replace the primary device's alarm [14].
  - So our add-on will likely be treated as a medical device, not just a messaging app.
  - The FDA guidance on clinical decision support (CDS) software was re-issued as a revised final version in January 2026 (6 Jan, re-issued 29 Jan), replacing the 2022 version [36]. It covers software that recommends a decision to a clinician. Our add-on does not recommend treatment; it forwards an alert, so the closer precedent is the TigerConnect Class II route [14].
  - In Israel, registration goes through AMAR (the Ministry of Health medical device division). Israeli law has no separate definition for medical software; it counts as a device by its intended use. According to consultancy sources, registration usually relies on a prior approval in a reference country (US, EU, Canada, Australia) [37]. So the likely order is FDA or CE first, then AMAR.
- The EU AI Act applies to AI systems such as Viz.ai itself. Reportedly, the Digital Omnibus package moved the "high-risk" obligations for products such as medical devices to 2 Aug 2028 [16]. To be checked against the official text.
- **Patents:** the escalation idea (a timer, then forwarding to a second doctor) appears in a Baxter patent filed in 2002–2003 (US 8,775,196) [17]. Google Patents lists it as expired (Expired – Fee Related, 2026), and there are other old publications on the same idea. Claim 1 is narrow: it requires a medical device (an infusion pump) sending the alarm, a patient-list screen with colour-coded links to pump alarm details, and then a timer that escalates to a second clinician while keeping the alert with the first [17]. Our add-on takes an AI alert on a CT scan, not a pump alarm, so it looks far from this claim. Basic escalation looks free to use, but the final call belongs to a patent attorney.
- → **Question for the product:** how do we define the system as a secondary alert that does not replace Viz.ai and makes no medical decision, and which approval route will we need?

**E – Environmental / sustainability (Hiba, #38)**
- Healthcare causes about 4.4% of global greenhouse-gas emissions, and digitalization adds its own energy use (servers, storage, processing) [19]. There is growing demand for Green IT and for measuring the energy use of cloud systems.
- **Social sustainability:** every 10 minutes of earlier treatment adds on average 39 days of disability-free life [9]. Less disability means fewer long hospital stays and less load on the system.
- → **Question for the product:** how do we build a light, efficient system (event-driven, no polling, storing only timestamps)?

### Step 2: SWOT matrix

**Competitor comparison from public documentation (Cleo, #39)**

| Competitor | Alerts | Team messaging | Automatic escalation without acknowledgement | Dashboard / analytics |
| --- | --- | --- | --- | --- |
| Viz.ai | Suspected-stroke alerts [20] | Direct and group messages [20] | Not verified | Viz Analytics for stroke program metrics [21] |
| RapidAI | Real-time alerts on new cases [22] | In-app messaging [22] | Not verified | RapidAI Insights for operational and clinical metrics [22] |
| Brainomix | Mobile alerts for suspected large vessel occlusion or intracranial haemorrhage [23] | Case-based chat [24] | Not verified | Brainomix 360 Vantage for network-level metrics [25] |
| Aidoc | Team alerts within the stroke solution [26] | Cross-team communication on mobile and desktop [27] | Not verified | Aidoc Analytics for usage and AI performance [28] |

In the table, automatic escalation means passing a stroke alert to the next person on call when no explicit acknowledgement arrives within a set time. "Not verified" refers to the public documentation we checked. This still has to be confirmed with the vendors, especially Viz.ai (issue #11).

**S – Strengths (internal)**
1. **Focus on acknowledgement of stroke alerts.** The add-on is designed to pass an urgent alert to the next person on call when it is not acknowledged in time. Spok and TigerConnect already document automatic escalation. Our proposed difference is connecting stroke-alert escalation, tracking of acknowledgement times, and simulation of routing rules [29], [30].
2. **Four capabilities in one workflow.** Escalation and the dashboard track unacknowledged alerts, the digital twin compares routing rules, and the ROI calculator gives a financial estimate based on stated assumptions.
3. **The process can be tested in simulation.** Discrete-event simulation has been used to model stroke care: at a Canadian stroke center, combining nine process changes cut simulated door-to-needle time from 39.4 to 23.0 minutes [6]. We will use it to compare escalation rules on synthetic data.
4. **Software-only prototype.** The workflow can be shown with a simulated alert source, without buying hardware.

**W – Weaknesses (internal)**
1. No clinical or regulatory expert on the team.
2. No partner hospital or real data yet. First tests will use synthetic data.
3. Connecting to a live environment depends on access to the vendors' interfaces and on their support for alert and acknowledgement events. This access and these capabilities are not yet verified.
4. As a student team, development resources are limited and there is no pilot funding yet.
5. Our assessment of the difference is based on public documentation. Competitor capabilities and hospital settings must be verified directly.

**O – Opportunities (external, from the PESTLE)**
1. (E) Budget pressure: hospitals look for tools that save time and money [8]–[10].
2. (T) Fast adoption of AI tools, and FHIR makes integration easier.
3. (P) Policy that promotes digital health [31], and quality metrics for treatment times [12].
4. (S) Growing awareness of alarm fatigue: demand for smarter alerts, not just more alerts [7].

**T – Threats (external, from the PESTLE)**
1. Viz.ai, RapidAI, Brainomix and Aidoc could add escalation themselves.
2. (T) Clinical communication platforms (Spok, TigerConnect, Stryker's Vocera) already escalate unanswered alerts and are already installed in many hospitals [13], [14].
3. (L) We will likely need FDA clearance as a Class II device, like similar alert-forwarding systems [14], and must comply with Amendment 13 [15]. This slows market entry and raises costs.
4. (L) Patents: the basic patent (US 8,775,196) is listed as expired [17], but newer patents on specific implementations may exist.
5. (S) Alarm fatigue: badly tuned escalation adds noise [7].
6. (P/E) Slow procurement in public hospitals [33].
7. (T) Cyber attacks on hospitals.

### TOWS matrix: cross-strategies

- **SO, growth (strengths × opportunities):** use the ROI calculator and the digital twin to show management, before purchase, how many minutes and how much money will be saved. This answers the budget pressure (O1) with our unique combination (S2).
- **ST, resilience (strengths × threats):** build the product as a neutral layer that connects through FHIR to any alert system (Viz.ai, RapidAI and others), not only Viz.ai. Against the communication platforms (T2) we will not compete on sending the message itself. We can use them as the delivery channel and focus on what they lack: the stroke timeline, the dashboard, the digital twin and ROI. So even if a competitor adds its own escalation (T1, T2), our value remains. In parallel we will confirm the patent has expired and ask for a professional patent review (T4).
- **WO, improvement (weaknesses × opportunities):** overcome the lack of expertise and data (W1, W2) by partnering with hospital innovation centers and stroke coordinators. Start with a pilot on synthetic data and simulation, and move to real data only after approval.
- **WT, defence (weaknesses × threats):** to reduce regulatory risk without an expert on the team (W1 × T3), version 1 will be defined as a "secondary alert", like systems already cleared [14]:
  - It does not replace or change the Viz.ai alert.
  - It does not diagnose or recommend treatment; the medical decision stays with the doctor.
  - It stores only timestamps and roles, with no images and no patient details.
  - Before the pilot we will consult a regulatory adviser on the approval route (FDA, AMAR in Israel, CE in Europe) and on Amendment 13 requirements.

### Step 3: Actionable steps (backlog)

| Priority | Task | Done when |
| --- | --- | --- |
| 1 | Define a common event format and build an adapter for a simulated alert source (ST). Check with vendors which alert and acknowledgement events their interfaces expose and whether they support FHIR. | The prototype receives an alert and an acknowledgement and links them by an internal event ID. |
| 2 | Build escalation for urgent alerts with a configurable wait time and on-call order, duplicate prevention and logging of delivery failures (T5). | In simulation, a timely acknowledgement cancels escalation. Without one, the alert is passed once to the next person in the on-call order. |
| 3 | Privacy by default: log only an internal event ID, timestamps, role and status, with encryption and access control (WT). | The KPIs can be computed from the synthetic event log without storing images or patient identifiers. |
| 4 | Build event-driven processing, a dashboard and a simulation comparing a baseline scenario with an escalation scenario (S2, sustainability). | Both scenarios use the same synthetic data. The dashboard shows acknowledgement times and message load for each. |
| 5 | Prepare a first scenario-based ROI report (SO). | The report shows the change in acknowledgement times measured in simulation and lists the assumptions behind the financial estimate. |

**KPIs**

| KPI | How it is measured |
| --- | --- |
| Acknowledgement rate within X minutes | Urgent alerts explicitly acknowledged within X minutes of receipt, divided by all urgent alerts received. X is set before the simulation runs. |
| Time to acknowledgement | Median and 90th percentile of time from receipt to acknowledgement among acknowledged alerts, plus the share still unacknowledged at the end of the measurement window. |
| Message load | Total messages to staff and escalation messages, per 100 urgent alerts and per shift, compared between the two scenarios. |
| Progress to pilot | Number of hospitals where a pilot has actually started. |

**Conclusion:** start with a prototype that escalates urgent alerts not acknowledged in time. In simulation we will test whether escalation improves the on-time acknowledgement rate and how many extra messages it adds for staff.

**References:** the same IEEE numbering as the Hebrew list above and `docs/references.md` in the repo ([3]–[37]).

## AI use
Claude (Anthropic) drafted this from the lecture file and our research; the team reviews it. Add a row to Appendix C.
ChatGPT (OpenAI) helped review public competitor documentation and draft the SWOT strengths and weaknesses, backlog tasks, and KPIs for issue #39.

## Open items
- [x] All four parts are in (2026-12-06): #36 Joelle, #37 Doaa (moved from the issue comment into Hebrew + English), #38 Hiba, #39 Cleo. The page now has a full English version under the Hebrew one.
- [x] Competitor links now use the shared IEEE numbers [20]-[30]; Israeli policy sources [31]-[35] added (EITAN: [35])
- [x] Wang 2026 [7] full text checked (2026-12-06): 25.93 (95% CI 24.38–27.48) on the ICU Nurses Alarm Fatigue Scale, 0–52, "moderate" (21–32); I² = 99.4%
- [x] Koca 2024 [6] full text checked (2026-12-06): in the simulation, all nine process changes combined cut door-to-needle time from 39.36 to 23.00 min (42%, p < 0.001, p. 5); the best single change gave 39.36 to 34.84 min. These are simulated results for one Canadian stroke center, not real patients.
- [x] #36: claim 1 of US 8,775,196 read (2026-12-06, Google Patents): narrow, pump alarm + patient list UI + timer escalation; status "Expired - Fee Related, expires 2026-02-25"
- [x] #36: 2026 FDA CDS guidance and the AMAR route checked (2026-12-06), refs [36]-[37]. AMAR's own guidance for software still to be read before a real filing
- [ ] A source for the nursing shortage (S)
- [x] #38 (Hiba): S + E revised; sources [3], [4], [6]-[10], [12] checked (2026-11-29). Results in the #38 comment. Still open: Koca combined DNT (23.0 min) in the full text, the scale behind Wang's 25.93, authors of [19], a source for the nursing shortage
- [x] Issue #11 checked against public sources (2026-11-29): no escalation feature found; Baxter patent US 8,775,196 listed as expired. Still to confirm with Viz.ai / USPTO
- [ ] Turn it into 1-2 slides for Midterm 2