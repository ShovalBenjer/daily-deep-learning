# קשב לינארי

ה-KV cache של transformer רגיל גדל עם כל טוקן שנוצר. קשב לינארי מחליף את ה-softmax במפת תכונות ומקבל מצב בגודל קבוע, ללא תלות באורך הסדרה.

## מה תדע בסוף

תוכל להסביר מדוע softmax attention לא ניתן לכתיבה מחדש כ-RNN, כיצד מפת תכונות פותרת את הבעיה, ולגזור את הצורה הרקורנטית של קשב לינארי. תדע מתי היתרון הזה משמעותי ומתי לא.

## האינטואיציה

חשוב על ציון ממוצע רץ. לא צריך לשמור את כל הציונות שראית כדי לחשב ממוצע; מספיק לשמור סכום ומונה, שני מספרים בלי קשר לכמה ציונות עברו. Softmax attention שומרת את כל ה-"ציונות" (מטריצות K ו-V מכל הטוקנים שעברו) כדי לחשב כל פלט חדש. קשב לינארי מחליף את השמירה הזו במטריצת מצב אחת בגודל קבוע, שמצטברת ידע על כל הטוקנים, בדיוק כמו הסכום והמונה.

## ההגדרות המדויקות

**Attention סטנדרטי** מחשב:
\[
\text{Attn}(Q, K, V)_i = \frac{\displaystyle\sum_j \exp\!\left(\tfrac{q_i^\top k_j}{\sqrt{d}}\right) v_j}{\displaystyle\sum_j \exp\!\left(\tfrac{q_i^\top k_j}{\sqrt{d}}\right)}
\]
כאן \(Q, K, V \in \mathbb{R}^{n \times d}\) ו-\(n\) הוא אורך הסדרה. ה-softmax מחייב גישה לכל \(K\) ו-\(V\) בעת decode, כלומר ה-KV cache גדל ב-\(O(n \cdot d)\) עם כל טוקן.

**מפת תכונות (Feature Map), פנקציית ליבה (Kernel Function)** \(\phi: \mathbb{R}^d \to \mathbb{R}^r\) מחליפה את \(\exp(q^\top k / \sqrt{d})\) בקירוב חיובי:
\[
\exp\!\left(\tfrac{q^\top k}{\sqrt{d}}\right) \approx \phi(q)^\top \phi(k)
\]
ה-\(\phi\) הקלאסי: \(\phi(x)_i = \text{ELU}(x_i) + 1\) (Katharopoulos et al., 2020). ELU הוא \(x\) עבור \(x>0\) ו-\(e^x - 1\) עבור \(x \leq 0\). הוספת 1 מבטיחה ערכים חיוביים קפדנית.

**קשב לינארי (Linear Attention)** מחליף את ה-softmax תוך שימוש בטריק אסוציאטיביות:
\[
\text{LinAttn}(Q,K,V)_i = \frac{\phi(q_i)^\top \!\left(\sum_{j} \phi(k_j)\, v_j^\top\right)\! \mathbf{1}}{\phi(q_i)^\top \sum_{j} \phi(k_j)}
\]

שים לב לשינוי בסדר הכפל: במקום לחשב \(\phi(Q)\phi(K)^\top \in \mathbb{R}^{n \times n}\) (ריבועי ב-\(n\)), מחשבים \(\phi(K)^\top V \in \mathbb{R}^{r \times d}\) (קבוע בגודלו).

**מצב מצטבר (Accumulation State)** \(S_t \in \mathbb{R}^{r \times d}\) ווקטור נורמליזציה \(z_t \in \mathbb{R}^r\):
\[
S_t = S_{t-1} + \phi(k_t)\, v_t^\top, \quad S_0 = 0
\]
\[
z_t = z_{t-1} + \phi(k_t), \quad z_0 = 0
\]

פלט הטוקן ה-\(t\)-י:
\[
y_t = \frac{\phi(q_t)^\top S_t}{\phi(q_t)^\top z_t}
\]

זוהי **הצורה הרקורנטית (Recurrent Form)**. ה-\(S_t\) הוא המצב הסמוי בגודל קבוע \(r \times d\), ללא תלות ב-\(n\). בזמן inference: O(d²) זיכרון, O(d²) חישוב לטוקן.

