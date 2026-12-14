# הטיה מול שונות

כל מודל machine learning הוא פשרה בין שני כוחות שמושכים לכיוונים מנוגדים: שגיאה שיטתית ורגישות לרעש.

## מה תדע בסוף

תוכל להסביר מה הן הטיה ושונות של מודל, לשרטט את ה-tradeoff ביניהן, לזהות האם מודל מבצע underfitting או overfitting מתוך עקומות הלמידה שלו, ולבטא את פירוק ה-Bias-Variance המתמטי.

## האינטואיציה

**קשת ומטרה**: מדמיין קשת שמקצועי יורה 20 חיצים. שתי בעיות אפשריות:

1. כל החיצים נוחתים **יחד, אבל רחוק מהמרכז**: הקשת מכוונת לא נכון. זוהי **הטיה, Bias** - שגיאה שיטתית, קבועה, שאינה תלויה בגלגול. הקשת לא "לומד" מחטיאה לחטיאה.

2. החיצים **מפוזרים לכל הכיוונים** סביב המרכז: הקשת לא יציבה. זוהי **שונות, Variance** - רגישות לתנאי הרגע. ביום טוב מכה, ביום רע מחטיא.

מודל machine learning הוא כמו הקשת. הוא מתאמן על קבוצת דגימות ואז מוערך על דגימות חדשות:

- **Bias גבוה**: המודל פשוט מדי. הוא אינו מסוגל לתאר את הקשר האמיתי בנתונים גם אם ייאמן על כמות אינסופית של דוגמאות. זהו **underfitting, חסר-התאמה**.

- **Variance גבוה**: המודל מורכב מדי. הוא שינן את נתוני האימון, ורגיש לשינויים קטנים בהם. כל dataset חדש ייצר מודל שונה מאוד. זהו **overfitting, התאמת יתר**.

## הפורמליזם

נניח שהמטרה האמיתית היא \(f(x)\), ורעש לא-ניתן-להסרה הוא \(\epsilon\), כך ש-\(y = f(x) + \epsilon\) כאשר \(\mathbb{E}[\epsilon]=0\) ו-\(\text{Var}[\epsilon] = \sigma^2\).

כשמאמנים מודל \(\hat{f}(x)\) על dataset אקראי \(D\), ניתן לפרק את שגיאת הציפייה:

\[\mathbb{E}_D\!\left[(y - \hat{f}(x))^2\right] = \underbrace{\left(\text{Bias}[\hat{f}(x)]\right)^2}_{\text{שגיאה שיטתית}} + \underbrace{\text{Var}[\hat{f}(x)]}_{\text{רגישות לנתונים}} + \underbrace{\sigma^2}_{\text{רעש בלתי נמנע}}\]

### הגדרות

**הטיה, Bias**: \(\text{Bias}[\hat{f}(x)] = \mathbb{E}_D[\hat{f}(x)] - f(x)\)

הממוצע של כל המודלים שהיינו מאמנים על datasetים שונים מאוכלוסייה אחת, פחות הערך האמיתי. אם הממוצע מוטה, יש bias.

**שונות המודל, Model Variance**: \(\text{Var}[\hat{f}(x)] = \mathbb{E}_D\!\left[\left(\hat{f}(x) - \mathbb{E}_D[\hat{f}(x)]\right)^2\right]\)

כמה \(\hat{f}(x)\) קופצת בין אימונים שונים סביב הממוצע שלה. אם כל dataset אחר ייתן מודל שונה מאוד, יש variance.

**רעש בלתי נמנע, Irreducible Noise**: \(\sigma^2\) הוא שונות ה-y סביב \(f(x)\) - אי-ודאות שמקורה בעולם ולא במודל. לא ניתן להוריד אותו.

**ה-tradeoff**: הורדת ה-bias (מודל מורכב יותר) מעלה בדרך כלל את ה-variance, ולהיפך. לא ניתן להוריד את שניהם בו-זמנית עבור כמות נתונים קבועה.

## דוגמה מחושבת

נניח שהפונקציה האמיתית היא \(f(x) = x^2\) ואנו מאמנים על 10 נקודות רועשות.

