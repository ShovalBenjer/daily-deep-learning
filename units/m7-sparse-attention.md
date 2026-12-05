# קשב דליל
יש פסקה ראשונה בחוזה שמשפיעה על כל הסעיפים שאחריה. קשב דליל נותן לה קשר ישיר לכולם.

## מה תדע בסוף
תסביר כיצד **Sparse Attention, קשב דליל** מורידה את עלות ה-attention מ-\(O(n^2)\) ל-\(O(n \cdot k)\) תוך שמירה על ערוצי מידע ארוכי-טווח דרך **Global Tokens, טוקנים גלובליים**. תדע את שלושת סוגי הקשרים (מקומי, גלובלי, אקראי), תבין את הדפוסים Longformer ו-BigBird, ותדע מתי כל אחד מהם כדאי בהשוואה ל-full attention ול-Flash Attention.

## האינטואיציה
Full attention הוא כמו ועידה שבה כל משתתף מדבר עם כל משתתף אחר. עבור \(n = 4096\) משתתפים, זה \(16{,}777{,}216\) שיחות. בלתי אפשרי בזמן סביר.

**Sliding Window Attention** (הוצגה ביחידה הקודמת) פותרת את זה: כל משתתף מדבר רק עם שכניו הקרובים. זה עובד לרוב המקרים, אבל מה קורה עם הדוברת שפותחת את הועידה, שדבריה רלוונטיים לכולם ללא קשר למקום ישיבתם?

**Sparse Attention, קשב דליל** מוסיפה שתי שכבות על גבי החלון המקומי:

1. **Global Tokens, טוקנים גלובליים**: כמה "שגרירים" שמדברים עם כולם ועליהם כולם מדברים. הם אוספים מידע מכל הרצף ומשדרים אותו חזרה. בלונגפורמר: `[CLS]`, `[SEP]`, ומילות שאלה ב-QA.
2. **Random Tokens, טוקנים אקראיים** (ב-BigBird): כל משתתף מדבר גם עם 2-3 זרים אקראיים. זה יוצר "גשרים" עקיפים שמאפשרים מידע להגיע דרך מסלולים לא ישירים.

שלושת הסוגים ביחד (מקומי + גלובלי + אקראי) מאפשרים מידע להגיע מכל מקום לכל מקום, בעלות \(O(n \cdot k)\) במקום \(O(n^2)\), כאשר \(k\) קבוע שאינו תלוי ב-\(n\).

## הפורמליזם

**Attention Mask, מסכת קשב** \(M \in \{0, 1\}^{n \times n}\): מטריצה שבה \(M[i, j] = 1\) אם טוקן \(i\) רשאי לשים לב לטוקן \(j\), ו-\(0\) אם לא. Full attention מכיל מסכה שכולה \(1\). Sparse attention מכיל מסכה דלילה.

### שלושת הדפוסים הקנוניים

**דפוס מקומי (Local window):**
\[M_{\text{local}}[i, j] = \mathbf{1}\bigl[|i - j| \leq w\bigr]\]
כל שורה מכילה לכל היותר \(2w + 1\) כניסות שאינן אפס.

**דפוס גלובלי (Global tokens):**
נגדיר קבוצת טוקנים גלובליים \(G \subseteq \{0, \ldots, n-1\}\). אז:
\[M_{\text{global}}[i, j] = \mathbf{1}[i \in G] \lor \mathbf{1}[j \in G]\]
כל טוקן גלובלי רואה את כולם, וכולם רואים כל טוקן גלובלי.

**דפוס אקראי (Random attention):**
לכל שורה \(i\) בוחרים קבוצה אקראית \(R_i\) בגודל \(r\):
\[M_{\text{rand}}[i, j] = \mathbf{1}[j \in R_i]\]

### דפוסי Longformer ו-BigBird

**Longformer** (Beltagy et al., 2020) = מקומי + גלובלי:
\[M_{\text{Longformer}} = M_{\text{local}} \lor M_{\text{global}}\]

**BigBird** (Zaheer et al., 2020) = מקומי + גלובלי + אקראי:
\[M_{\text{BigBird}} = M_{\text{local}} \lor M_{\text{global}} \lor M_{\text{rand}}\]

BigBird הוכח כ-**Turing Complete, שלם בתורינג** עבור כל בחירת \(w, |G|, r\) כאשר \(|G| + r + w = \Omega(\log n)\): הוא יכול לחשב כל פונקציה שניתן לחשב ב-full attention.

### עלות השוואתית

