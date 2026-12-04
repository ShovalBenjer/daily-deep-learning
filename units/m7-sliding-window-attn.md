# קשב חלון מחליק
Full attention גובה מחיר ריבועי מכל זוג טוקנים. Sliding window attention גובה אותו רק מהשכנים.

## מה תדע בסוף
תוכל להסביר מדוע \(O(n^2)\) של full self-attention הוא צוואר בקבוק לרצפים ארוכים, מה sliding window attention מגביל, ואיך זה מוריד את העלות ל-\(O(n \cdot w)\). תדע גם באיזה מקרים ההגבלה שוברת את המודל, ומה המודלים הנפוצים עושים במקום.

## האינטואיציה
דמיין שאתה קורא ספר עם מנורת ראש שמאירה רק חמישה עמודים סביבך. את רוב ההקשר שאתה צריך תמצא שם: המשפט הקודם, הפסקה הנוכחית, מה בא אחרי. עמודים מרוחקים הם נדירים.

**Full self-attention** הוא כמו קורא שמחזיק את כל הספר בראשו בבת אחת. לרצף של \(n\) טוקנים, הוא מחשב \(n^2\) זוגות של קשב. לרצף של 32,768 טוקנים, זה מעל מיליארד חישובים לשכבה אחת, שרק מחציתם בדרך כלל מועילים.

**Sliding window attention, קשב חלון מחליק** מגביל כל טוקן לראות רק \(w\) טוקנים לפניו ו-\(w\) טוקנים אחריו. המנורה נשארת קבועה, אבל היא זזה עם הקריאה. עבור \(w = 128\) ו-\(n = 32{,}768\), העלות יורדת מ-\(n^2\) ל-\(n \cdot (2w + 1)\): כלומר מ-1,073 מיליון ל-8.4 מיליון, פחות מאחוז אחד.

## הפורמליזם

**Sliding Window Attention, קשב חלון מחליק** הוא מנגנון attention שבו טוקן \(i\) רשאי לשים לב רק לטוקנים בתחום:

\[\text{window}(i, w) = \bigl[\max(0,\; i - w),\;\; \min(n-1,\; i + w)\bigr]\]

כאשר:
- **window size, גודל החלון** \(w\) הוא המרחק המקסימלי לכל כיוון (one-sided)
- \(n\) הוא אורך הרצף
- כל שורה של מטריצת ה-attention מקבלת לכל היותר \(2w + 1\) כניסות שאינן אפס

**מורכבות:** full self-attention דורש \(O(n^2 \cdot d)\) בזמן ובזיכרון. Sliding window attention דורש \(O(n \cdot w \cdot d)\), ליניארי ב-\(n\) כאשר \(w\) קבוע.

**Causal sliding window (חלון חד-צדדי):** בהסקה אוטו-רגרסיבית (יצירת טקסט) טוקן \(i\) יכול לראות רק טוקנים עד מיקום \(i\). לכן החלון הופך ל:

\[\text{causal\_window}(i, w) = \bigl[\max(0,\; i - w),\;\; i\bigr]\]

זו הגרסה שמיסטרל 7B משתמשת בה, בשילוב עם rolling buffer KV cache שגודלו \(w\).

## דוגמה מחושבת

נניח \(n = 8\) טוקנים (אינדקסים 0 עד 7) ו-\(w = 2\). לכל טוקן, החלון אחרי clipping:

| טוקן | טווח גולמי \([i-2, i+2]\) | אחרי clipping | מספר טוקנים |
|------|---------------------------|---------------|--------------|
| 0    | \([-2,\; 2]\)              | \([0,\; 2]\)  | 3            |
| 1    | \([-1,\; 3]\)              | \([0,\; 3]\)  | 4            |
| 2    | \([0,\; 4]\)               | \([0,\; 4]\)  | 5            |
| 3    | \([1,\; 5]\)               | \([1,\; 5]\)  | 5            |
| 4    | \([2,\; 6]\)               | \([2,\; 6]\)  | 5            |
| 5    | \([3,\; 7]\)               | \([3,\; 7]\)  | 5            |
| 6    | \([4,\; 8]\)               | \([4,\; 7]\)  | 4            |
| 7    | \([5,\; 9]\)               | \([5,\; 7]\)  | 3            |

סה"כ כניסות: \(3+4+5+5+5+5+4+3 = 34\), במקום \(8^2 = 64\) ב-full attention. עבור \(n \gg w\), החלון מייצר \(\approx (2w+1) / n\) מהזוגות.

**מימוש ב-PyTorch:**

```python
import torch

n, d, w = 8, 4, 2
Q = torch.randn(n, d)
K = torch.randn(n, d)
V = torch.randn(n, d)

# מסכה: True עבור מיקומים מחוץ לחלון (יחסם ל-inf-)
mask = torch.ones(n, n, dtype=torch.bool)
for i in range(n):
    lo = max(0, i - w)
    hi = min(n - 1, i + w)
    mask[i, lo : hi + 1] = False   # False = מותר לראות

scores = (Q @ K.T) / d ** 0.5
scores = scores.masked_fill(mask, float("-inf"))
attn = torch.softmax(scores, dim=-1)
out = attn @ V
```

ב-production, kernels כמו FlashAttention-2 אינם מחשבים כלל את הרצועות שמחוץ לחלון, ואינם מאחסנים את המטריצה המלאה.

## המקרה שמפיל את האינטואיציה

ב-NLP רגיל, ההקשר הקרוב הוא הרלוונטי ביותר. אבל לא תמיד.

