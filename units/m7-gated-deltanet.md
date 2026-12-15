# Gated DeltaNet ו-Gated DeltaNet-2
אחרי שהבנו שה-KV cache גדל עם כל טוקן, הפתרון הטבעי הוא להחליף את ה-attention במנגנון שמחזיק מצב בגודל קבוע. Gated DeltaNet עושה זאת עם חוק הלמידה של Hebb - ומוסיף שכחה סלקטיבית.

## מה תדע בסוף
תוכל להסביר כיצד Gated DeltaNet מאחסן מידע במטריצת מצב במקום KV cache גדל, לתאר כיצד חוק הדלטא מעדכן את המצב, ולהסביר מדוע שער הנשייה מספק גמישות שחסרה ב-linear attention רגיל.

## האינטואיציה
נתחיל עם השאלה: מה ה-attention בעצם עושה?

Standard attention: "אני, טוקן t, שואל שאלה (Q). אני מחפש תשובות בין כל הטוקנים שעברו לפי המפתחות שלהם (K), ומקבל ממוצע משוקלל של ערכיהם (V)."

הבעיה: כדי לענות על השאלה הזו ב-inference, צריך לשמור את כל ה-K ו-V מכל הטוקנים שעברו. עבור הקשר של 100K טוקנים, זה GB של זיכרון.

**Linear attention** מנסה לפתור: "במקום לשאול את כולם, אחסן את כל הידע במטריצה אחת S."

הרעיון: \(S = \sum_i \phi(k_i)\, v_i^\top\). כדי לאחזר: \(y_t = \phi(q_t)^\top S\).

הבעיה עם זה: אין שכחה. כל מידע מכל הטוקנים נצבר לנצח. לסדרות ארוכות, S "מלאה" ואיכות ה-retrieval יורדת.

**DeltaNet** מוסיף פיתול: כשמוסיפים מידע חדש, קודם מוחקים את מה שהמטריצה כבר "חושבת" על אותו מפתח, ורק אז כותבים את המידע העדכני. כמו למחוק תשובה ישנה מלוח לפני שכותבים תשובה חדשה על אותה שאלה.

**Gated DeltaNet** מוסיף שלב נוסף: **שער נשייה, forgetting gate** שמחליט כמה מה-"ידע ישן" לשמור לפני הכתיבה. כמו מחק חלקי - לפעמים רוצים לשמור חלק מהמידע הישן.

## הפורמליזם

### Linear Attention - הבסיס

ב-linear attention, שומרים **מטריצת מצב, state matrix** \(S_t \in \mathbb{R}^{d_k \times d_v}\):

\[S_t = S_{t-1} + \phi(k_t)\, v_t^\top\]

פלט הטוקן ה-t:

\[y_t = \phi(q_t)^\top S_t\]

כאשר \(\phi: \mathbb{R}^d \to \mathbb{R}^d\) היא **מפת תכונות, feature map** חיובית (לדוגמה, \(\text{ELU}(x) + 1\)).

**הגבלה:** אין שכחה. \(S_t\) מצטברת ללא הפסקה. לסדרות ארוכות, כל המידע הישן "מדלל" את הרלוונטי.

### חוק הדלטא

**חוק הדלטא (Delta Rule)**, כלל הדלטא, בא מרשתות Hopfield ומ-Widrow-Hoff (שנות ה-60). הרעיון: לפני שמוסיפים ל-S, מחסירים את הערך שהמטריצה כבר מנבאת עבור המפתח הנוכחי:

\[S_t = S_{t-1} + \phi(k_t)\, \bigl(v_t - S_{t-1}\, \phi(k_t)\bigr)^\top\]

הביטוי \(S_{t-1}\, \phi(k_t)\) הוא ה-"ניבוי הנוכחי" של S עבור המפתח k_t. הוראת הלמידה היא \(v_t - \text{ניבוי}\) - הטעות. DeltaNet מוסיף את הטעות ל-S, כמו gradient descent למיזעור שגיאה.

**תוצאה:** כשרוצים ש-S "תזכור" ש-k_t מיפה ל-v_t, הדלטא מוחק קודם את הזיכרון הישן ל-k_t ואז כותב v_t. זהו **כתב-על, overwrite** בניגוד ל-**הצטברות, accumulation** של linear attention.

### Gated DeltaNet

**Gated DeltaNet** (Yang et al., 2024; Gated DeltaNet-2: Qin et al., 2024) מוסיף **שער נשייה, forgetting gate** \(\alpha_t \in [0,1]\):

\[S_t = \alpha_t \odot S_{t-1} + \phi(k_t)\, \bigl(v_t - \alpha_t \odot S_{t-1}\, \phi(k_t)\bigr)^\top\]

כאשר \(\alpha_t\) הוא **וקטור תלוי-נתונים, data-dependent**, מחושב מהטוקן הנוכחי:

\[\alpha_t = \sigma(W_\alpha\, x_t) \in (0,1)^{d_k}\]

\(\sigma\) הוא sigmoid ו-\(W_\alpha\) הוא מטריצת פרמטרים נלמדת.