```concepts
{"items":[{"id":"c-linear-attention","t":"Linear Attention","he":"קשב לינארי","d":"גרסה של attention שמחליפה softmax במפת תכונות כדי לאפשר צורת RNN עם מצב בגודל קבוע O(d²)","rel":["c-kv-cache","c-sliding-window-attn","c-feature-map-attn"],"node":"llm-core"},{"id":"c-feature-map-attn","t":"Feature Map (attention)","he":"מפת תכונות","d":"פונקציה φ(x) שמקרבת exp(q·k/√d) ≈ φ(q)ᵀφ(k), מאפשרת פירוק ה-attention לצורה רקורנטית","rel":["c-linear-attention"],"node":"llm-core"},{"id":"c-linear-attn-state","t":"Linear Attention State","he":"מצב קשב לינארי","d":"מטריצה S_t=Σφ(k_i)v_i^T בגודל r×d, מצטברת outer products של כל הטוקנים שעברו","rel":["c-linear-attention","c-kv-cache"],"node":"llm-core"}]}
```

## דוגמה מחושבת

שלושה טוקנים, \(d = r = 2\), \(\phi(x)_i = \text{ELU}(x_i)+1\).

נתונים:
- \(k_1 = [1,\,0],\quad v_1 = [0.5,\;0.2]\)
- \(k_2 = [0,\,1],\quad v_2 = [0.1,\;0.9]\)
- \(q_3 = [1,\,1]\)

**מחשבים Feature Maps:**
\[
\phi(k_1) = [\underbrace{\text{ELU}(1)+1}_{2},\;\underbrace{\text{ELU}(0)+1}_{1}] = [2,\;1]
\]
\[
\phi(k_2) = [1,\;2], \qquad \phi(q_3) = [2,\;2]
\]

**צעד 1 (אחרי טוקן 1):**
\[
S_1 = \phi(k_1)\,v_1^\top = \begin{bmatrix}2\\1\end{bmatrix}[0.5\;\;0.2] = \begin{bmatrix}1.0 & 0.4\\ 0.5 & 0.2\end{bmatrix}
\]
\[
z_1 = [2,\;1]
\]

**צעד 2 (אחרי טוקן 2):**
\[
S_2 = S_1 + \phi(k_2)\,v_2^\top = \begin{bmatrix}1.0 & 0.4\\ 0.5 & 0.2\end{bmatrix} + \begin{bmatrix}0.1 & 0.9\\ 0.2 & 1.8\end{bmatrix} = \begin{bmatrix}1.1 & 1.3\\ 0.7 & 2.0\end{bmatrix}
\]
\[
z_2 = z_1 + \phi(k_2) = [2,1]+[1,2] = [3,\;3]
\]

**פלט עבור** \(q_3\)**:**
\[
\phi(q_3)^\top S_2 = [2,2]\begin{bmatrix}1.1 & 1.3\\ 0.7 & 2.0\end{bmatrix} = [2{\cdot}1.1+2{\cdot}0.7,\;\;2{\cdot}1.3+2{\cdot}2.0] = [3.6,\;6.6]
\]
\[
\phi(q_3)^\top z_2 = 2{\cdot}3+2{\cdot}3 = 12
\]
\[
y_3 = [3.6/12,\;\;6.6/12] = [0.3,\;\;0.55]
\]

שים לב: \(S_2\) גדלה (ב-ערכים) עם כל צעד, אבל גודלה נשאר \(2 \times 2\) לנצח.

```quiz
{"id":"u-m7-linear-attention-q1","tree":"craft","skill":"pytorch","q":"מה ייחודי במצב המצטבר S_t של קשב לינארי בהשוואה ל-KV cache של softmax attention?","options":["גודלו קבוע r×d ללא תלות בכמה טוקנים נוצרו","הוא מאחסן את כל ה-queries שנשלחו","גודלו גדל לינארית עם אורך הסדרה","מחושב רק ב-training ולא ב-inference"],"answer":0,"explain":"S_t היא מטריצה בגודל r×d שמצטברת outer products. גודלה קבוע: אין קשר לכמה טוקנים נוצרו. KV cache של softmax לעומת זאת גדל ב-O(n·d) כי הוא שומר כל k_i ו-v_i בנפרד."}
```

## המקרה שמפיל את האינטואיציה

