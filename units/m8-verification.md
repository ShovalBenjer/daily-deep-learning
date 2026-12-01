# אימות

כל פעולה שסוכן AI מבצע יכולה להיות שגויה. ה-verification שלך הוא מה שמבדיל בין "הסוכן ניסה" לבין "הסוכן הצליח".

## מה תדע בסוף

תסביר את ההבדל בין self-verification לבין external verification, תכתוב assertion שבודק תוצאת tool call, ותזהה מתי אימות עצמי בלבד הוא מלכודת.

## האינטואיציה

נניח ששלחת assistant לקנות כרטיס טיסה. הוא חזר ואמר "קניתי". שאלה: האם הוא קנה? האם הכרטיס לתאריך הנכון? בשם הנכון?

שלושה דברים שונים יכולים להיות "אימות" כאן:

**1. האסיסטנט בודק את עצמו** -- "אני בטוח שקניתי." זו self-verification, הוא פשוט חוזר על מה שעשה.
**2. אתה בודק את ה-booking confirmation** -- פותח PDF, בודק שדות. זו external verification.
**3. שואל את חברת התעופה דרך API** -- ground truth ישיר. זו oracle-based verification.

כל שיטה עולה בזמן ובעלות, ורמת הסיכון של הפעולה קובעת כמה אימות שווה.

## ההגדרות המדויקות

**Verification, אימות**: בדיקה אחרי פעולה שהתוצאה עונה על הדרישה. לא "ניסינו" אלא "הצלחנו לפי קריטריון מוגדר".

**Self-verification, אימות עצמי**: קריאה נוספת למודל שמבקשת ממנו לבדוק את פלט הפעולה הקודמת. לדוגמה: "בדוק אם הקוד שכתבת אכן מבצע X." בעייתי כי המודל מכיר רק את הפלט, לא את המצב האמיתי.

**External verification, אימות חיצוני**: הפעלת הפעולה בפועל ובדיקת תוצאתה מחוץ ל-LLM. לדוגמה: הרצת קוד ובדיקת exit code, שאילתת DB לאחר כתיבה, GET אחרי POST. זה ground truth.

**Oracle**: מקור חיצוני שמחזיר "נכון/לא נכון" לקלט נתון. יכול להיות test suite, schema validator, regex, DB query, או API חיצוני.

**Verification chain, שרשרת אימות**: רצף בדיקות שכל אחת מוסיפה ביטחון. לדוגמה: syntax check אחר כך unit test אחר כך integration test.

**Short-circuit, קיצור מעגל**: עצירת שרשרת האימות ברגע שבדיקה אחת נכשלת, ומעבר לפעולת תיקון לפני שממשיכים.

## דוגמה מחושבת

**משימה**: סוכן שמסכם קוד ל-docstring ומעדכן קובץ.

```python
import subprocess
import anthropic

client = anthropic.Anthropic()

def generate_docstring(func_code: str) -> str:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=256,
        messages=[{"role": "user", "content": f"כתוב docstring קצר ל:\n{func_code}"}]
    )
    return response.content[0].text

def verify_docstring(docstring: str) -> tuple[bool, str]:
    # External verification שלב 1: syntax check
    test_code = f'def f():\n    """{docstring}"""\n    pass\n'
    result = subprocess.run(
        ["python3", "-c", test_code],
        capture_output=True, text=True, timeout=5
    )
    if result.returncode != 0:
        return False, f"syntax error: {result.stderr}"
    # External verification שלב 2: minimal content check
    if len(docstring.strip().split()) < 3:
        return False, "docstring קצר מדי"
    return True, "ok"

func_code = "def add(a, b): return a + b"
docstring = generate_docstring(func_code)
ok, reason = verify_docstring(docstring)

if ok:
    with open("output.py", "w") as f:
        f.write(f'def add(a, b):\n    """{docstring}"""\n    return a + b\n')
    print("הצלחה")
else:
    print(f"אימות נכשל: {reason}")
    # כאן הסוכן חוזר לנסות שוב, עם reason מצורף ל-messages
```

**מה קרה כאן**: בלי `verify_docstring`, הסוכן עלול לכתוב docstring עם תו מיוחד שגורם ל-SyntaxError בזמן import. `verify_docstring` עם subprocess מגלה את זה לפני שנוגעים בקובץ, ומחזיר עם הסבר שאפשר להזין חזרה ל-messages.

## המקרה שמפיל את האינטואיציה

**"המודל בדק את עצמו ואמר שזה בסדר" -- זה לא אימות.**

Self-verification סובל מ-confirmation bias מבני: המודל שיצר פלט נוטה לקרוא את הסיטואציה באופן שמצדיק את הפלט שלו. בנוסף, הוא רואה רק את ה-messages context, לא את המצב האמיתי של ה-system.