**פרשנות:**
- \(\alpha_t = 1\): ללא שכחה, כמו DeltaNet רגיל
- \(\alpha_t = 0\): איפוס מלא של S לפני כתיבה
- \(\alpha_t \in (0,1)\): שכחה חלקית, שומר חלק מהמידע הישן

ה-\(\odot\) מסמל **מכפלה איבר-באיבר, element-wise**. ה-\(\alpha_t\) הוא וקטור - כל כניסה בשורת S עשויה לקבל ערך שונה, מה שמאפשר שכחה **סלקטיבית**: שוכחים מידע שאינו רלוונטי מבלי למחוק מה שעדיין נחוץ.

### Gated DeltaNet-2: שיפורים

Gated DeltaNet-2 מוסיף:
1. **Swish/SiLU** כמפת תכונות: \(\phi(x) = x \cdot \sigma(x)\) במקום ELU - גרדיאנטים יציבים יותר
2. **State normalization**: מנרמל את S אחרי כל עדכון למניעת overflow
3. **Multi-head**: כל ראש שומר S משלו, מגדיל קיבולת

```concepts
{"items":[{"id":"c-linear-attention","t":"Linear Attention","he":"קשב לינארי","d":"attention שמחליפה softmax במפת תכונות כדי לאפשר מצב רקורנטי בגודל קבוע O(d²)","rel":["c-kv-cache","c-gated-deltanet","c-delta-rule-attn"],"node":"llm-core"},{"id":"c-delta-rule-attn","t":"Delta Rule (attention)","he":"חוק הדלטא","d":"עדכון מטריצת מצב שמוחק קודם את הניבוי הנוכחי ואז כותב את היעד: S += φ(k)(v - Sφ(k))^T","rel":["c-linear-attention","c-gated-deltanet"],"node":"llm-core"},{"id":"c-gated-deltanet","t":"Gated DeltaNet","he":"Gated DeltaNet","d":"מודל linear attention עם חוק דלטא ושער נשייה data-dependent, O(1) לטוקן ב-inference","rel":["c-linear-attention","c-delta-rule-attn"],"node":"llm-core"}]}
```

## דוגמה מחושבת

נעבוד עם \(d_k = d_v = 2\) כדי לראות כיצד הדלטא "מוחק" ו"כותב".

**מצב התחלתי:** \(S_0 = \begin{bmatrix}0 & 0\\ 0 & 0\end{bmatrix}\)

**טוקן 1:** \(\phi(k_1) = [1, 0]^T\), \(v_1 = [5, 3]^T\), \(\alpha_1 = 1\) (ללא שכחה):

ניבוי: \(S_0\, \phi(k_1) = [0,0]^T\)

טעות: \(v_1 - [0,0]^T = [5,3]^T\)

\[S_1 = 1 \cdot S_0 + \phi(k_1)\, [5,3] = \begin{bmatrix}5 & 3\\ 0 & 0\end{bmatrix}\]

**טוקן 2:** אותו מפתח - \(\phi(k_2) = [1, 0]^T\), \(v_2 = [7, 2]^T\), \(\alpha_2 = 0.5\):

ניבוי עם שכחה: \(\alpha_2 \odot S_1\, \phi(k_2) = 0.5 \cdot [5, 0]^T = [2.5, 0]^T\)

טעות: \([7,2]^T - [2.5, 0]^T = [4.5, 2]^T\)

\[S_2 = 0.5 \cdot \begin{bmatrix}5 & 3\\ 0 & 0\end{bmatrix} + \begin{bmatrix}1\\ 0\end{bmatrix}\begin{bmatrix}4.5 & 2\end{bmatrix} = \begin{bmatrix}2.5 & 1.5\\ 0 & 0\end{bmatrix} + \begin{bmatrix}4.5 & 2\\ 0 & 0\end{bmatrix} = \begin{bmatrix}7 & 3.5\\ 0 & 0\end{bmatrix}\]

**השוואה:** ב-linear attention בלי גייט, S\[0,0\] היה 5+7=12. עם \(\alpha=0.5\), קיבלנו 7 - המודל "שכח" חלק מה-5 הישן לפני שכתב את ה-7 החדש.

**שאילתה:** \(\phi(q) = [1, 0]^T\). אחזור: \(y = \phi(q)^T S_2 = [1,0] \cdot \begin{bmatrix}7 & 3.5\\ 0 & 0\end{bmatrix} = [7, 3.5]\) - קרוב ל-v_2=[7,2] אבל עם זיכרון חלקי מ-v_1.

```quiz
{"id":"u-m7-gated-deltanet-q1","tree":"craft","skill":"pytorch","q":"מה עושה חוק הדלטא (Delta Rule) ב-DeltaNet לפני שהוא כותב ערך חדש v_t למטריצת המצב S?","options":["מוסיף את v_t ישירות ל-S כמו ב-linear attention רגיל","מאפס את כל S לאפס לפני כל עדכון","מחסיר קודם את הניבוי הנוכחי Sφ(k_t) מ-v_t ואז מוסיף את הטעות","מחלק את v_t ב-S לפני ההוספה"],"answer":2,"explain":"חוק הדלטא מחשב את הטעות v_t - Sφ(k_t) ואז מוסיף φ(k_t)(v_t - Sφ(k_t))^T. זה מוחק את הזיכרון הישן ל-k_t ואז כותב v_t, במקום לצבור אותם."}
```