**מקרה 1: רגרסיה לינארית (מודל פשוט)**

\(\hat{f}(x) = ax + b\)

| ביצועים | Train MSE | Test MSE | פרש |
|---|---|---|---|
| תוצאה | 0.45 | 0.47 | 0.02 |

פרשנות: פרש קטן בין train ל-test - המודל עקבי. אבל שגיאת ה-train עצמה גבוהה (0.45). זהו סימן ל-**high bias / low variance**: המודל אינו גמיש מספיק לתאר \(x^2\). הוספת נתונים לא תעזור - הבעיה מבנית (underfitting).

**מקרה 2: פולינום דרגה 3 (מתאים)**

\(\hat{f}(x) = ax^3 + bx^2 + cx + d\)

| ביצועים | Train MSE | Test MSE | פרש |
|---|---|---|---|
| תוצאה | 0.08 | 0.11 | 0.03 |

פרשנות: שגיאה נמוכה, פרש קטן. **low bias, low variance**: זהו ה-sweet spot.

**מקרה 3: פולינום דרגה 9 (מורכב מדי)**

\(\hat{f}(x) = a_9 x^9 + \ldots + a_0\)

| ביצועים | Train MSE | Test MSE | פרש |
|---|---|---|---|
| תוצאה | 0.001 | 1.8 | 1.799 |

פרשנות: פרש ענק. **low bias on train / high variance**: המודל שינן כל נקודת אימון אבל אינו מכליל (overfitting). הפחתת מורכבות תעזור; הוספת נתונים גם תעזור.

## המקרה שמפיל את האינטואיציה

**Double descent, ירידה כפולה**: הצייר הקלאסי של bias-variance tradeoff מנבא שאחרי נקודה מסוימת של מורכבות, שגיאת ה-test תעלה כי variance גבוה. זה נכון לפולינומים ולעצים - אך **לא** לרשתות עצביות גדולות.

ניסוי קלאסי: רשת עצבית שמספר הפרמטרים שלה עולה מ-1,000 ל-100,000,000. שגיאת ה-test יורדת, אחר כך עולה (overfitting קלאסי), ואחר כך יורדת שוב. בנקודה שבה מספר הפרמטרים גדול ממספר דוגמאות האימון, הרשת "אינטרפולירה" כל נקודת אימון - ועדיין מכלילה (Zhang et al. 2017, Belkin et al. 2019).

**מסקנה**: ב-modern deep learning, ה-tradeoff הקלאסי הוא הנחיה, לא חוק. לעיתים "יותר פרמטרים" ו-"יותר נתונים" מנצח את המתמטיקה הפשוטה.

## טעויות נפוצות

**1. "train accuracy גבוה = המודל טוב"**

שגוי. Train accuracy בלבד מודדת רק bias (האם המודל מסוגל לתאר את הנתונים). Variance נראה רק כשמסתכלים על test/validation error. תמיד יש להשוות train ל-test.

**2. "Regularization (L1/L2/Dropout) מוריד bias"**

שגוי. Regularization מוסיפה עונש על מורכבות ובכך **מורידה variance** על חשבון הגדלת bias. זהו ה-tradeoff בפועל.

**3. "Bagging ו-Boosting עוזרים לשניהם"**

חלקי. Bagging (Random Forest) מוריד variance בלי לפגוע ב-bias. Boosting (XGBoost) מוריד bias בהדרגה, אך עלול להעלות variance אם לא מוגבל בעצים.

**4. "הרבה נתונים פותר overfitting"**

נכון חלקית. נתונים רבים מורידים variance, אבל לא מורידים bias. מודל פשוט מדי מבנית (high bias) לא ישתפר עם יותר נתונים.

## מתי זה לא משנה

**מודלים גדולים ו-pretrained**: LLMs ו-fine-tuned vision models פועלים בתנאי double descent. ה-tradeoff הקלאסי פחות פרקטי שם; ניהול regularization ו-learning rate חשובים יותר מ-"פשט את המודל".

**כשיש ים של נתונים**: עם מיליוני דוגמאות, variance הופך זניח. הבעיה הופכת לאיכות ה-data ולא למורכבות המודל.