**אי-יציבות המכנה:** מפת תכונות ELU+1 מייצרת ערכים חיוביים, אבל לא מנרמלת כמו softmax. המכנה \(\phi(q)^\top z_t\) יכול להיות קרוב לאפס אם כל \(\phi(q)_i\) קטן. זה קורה כאשר ה-query הוא וקטור שלילי מאוד: \(\phi(q)_i = \text{ELU}(q_i)+1 \approx 0^+\). המכנה צולל, הפלט מתפוצץ, ה-training מתפרק.

ב-softmax attention זה בלתי אפשרי: \(\exp(\cdot) > 0\) תמיד, ולכן המכנה חיובי קפדנית בכל מצב.

זאת הסיבה שמודלים כמו **RetNet**, **DeltaNet** ו-**Mamba** מוסיפים **gating** ו-**decay** על גבי הרעיון הבסיסי: הם מונעים צבירה בלתי מוגבלת ב-\(S_t\) ומייצבים את הגרדיאנטים.

## טעויות נפוצות

**"קשב לינארי מהיר יותר ב-training."**
לא בהכרח. ב-training ניתן לחשב הכל במקביל (parallel form), ו-FlashAttention על softmax לעיתים קרובות מנצח ב-GPU עבור sequences בינוניות. היתרון של קשב לינארי הוא ב-inference בלבד: O(d²) לטוקן במקום O(n·d).

**"כל מפת תכונות חיובית תעבוד."**
לא. \(\phi\) חייבת לשמר קרבה סמנטית: tokens דומיים ל-query צריכים לקבל משקל גבוה יותר. ELU+1 עובדת כי היא מונוטונית וחיובית. מפות שמייצרות ערכים שליליים גורמות ל-cancellation ב-\(S_t\) ומאבדות מידע שלא ניתן לשחזר.

**"S_t זהה ל-KV cache בגרסה דחוסה."**
לא. KV cache שומר כל \(k_t\) ו-\(v_t\) בנפרד, ומאפשר לשחזר אותם. \(S_t\) הוא product צבור: אי אפשר לשחזר \(k_t\) ו-\(v_t\) ממנו. זה compression אובדני.

**"linear attention = linear complexity בכל מקרה."**
צורת ה-parallel form (לחישוב במקביל ב-training) יכולה להיות O(n²) גם בקשב לינארי, כי צריך לחשב את כל ה-cumulative sums. הצורה הרקורנטית נותנת O(n) לכל הסדרה, אבל רק בזמן inference.

## מתי זה לא משנה

**Context קצר (עד ~4K טוקנים):** FlashAttention יעיל מספיק. העלות הריבועית מורגשת רק ב-long context (עשרות K ומעלה).

**כאשר דיוק קריטי:** ב-benchmarks רבים, מודלים עם softmax attention מנצחים את המקבילות הלינאריות על long-range dependency tasks. ה-trade-off: פחות זיכרון ב-inference, פחות expressivity.

**ב-interview:** אם שואלים על ה-bottleneck של LLM inference, התשובה היא KV cache ו-memory bandwidth. קשב לינארי הוא פתרון מחקרי מעניין, אבל בפרקטיקה MQA, GQA ו-Sliding Window Attention נפוצים יותר ב-deployed models.

```fillin
{"id":"u-m7-linear-attention-f1","tree":"craft","skill":"pytorch","prompt":"בצורת ה-RNN של קשב לינארי, עדכון המצב המצטבר הוא: S_t = S_{t-1} + ____","answer":"φ(k_t) v_t^T","alt":["phi(k_t) v_t^T","\\phi(k_t)\\,v_t^\\top","φ(k_t)·v_t^T"],"explain":"כל צעד מוסיף outer product של מפת התכונות של ה-key עם ה-value. זה מה שיוצר מצב בגודל קבוע r×d שמצטבר מידע על כל הטוקנים שעברו."}
```

## חיבור

יחידה זו חלק מבלוק M7 (Efficient Attention). הבסיס שעברת: MHA/MQA/GQA (m7-mha-mqa-gqa), Sliding Window (m7-sliding-window-attn), KV Cache (m7-kv-cache). מה שפותח הלאה: Delta Rule (m7-delta-rule) מוסיף decay על \(S_t\) כדי לשכוח מידע ישן, ו-Gated DeltaNet (m7-gated-deltanet) מוסיף gating מלא. ה-Mamba SSM (m7-ssm-mamba) הוא גישה משלימה שמגיע מכיוון state space models.

<!-- audited -->