## המקרה שמפיל את האינטואיציה

**האינטואיציה אומרת:** "linear attention + גייט = RNN פשוט, כמו LSTM. יש לו את אותן חולשות."

**לא לגמרי נכון.**

LSTM שומר **וקטור** מצב \(h_t \in \mathbb{R}^d\). Gated DeltaNet שומר **מטריצה** \(S_t \in \mathbb{R}^{d_k \times d_v}\). המטריצה מקודדת **יחסים** בין קואורדינטות - לא רק ערכים בנפרד. מכפלת \(\phi(q)^\top S\) בוחרת "שאילתה לינארית" ממרחב קואורדינטות - כמו attention ב"כיס" אחד.

**המקרה שמפיל:** Gated DeltaNet מתקשה עם **retrieval מדויק** כשיש יותר ערכים ייחודיים ממה שמטריצת S מסוגלת להחזיק. \(S \in \mathbb{R}^{d_k \times d_v}\) יכולה לאחסן בצורה מדויקת לכל היותר \(d_k\) ערכים לינארית-בלתי-תלויים.

כשיש 1000 עובדות שונות ב-S בגודל 64×64, חלקן "מתמזגות". זהו **bottleneck הקיבולת**: accuracy צונחת ב-"needle in a haystack" benchmarks כשהסדרה ארוכה מ-\(d_k\) ערכים ייחודיים עם מפתחות שונים.

## טעויות נפוצות

**1. "Gated DeltaNet = Mamba"**

שניהם מדגמים ב-O(1) לטוקן ומשתמשים בגייט ושכחה. אבל **Mamba (SSM)** שומר מצב שורי (diagonal state), בגודל O(d), ופועל כ-convolution יעיל. Gated DeltaNet שומר מטריצה ריבועית O(d²) ומשתמש בחוק דלטא. קיבולת שונה, אלגוריתמים שונים לחלוטין.

**2. "אין KV cache = זיכרון קטן יותר ב-inference"**

נכון שהזיכרון קבוע ואינו גדל עם אורך הקשר. לא נכון שהוא תמיד קטן יותר: \(S \in \mathbb{R}^{d_k \times d_v}\) עם \(d_k = d_v = 512\) לוקחת 512·512·2 ≈ 0.5MB לראש לשכבה. מודל עם 32 שכבות ו-8 ראשים = 128MB, שווה ערך ל-KV cache של standard attention עם ~1000 טוקנים ב-bfloat16.

**3. "אפשר לאמן ב-recurrent mode"**

זה איטי מדי. בפרקטיקה, אומנים עם **chunk-wise parallel scan** שמשיג מקביליות ב-GPU, ומשתמשים ב-recurrent mode (O(1) לטוקן) רק ב-inference.

**4. "α_t תמיד גדול = לא שוכחים כלום"**

המודל לומד את \(W_\alpha\) כך שחלק מהטוקנים יגרמו לשכחה גבוהה וחלק לנמוכה. זה לא פרמטר ידני - זה נלמד מנתונים.

## מתי זה לא משנה

**מתי Gated DeltaNet לא שווה:**

- **הקשר קצר (< 2K טוקנים):** standard attention מהיר מספיק ואין עלות KV cache ריאלית. Flash Attention 2 מספיק.
- **דרישת retrieval מדויקת גבוהה:** tasks שדורשים "needle in a haystack" על הקשרים מאוד ארוכים - full attention עדיפה.
- **חומרה מותאמת לattention:** A100 ו-H100 מותאמות ל-GEMM של full attention; linear attention לא תמיד מנצלת אותן.

**Tradeoff המרכזי:** מחקרים מראים ש-Gated DeltaNet בגודל X נותן ביצועים מקבילים לstandard transformer בגודל ~0.9X על benchmarks קלאסיים. עבור reasoning לתת-טוקן ו-multi-step inference, full attention עדיין עדיפה.

**כשכן משתמשים:** סדרות ארוכות מאוד (video, genomics, long documents), inference latency-sensitive, edge deployment עם זיכרון מוגבל וקבוע.

## חיבור

יחידה זו מחברת את block M7 - internals of transformers:

- **m7-kv-cache**: מדוע attention דורשת KV cache גדל עם הקשר
- **m7-kv-sharing (CLA)**: צמצום KV בתוך שכבות
- **m7-linear-attention**: הצורה הרקורנטית הבסיסית ומגבלת ה-accumulation
- **m7-gated-deltanet (כאן)**: Delta Rule + שכחה סלקטיבית

היחידה הבאה: **m7-hybrid-attention** - מה קורה כשמשלבים כמה שכבות full attention עם רוב שכבות Gated DeltaNet (כמו ב-Jamba, Zamba, Falcon Mamba), ואיך מכסים גם retrieval מדויק וגם O(1) inference.