| גרסה | כניסות שאינן אפס | סיבוכיות |
|------|-----------------|-----------|
| Full | \(n^2\) | \(O(n^2)\) |
| Sliding Window | \(n(2w+1)\) | \(O(n \cdot w)\) |
| Longformer | \(n(2w+1) + \lvert G \rvert \cdot n\) | \(O\bigl(n(w + \lvert G \rvert)\bigr)\) |
| BigBird | \(n(2w+1+r) + \lvert G \rvert \cdot n\) | \(O\bigl(n(w + r + \lvert G \rvert)\bigr)\) |

כל הסיבוכיויות ליניאריות ב-\(n\) כאשר \(w, r, |G|\) קבועים.

## דוגמה מחושבת

נניח \(n = 8\) טוקנים, \(w = 1\) (חלון של שכן אחד לכל צד), \(G = \{0\}\) (טוקן 0 גלובלי), ללא טוקנים אקראיים.

**מסכת Longformer (1 = מותר, 0 = חסום):**

```
       0  1  2  3  4  5  6  7
  0  [ 1  1  1  1  1  1  1  1 ]  (גלובלי: רואה את כולם)
  1  [ 1  1  1  0  0  0  0  0 ]  (global=0, local=[0,1,2])
  2  [ 1  0  1  1  0  0  0  0 ]  (global=0, local=[1,2,3])
  3  [ 1  0  0  1  1  0  0  0 ]  (global=0, local=[2,3,4])
  4  [ 1  0  0  0  1  1  0  0 ]  (global=0, local=[3,4,5])
  5  [ 1  0  0  0  0  1  1  0 ]  (global=0, local=[4,5,6])
  6  [ 1  0  0  0  0  0  1  1 ]  (global=0, local=[5,6,7])
  7  [ 1  0  0  0  0  0  1  1 ]  (global=0, local=[6,7])
```

סה"כ כניסות: \(8 + 7 \times 3 = 29\), במקום \(8^2 = 64\). לרצפים ארוכים, החיסכון גדל: עבור \(n = 4096\), \(w = 64\), \(|G| = 2\):

\[\text{Full: } 4096^2 \approx 16.8 \text{ מיליון}, \quad \text{Longformer: } 4096 \times (129 + 2) \approx 537 \text{ אלף}\]

פחות מ-4% מהחישובים של full attention.

**קוד Python עם PyTorch:**

```python
import torch

n, w = 8, 1
rows = torch.arange(n).unsqueeze(1)  # [n, 1]
cols = torch.arange(n).unsqueeze(0)  # [1, n]

local_mask  = (rows - cols).abs() <= w          # [n, n]
global_mask = torch.zeros(n, n, dtype=torch.bool)
global_mask[0, :] = True   # טוקן 0 רואה את כולם
global_mask[:, 0] = True   # כולם רואים טוקן 0

sparse_mask = local_mask | global_mask           # [n, n]

Q = torch.randn(n, 4)
K = torch.randn(n, 4)
scores = Q @ K.T / 4**0.5

masked = scores.masked_fill(~sparse_mask, float('-inf'))
attn = masked.softmax(dim=-1)                    # [n, n]
# attn[1] מרוכז ב-cols 0,1,2 בלבד
print(attn[0])   # שורה 0 (גלובלי): שמים לב לכל 8 הטוקנים
print(attn[3])   # שורה 3: רק 0,2,3,4 יקבלו משקל > 0
```

## המקרה שמפיל את האינטואיציה

ההנחה של קשב דליל היא שמידע ארוך-טווח זורם דרך הטוקנים הגלובליים. זה נכון כשיש "נקודות ציר" ברורות, כמו `[CLS]` ב-classification או מילות שאלה ב-QA.

**מקרה שמפיל:** קוד תוכנה עם תלות רחוקה שאינה עוברת דרך טוקן גלובלי.

```python
class Calculator:
    def __init__(self):
        self.result = 0        # שורה 1: הגדרה ראשונית

    # ... 300 שורות של מתודות אחרות ...

    def reset(self):
        self.result = 0        # שורה 302: אותו שם, מרחק 301 שורות
```

טוקני `self.result` בשורה 302 צריכים להתייחס להגדרה בשורה 1. אין ביניהם טוקן גלובלי, ומסכת local לא מכסה מרחק כזה. Full attention הוא המודל היחיד שמגיב לזה ישירות.

זו הסיבה המרכזית שמודלי קוד (Codex, DeepSeek Coder) משתמשים ב-full attention ומסתמכים על Flash Attention לצמצום עלויות, ולא על sparse attention.

## טעויות נפוצות

1. **שכחת טוקנים גלובליים**: דפוס local בלבד (Sliding Window) חוסם מידע ארוך-טווח. BigBird ו-Longformer עבדו כי הוסיפו טוקנים גלובליים. מסכת local ללא global מכשילה את רוב משימות ה-NLP.