**Summarization:** אם הטוקן הראשון הוא כותרת המסמך, הוא צריך לשים לב לטוקן האחרון (המשפט המסכם). עם \(w = 128\) ו-\(n = 8{,}192\), הטוקן הראשון אינו יכול לראות אף טוקן מעבר למיקום 128. 63 שכבות לא יספיקו לסגור את הפער.

**Question Answering:** שאלה בראש המסמך עשויה להסתמך על תשובה בסופו. Pure sliding window סוגרת אותה מהתשובה.

הפתרונות בשימוש:

- **Global tokens (Longformer):** מספר טוקנים ייעודיים (למשל `[CLS]`) שרשאים לשים לב לכל הרצף, וכל הרצף שם לב אליהם. עלות: \(O(n \cdot g)\) עבור \(g\) טוקנים גלובליים.
- **Hierarchical chunking:** מחלקים את המסמך לחתיכות, מחשבים attention בתוך כל חתיכה, מסכמים כל חתיכה, ומחשבים attention מעל הסיכומים.
- **Approximate global (BigBird):** מוסיפים random attention בנוסף לחלון, כך שמידע יכול "לנוע" דרך מספר שכבות.

## טעויות נפוצות

1. **"Sliding window מאפשר context window ארוך ללא הגבלה."** לא נכון. טוקנים שמרוחקים ביותר מ-\(w\) מיקומים אינם יכולים לתקשר ישירות. לסגור פער של 32K טוקנים ב-\(w = 128\) צריך 256 שכבות.

2. **"w הוא גודל החלון המלא."** בחלק מהמקורות \(w\) הוא one-sided (החלון כולו הוא \(2w+1\)), בחלק הוא הרוחב המלא. קרא את ה-API לפני שאתה מניח.

3. **"Mistral 7B לא צריך KV cache כי הוא משתמש ב-SWA."** ההפך נכון: Mistral 7B משתמש ב-rolling buffer KV cache שגודלו \(w\). זה יישום של SWA להסקה, אבל ה-KV cache עדיין קיים, רק בגודל קבוע.

4. **"Full attention תמיד מדויק יותר מ-SWA לכן עדיף."** עבור רצפים ארוכים, full attention פשוט לא נכנס לזיכרון ה-GPU. SWA מאפשר מה-full attention לא יכול לרוץ בכלל.

## מתי זה לא משנה

- **רצפים קצרים (\(n < 2{,}048\)):** full attention מהיר מספיק, SWA לא מוסיף ערך.
- **GPT-style generation עם context קצר:** KV cache מסורתי מספיק ואין צורך לחסוך.
- **משימות שדורשות global context:** summarization כבדה, NLI על מסמכים ארוכים, כל מקום שבו token_0 חייב לראות token_n.

כשמדברים על **context length scaling** (Llama 3, Claude), הפתרון הנפוץ יותר כיום הוא RoPE scaling עם full attention על חלון שבו הסיבויות מחושבות מחדש, ולא pure SWA.

## חיבור

הבנת KV cache (m7-kv-cache) מכינה אותך לכאן: SWA מגביל את גודל ה-KV cache ל-\(w\), שזה מה שמאפשר ל-Mistral 7B להריץ rolling buffer בגודל קבוע. ה-attention עצמו (MHA, m7-mha-mqa-gqa) נשאר זהה במבנה, רק המסכה משתנה.

מכאן הכיוונים הם: **sparse attention** (m7-sparse-attention, מסכות גמישות יותר), **linear attention** (m7-linear-attention, מקרב את softmax לסיבוכיות ליניארית), ו-**SSM/Mamba** (m7-ssm-mamba, שמחליף את attention לחלוטין).

```quiz
{"id":"u-m7-sliding-window-attn-q1","tree":"craft","skill":"pytorch","q":"What is the computational complexity of sliding window attention for a sequence of n tokens, window size w, and embedding dimension d?","options":["O(n² · d)","O(n · w · d)","O(w² · d)","O(n · log(n) · d)"],"answer":1,"explain":"Sliding window attention limits each token to at most 2w+1 neighbors, so total work is O(n · (2w+1) · d) = O(n · w · d). Full self-attention is O(n² · d)."}
```

```quiz
{"id":"u-m7-sliding-window-attn-q2","tree":"craft","skill":"pytorch","q":"ברצף של n=8 טוקנים עם גודל חלון w=2, כמה טוקנים רואה טוקן מספר 5 (אינדקס 0)?","options":["2 טוקנים","3 טוקנים","4 טוקנים","5 טוקנים"],"answer":3,"explain":"הטווח הוא [max(0,5-2), min(7,5+2)] = [3,7], שמכיל את הטוקנים 3,4,5,6,7 - סה\"כ 5 טוקנים."}
```

```concepts
{"items":[{"id":"c-sliding-window-attn","t":"Sliding Window Attention","he":"קשב חלון מחליק","d":"כל טוקן שם לב רק לשכניו בתוך חלון ברוחב w, מה שמוריד את מורכבות ה-attention מ-O(n²) ל-O(n·w)","rel":["c-kv-cache","c-mha","c-local-attention"],"node":"llm-core"},{"id":"c-local-attention","t":"Local Attention","he":"קשב מקומי","d":"מנגנון attention שמגביל כל טוקן לאינטראקציה עם שכנים קרובים בלבד, בניגוד ל-global attention","rel":["c-sliding-window-attn","c-mha"],"node":"llm-core"}]}
```

<!-- audited -->