**בראיון**: נושא קלאסי ב-ML interviews. תשובה טובה לשאלה "מה עדיף, bias גבוה או variance גבוה?" היא: "תלוי בכמות הנתונים ובעלות השגיאות - לא שאלה עם תשובה בינארית."

## חיבור

יחידה זו שייכת ל-M6, block הסטטיסטיקה (node `prob-stats`). ה-bias-variance tradeoff הוא שפת היסוד לדיון במודלים:

- **m6-calibration-brier**: כיול מודל הוא מדד של bias בהסתברויות. מודל מוטה ייצר הסתברויות שגויות גם כשמדויק ב-accuracy.
- **m6-leakage**: דליפת מידע יוצרת הערכת bias מלאכותית נמוכה, מה שמחביא variance ונותן תמונה כוזבת.
- **m6-bootstrap**: שיטה לכמת variance אמפירית ללא פירוק תיאורטי.

```quiz
{"id":"u-m6-bias-variance-q1","tree":"systems","skill":"ml-classic","q":"מודל regression מאומן על 50 דוגמאות. Train MSE = 0.5, Test MSE = 0.52. מה המסקנה הסבירה ביותר?","options":["overfitting - variance גבוה","underfitting - bias גבוה","המודל מכוונן היטב","רעש בלתי נמנע בלבד"],"answer":1,"explain":"הפרש בין train ל-test קטן מאוד (0.02), כלומר variance נמוך. אבל שגיאת ה-train עצמה גבוהה (0.5), מה שמסמן שהמודל פשוט מדי - high bias / underfitting. overfitting היה מוכיח את עצמו בפרש גדול (למשל train 0.02, test 0.8)."}
```

```concepts
{"items":[{"id":"c-bias-ml","t":"Bias (ML model)","he":"הטיה של מודל","d":"ההפרש בין ממוצע תחזיות המודל על פני datasetים שונים לבין הערך האמיתי. מודל עם high bias הוא פשוט מדי - underfitting.","rel":["c-bias-variance-tradeoff","c-underfitting"],"node":"prob-stats"},{"id":"c-variance-ml","t":"Variance (ML model)","he":"שונות מודל","d":"כמה תחזיות המודל קופצות בין datasetים שונים. מודל עם high variance רגיש לנתוני האימון - overfitting.","rel":["c-bias-variance-tradeoff","c-overfitting"],"node":"prob-stats"},{"id":"c-bias-variance-tradeoff","t":"Bias-Variance Tradeoff","he":"סחר-כך הטיה-שונות","d":"הורדת bias (מודל מורכב יותר) מעלה variance ולהיפך. Expected error = Bias² + Variance + Irreducible Noise.","rel":["c-bias-ml","c-variance-ml","c-irreducible-noise"],"node":"prob-stats"},{"id":"c-underfitting","t":"Underfitting","he":"חסר-התאמה","d":"מודל פשוט מדי שאינו מצליח לתאר את הקשר האמיתי בנתונים. Train error ו-test error גבוהים ודומים.","rel":["c-bias-ml"],"node":"prob-stats"},{"id":"c-overfitting","t":"Overfitting","he":"התאמת יתר","d":"מודל שמשינן את נתוני האימון. Train error נמוך מאוד, test error גבוה. פרש גדול = variance גבוה.","rel":["c-variance-ml"],"node":"prob-stats"},{"id":"c-irreducible-noise","t":"Irreducible Noise","he":"רעש בלתי נמנע","d":"σ² - שונות y סביב f(x) שמקורה בעולם ולא במודל. לא ניתן להוריד אותו עם שום מודל.","rel":["c-bias-variance-tradeoff"],"node":"prob-stats"},{"id":"c-double-descent","t":"Double Descent","he":"ירידה כפולה","d":"תופעה ברשתות עצביות גדולות: שגיאת test יורדת, עולה (overfitting קלאסי), ואז יורדת שוב מעבר לנקודת האינטרפולציה. מנגנד את ה-tradeoff הקלאסי.","rel":["c-bias-variance-tradeoff","c-overfitting"],"node":"prob-stats"}]}
```