2. **שימוש ב-sparse attention לרצפים קצרים**: לרצפים עד כ-512 טוקן, full attention מהיר ואין חיסכון אמיתי בזיכרון. Sparse attention מוסיפה מורכבות בלי תועלת.

3. **הנחה שהיישום מהיר ב-GPU אוטומטית**: מסכות דלילות ב-PyTorch סטנדרטי ממלאות ב-\(-\infty\) ומחשבות softmax על כל הכניסות, כך שאין חיסכון בזמן. יישום יעיל דורש ספריות ייעודיות כגון `xformers` או `FlashAttention` עם תמיכת block sparsity.

4. **בלבול עם quantized attention**: כיווץ bits (quantization) מוריד דיוק חישובי; sparse attention מוריד את מספר הזוגות שמחושבים. שני רעיונות שונים שניתן לשלב, אך אינם מחליפים זה את זה.

## מתי זה לא משנה

**עדיף full attention:**
- רצפים קצרים (פחות מ-512 טוקן): הפרש העלות זניח.
- משימות שדורשות כל-לכל: NLI עם שתי משפטות, classification קצרה.
- כשלא ניתן לזהות טוקנים גלובליים מתאימים.

**האלטרנטיבה הנפוצה כיום**: Flash Attention (Dao et al., 2022) מחשב full attention בזיכרון \(O(n)\) על ידי חלוקת tiles ל-SRAM, ללא כל אובדן דיוק. לרוב מודלי ה-foundation של היום (GPT-4, Claude, Gemini) Flash Attention עדיפה על Sparse Attention בגלל פשטות ואיכות.

## חיבור

יחידה זו מרחיבה את **Sliding Window Attention** על ידי הוספת גמישות: טוקנים גלובליים שמחברים בין קצוות הרצף. יחד הם יוצרים ספרסיפיקציה שמאגדת מידע מקומי וארוך-טווח ב-\(O(n)\).

ביחידות הבאות: **KV sharing across layers** ו-**Linear Attention**, שתיהן פרדיגמות אחרות להוריד עלויות. ההיכרות עם sparse attention ועם המתח בין locality לגלובליות חיונית להבין מדוע כל גישה בוחרת את הפשרה שלה.

```quiz
{"id":"u-m7-sparse-attention-q1","tree":"craft","skill":"pytorch","q":"בדפוס Longformer, איזה סוג טוקן רשאי לשים לב לכל הטוקנים האחרים ברצף?","options":["טוקן local: רק לשכניו הקרובים","טוקן global: לכל הרצף כולו","טוקן random: לקבוצה אקראית בגודל r","שאף טוקן לא עושה זאת ב-Longformer"],"answer":1,"explain":"טוקן global ב-Longformer רואה את כל הרצף וכל הרצף רואה אותו. זו המהות של global token: הוא נושא מידע שמחייב ידע כלל-רצפי. בלעדיו, Sliding Window בלבד היה חוסם מידע ארוך-טווח לחלוטין."}
```

```fillin
{"id":"u-m7-sparse-attention-f1","tree":"craft","skill":"pytorch","prompt":"הדפוס שמשלב local + global + random tokens ונקרא על שם ציפור גדולה הוא _______.","answer":"BigBird","alt":["big bird","bigbird","big-bird"],"explain":"BigBird (Zaheer et al. 2020) משלב שלושת הדפוסים. הוא הוכח כ-Turing Complete ב-attention. שמו הוא הומאז'ל לדמות מ-Sesame Street, כחלק ממסורת שמות גוגל."}
```

```concepts
{"items":[{"id":"c-sparse-attention","t":"Sparse Attention","he":"קשב דליל","d":"דפוס attention שמחשב רק תת-קבוצה מובנית של זוגות (i,j), מוריד עלות מ-O(n²) ל-O(n·k)","rel":["c-local-attention","c-sliding-window-attn","c-mha"],"node":"llm-core"},{"id":"c-global-attention","t":"Global Token","he":"טוקן גלובלי","d":"טוקן שרואה ומוראה מכל טוקן ברצף; מאפשר זרימת מידע ארוכת-טווח ב-Longformer ו-BigBird","rel":["c-sparse-attention","c-sliding-window-attn"],"node":"llm-core"},{"id":"c-bigbird-pattern","t":"BigBird Pattern","he":"דפוס BigBird","d":"שילוב local+global+random attention; הוכח כ-Turing Complete עבור attention, מוריד עלות ל-O(n)","rel":["c-sparse-attention","c-global-attention","c-local-attention"],"node":"llm-core"}]}
```
