# תזמור
מה קורה כשמשימה גדולה מכדי לפתור בקריאה אחת? שמים מנהל בין המשימה לבין הכלים.

## מה תדע בסוף
תדע להסביר מה עושה orchestrator בלולאת סוכן, ולממש תזמור בסיסי עם שני כלים ו-checkpoint פשוט.

## האינטואיציה
חשוב על מנהל אתר בנייה. הוא לא בונה בעצמו: הוא קורא לאינסטלטור, לחשמלאי ולמסגר, בוחר מי הולך קודם, ומוודא שכל אחד סיים לפני שהבא נכנס. אם האינסטלטור נפל חולה, המנהל מחליף אותו, לא מורה לכל הצוות להתחיל מחדש.

**Orchestrator, מנהל תזמור** הוא בדיוק אותו מנהל, רק ב-code: הוא מקבל מטרה, שובר אותה לשלבים, מכוון כל שלב לכלי הנכון, אוסף תוצאות ומחליט מה הלאה.

## ההגדרות המדויקות
**Orchestration, תזמור** היא הקואורדינציה של כלים, סוכנים ופונקציות כדי להגיע למטרה שדורשת יותר מצעד אחד. שלושה מרכיבים מגדירים כל orchestrator:

1. **Routing, ניתוב** - להחליט איזה כלי או sub-agent מטפל בכל תת-משימה. בדרך כלל LLM מחליט; לפעמים if-else פשוט עדיף.
2. **Sequencing + Parallelism, סידור וקבילות** - אלו שלבים תלויים זה בזה (חייבים לרוץ בסדר) ואלו עצמאיים (יכולים לרוץ ביחד).
3. **Checkpoint, נקודת שמירה** - שמירת ה-state אחרי כל שלב. אם תהליך נפסק באמצע, הוא ממשיך מהנקודה האחרונה, לא מההתחלה.

הלולאה הבסיסית נראית כך:

```
goal → plan → [step1 → step2 → ... → stepN] → answer
         ↑ LLM decides each routing        ↑ aggregate results
```

כל step הוא: LLM בוחר כלי → code מריץ → תוצאה חוזרת לה-messages → LLM מחליט אם סיים.

## דוגמה מחושבת
משימה: "תסכם את הדיון ב-GitHub issue #42 ושלח מייל לצוות."

**שלב 1 - ניתוב:** LLM מזהה שצריך: (א) לקרוא את ה-issue, (ב) לסכם, (ג) לשלוח מייל. שלב (ב) תלוי ב-(א); שלב (ג) תלוי ב-(ב).

**שלב 2 - ביצוע:**
```python
result_a = github_tool.get_issue(42)          # tool call 1
checkpoint.save({"step": "a", "data": result_a})

result_b = llm.summarize(result_a)            # LLM call (no tool)
checkpoint.save({"step": "b", "data": result_b})

result_c = email_tool.send(to="team@co.com",  # tool call 2
                           body=result_b)
```

**מה קנינו:** אם השרת נפל אחרי שמירת step "b", ה-orchestrator מתעורר, קורא את ה-checkpoint, ומדלג ישר לשליחת המייל. ללא checkpoint, כל הרצף מתחיל מחדש.

## המקרה שמפיל את האינטואיציה
נדמה שה-LLM הוא המנהל, כי הוא "חושב" ו"מחליט". אבל הלולאה עצמה כתובה ב-code, לא נמצאת בתוך המודל. אם ה-orchestrator קורס, המודל לא יודע להמשיך לבד: אין לו גישה ל-checkpoint, אין לו לולאה, אין לו יכולת לקרוא כלים מחוץ לסשן.

**הכלל:** ה-LLM מחליט מה, ה-code מחליט איך. routing הוא של המודל; execution, error handling ו-state management הם של ה-orchestrator.

## טעויות נפוצות
1. **שמים את כל הלוגיקה ב-system prompt.** הורות כמו "אם כלי X נכשל, נסה Y" ב-system prompt לא מהימנות: המודל יכול להתעלם מהן תחת לחץ של הקשר ארוך. הורות כאלה שייכות ל-code.
2. **לא שומרים checkpoint.** אפשר לחיות בלי checkpoint בתהליכים קצרים. ברגע שתהליך לוקח מעל 30 שניות או עולה על 10 כלים, חוסר ב-checkpoint הופך ל-bug.
3. **מקבילים שלבים שתלויים זה בזה.** שני tool calls שרצים ביחד חוסכים זמן, אבל אם שלב B צריך את התוצאה של שלב A, הם לא יכולים לרוץ ביחד.
4. **orchestrator שמחזיר ל-LLM כל תוצאה מלאה.** תוצאת API ארוכה (100KB HTML) שנכנסת לה-messages context מכלה tokens ומאטה. ה-orchestrator מסנן ומסכם לפני שמחזיר.

## מתי זה לא משנה
משימות פשוטות שדורשות כלי אחד (שאל-ענה, סיכום טקסט, חיפוש יחיד) לא צריכות orchestrator. הוסף orchestration רק כשיש לפחות שני כלים שצריכים לתאם, או כשמשמח לשמור state בין קריאות.

**לעומת chain-of-thought פשוט:** CoT הוא חשיבה פנימית בתוך קריאה אחת. Orchestration הוא ריבוי קריאות ל-tools חיצוניים עם state בין קריאות.

## חיבור
יחידה זו שייכת לבלוק M8 (הנדסת סוכנים). היא פותחת את היכולת להבין `m8-hooks-middleware` (איך לנטר ולעצור את הלולאה), `m8-context-memory` (מה נשמר ומה נשכח בין שלבים), ואת `m8-maturity-ladder` (איך מודדים שהסוכן עובד).

```quiz
{"id":"u-m8-orchestration-q1","tree":"craft","skill":"agents-orch","q":"מה תפקיד ה-code ב-orchestration loop, בניגוד לתפקיד ה-LLM?","options":["ה-code מחליט מה לעשות; ה-LLM מריץ את הכלים","ה-LLM מחליט מה לעשות; ה-code מריץ, שומר state ומטפל בשגיאות","ה-LLM שומר checkpoint; ה-code רק מנתב","שניהם שקולים ומתחלפים לפי עומס"],"answer":1,"explain":"ה-LLM מחזיר routing decision (איזה כלי); ה-code מבצע את הקריאה, שומר checkpoint, ומטפל בנפילות. הפרדה זו היא הסיבה שלולאה נכתבת בקוד ולא ב-system prompt."}
```

```concepts
{"items":[{"id":"c-orchestration","t":"Orchestration","he":"תזמור","d":"קואורדינציה של כלים ו-subagents להשגת מטרה רב-שלבית: routing, sequencing, checkpoint ו-aggregation","rel":["c-agent-loop","c-task-routing","c-checkpoint"],"node":"agents-loop"},{"id":"c-task-routing","t":"Task Routing","he":"ניתוב משימה","d":"החלטה איזה כלי או sub-agent מטפל בתת-משימה; מתקבלת ע\"י LLM או בלוגיקה דטרמיניסטית בקוד","rel":["c-orchestration","c-agent-architecture"],"node":"agents-loop"},{"id":"c-checkpoint","t":"Checkpoint","he":"נקודת שמירה","d":"שמירת ה-state לאחר כל שלב בתהליך רב-שלבי; מאפשרת המשך מהנקודה האחרונה בלי להתחיל מחדש","rel":["c-orchestration","c-agent-loop"],"node":"agents-loop"}]}
```