דוגמה קונקרטית: סוכן שמדווח "הרצתי את הבדיקות וכולן עברו" -- בלי שהוא יכול לראות את ה-exit code האמיתי. הוא הסיק מה-output שהכל בסדר כי ה-output נראה כמו הצלחה. External verification עם exit code 1 היה מגלה אחרת.

**הכלל**: self-verification מותר רק כסינון ראשוני. תמיד צריך external check לפעולות שמשנות מצב.

## טעויות נפוצות

**1. ללא verification בכלל.** הסוכן מדווח "הצלחתי" כי לא נכשל בזמן ריצה. כשלון שקט (silent failure) בDBs, file writes, ו-API calls שכיח הרבה יותר ממה שנדמה.

**2. Self-verification בלבד.** ראינו למעלה. שגיאה שכיחה כשמוסיפים "וודא שהתשובה נכונה" כהוראה בתוך prompt, בלי להריץ קוד.

**3. Verification שדורש יותר ביצועים מהפעולה עצמה.** לאמת file write ע"י hashsum של כל ה-filesystem זה overkill. בחר verification שעולה פחות מ-10% מזמן הפעולה.

**4. חוזרים לסוכן אחרי כישלון ללא הקשר.** אם אימות נכשל וקוראים למודל שוב, חייבים להוסיף את תוצאת הכישלון ל-messages. בלי זה, הוא יחזור על אותה שגיאה.

**5. Verification שמאמת את הכלי ולא את המטרה.** "הקוד רץ" אינו "הקוד עשה מה שרצינו". כתוב verification מול הדרישה, לא מול הכלי.

## מתי זה לא משנה

**בפעולות read-only**: קריאת קובץ, שאילתת SELECT -- אם כישלון מחזיר exception, verification מפורש מיותר.

**בפעולות חד-פעמיות עם undo קל**: אם שגיאה ניתנת לתיקון מהיר ואין cost גבוה, אפשר לסמוך על error handling ולא להוסיף verification layer.

**בראיונות**: שאלות על "how do you make sure the agent didn't make a mistake" הן כמעט תמיד על verification. תשובה "אני שואל את המודל לבדוק" חלשה. "אני מריץ assertions ומשווה ל-expected state" חזקה הרבה יותר.

## חיבור

יחידה זו ביחד עם **m8-loops-workflows** מסיימת את הבסיס של סוכנים עצמאיים:

- **m8-tools-mcp-skills**: הכלים שבאמצעותם הסוכן פועל -- הצד שאנחנו מאמתים.
- **m8-orchestration**: כשמשלבים כמה סוכנים, כל handoff הוא נקודת verification.
- **m8-context-memory**: ה-messages שמכילים גם תוצאות verification לאיטרציות הבאות.

אימות הוא מה שהופך proof-of-concept לכלי שלא נכשל בשקט: האינסטינקט הראשוני של engineer טוב הוא "איך אני יודע שזה עבד?" ולא "הוא אמר לי שעבד."

```quiz
{"id":"u-m8-verification-q1","tree":"craft","skill":"agents-orch","q":"מה ההבדל בין self-verification לבין external verification?","options":["self-verification: המודל בודק את פלטו שלו; external verification: קוד או מקור חיצוני בודק את המצב האמיתי","self-verification: מהיר יותר תמיד; external verification: מדויק יותר תמיד","self-verification: מתאים לפעולות write; external verification: מתאים לפעולות read בלבד","self-verification: משתמש ב-API; external verification: משתמש ב-regex בלבד"],"answer":0,"explain":"self-verification הוא כשהמודל קורא לעצמו לבדוק את הפלט שלו, מוגבל כי אינו יכול לראות את המצב האמיתי של ה-system ונוטה ל-confirmation bias. external verification מריץ קוד, שאילתות, או tests מחוץ ל-LLM שבודקים ground truth."}
```

```concepts
{"items":[{"id":"c-verification","t":"Verification","he":"אימות","d":"בדיקה אחרי פעולה שהתוצאה עונה על הדרישה; מבדיל בין 'ניסינו' לבין 'הצלחנו לפי קריטריון מוגדר'","rel":["c-agentic-loop-term","c-loop-termination"],"node":"agents-loop"},{"id":"c-self-verification","t":"Self-Verification","he":"אימות עצמי","d":"קריאה נוספת למודל לבדיקת פלטו הקודם; סובל מ-confirmation bias ואינו רואה את מצב ה-system האמיתי","rel":["c-verification","c-external-verification"],"node":"agents-loop"},{"id":"c-external-verification","t":"External Verification","he":"אימות חיצוני","d":"הפעלת הפעולה ובדיקת תוצאתה מחוץ ל-LLM: exit codes, DB queries, schema validators -- ground truth","rel":["c-verification","c-self-verification"],"node":"agents-loop"}]}
```
