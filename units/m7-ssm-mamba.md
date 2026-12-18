# מודלי מצב: Mamba-2 ו-Mamba-3
ה-KV cache גדל עם כל טוקן, ו-Mamba שואל שאלה הפוכה: מה אם הזיכרון היה מחברת בגודל קבוע, וההחלטה מה למחוק ומה לכתוב נלקחת מהטוקן עצמו?

## מה תדע בסוף
תוכל לכתוב את הרקורסיה \(h_t = \bar{A}_t h_{t-1} + \bar{B}_t x_t\), לחשב אותה ידנית על ארבעה טוקנים, ולהסביר מדוע ה-"selective" ב-Mamba הוא ההבדל בינו לבין SSM קלאסי, ומדוע Mamba-2 הוא קרוב משפחה של linear attention.

## האינטואיציה
דמיין מחברת עם מספר קבוע של שורות. לפני שאתה קורא מילה חדשה, אתה מחליט לפי המילה עצמה שני דברים: כמה מהכתוב במחברת למחוק, וכמה מהמילה החדשה להעתיק פנימה. בסוף כל מילה אתה עונה על שאלה רק מתוך המחברת, בלי לחזור לטקסט המקורי.

זו כל התמונה, ונשמור אותה לאורך כל היחידה:

- **המחברת** היא ה-**state, מצב**, \(h_t\), בגודל קבוע שלא תלוי באורך הטקסט.
- **המחיקה** היא ה-**decay, דעיכה**, \(\bar{A}_t\), מספר בין 0 ל-1.
- **ההעתקה** היא ה-**write, כתיבה**, \(\bar{B}_t x_t\).
- **ההחלטה לפי המילה** היא ה-**selectivity, סלקטיביות**, והיא הרעיון של Mamba.

Transformer הוא ההפך: הוא לא מוחק כלום, הוא שומר את כל הטקסט ומחפש בו בכל פעם. מדויק, אבל הספר גדל.

## ההגדרות המדויקות

**State space model, מודל מרחב מצבים** (SSM) מגיע מתורת הבקרה. בזמן רציף:

\[h'(t) = A\,h(t) + B\,x(t), \qquad y(t) = C\,h(t)\]

כאן \(x\) הקלט, \(h \in \mathbb{R}^N\) המצב, \(y\) הפלט, ו-\(A, B, C\) מטריצות נלמדות. \(N\) הוא **state size, גודל המצב**.

טקסט הוא רצף בדיד, לכן עושים **discretization, דיסקרטיזציה** עם **step size, גודל צעד** \(\Delta > 0\). הנוסחה הסטנדרטית, **ZOH (zero-order hold)**:

\[\bar{A} = e^{\Delta A}, \qquad \bar{B} = (\Delta A)^{-1}\bigl(e^{\Delta A} - I\bigr)\,\Delta B\]

ומתקבלת רקורסיה בדידה:

\[h_t = \bar{A}\,h_{t-1} + \bar{B}\,x_t, \qquad y_t = C\,h_t\]

במקרה סקלרי עם \(A = -1\) ו-\(B = 1\) מתקבל \(\bar{A} = e^{-\Delta}\) ו-\(\bar{B} = 1 - e^{-\Delta}\). שים לב ש-\(\Delta\) קובע את שניהם יחד: \(\Delta\) גדול נותן \(\bar{A}\) קרוב ל-0 (מוחקים כמעט הכול) ו-\(\bar{B}\) קרוב ל-1 (כותבים כמעט הכול). \(\Delta\) קטן נותן את ההפך: מתעלמים מהטוקן ושומרים את המצב.

### מ-S4 ל-Mamba: הפרמטרים תלויי קלט

ב-SSM קלאסי (S4) הפרמטרים \(\Delta, A, B, C\) קבועים לכל הטוקנים. מודל כזה הוא **LTI, linear time-invariant**, והוא שקול ל-convolution עם גרעין קבוע, מה שמאפשר לאמן אותו מהר ב-FFT. אבל גרעין קבוע לא יכול להחליט "הטוקן הזה חשוב, הזה רעש".

**Mamba** (Gu ו-Dao, 2023) שובר את ה-LTI: \(\Delta_t, B_t, C_t\) מחושבים מהטוקן הנוכחי על ידי שכבות לינאריות קטנות:

\[\Delta_t = \operatorname{softplus}(W_\Delta x_t), \quad B_t = W_B x_t, \quad C_t = W_C x_t\]

זו ה-**selective scan** (שכבת S6). המחיר: אין יותר גרעין קבוע, אז אין convolution. פותרים זאת עם **parallel scan, סריקה מקבילית**. הזוג \((a, b)\) מייצג את הצעד \(h \mapsto a h + b\), וההרכבה

\[(a_2, b_2) \circ (a_1, b_1) = (a_2 a_1,\; a_2 b_1 + b_2)\]

היא אסוציאטיבית. אסוציאטיביות פירושה שאפשר לחבר צעדים בעץ ולא בשורה, כלומר \(O(\log T)\) שלבים מקביליים במקום \(T\) שלבים טוריים. בפועל Mamba מיישם זאת ב-kernel שרץ על ה-SRAM של ה-GPU ולא כותב את המצבים הביניים ל-HBM.

### Mamba-2: SSD

ב-**Mamba-2** (Dao ו-Gu, 2024, "Transformers are SSMs") מצמצמים את \(A\) לסקלר \(a_t \in (0,1)\) לכל טוקן ולכל ראש. אז פתיחת הרקורסיה נותנת:

\[y_t = \sum_{s \le t} \Bigl(\prod_{r=s+1}^{t} a_r\Bigr)\,(C_t \cdot B_s)\, x_s\]

זה בדיוק **linear attention עם מסכת דעיכה**: \(C_t\) משחק את תפקיד ה-query, \(B_s\) את ה-key, \(x_s\) את ה-value, והמכפלה \(\prod a_r\) היא משקל שדועך עם המרחק. הכתיבה המטריצית היא \(y = (L \circ C B^\top)\,x\) כאשר \(L_{ts} = \prod_{r=s+1}^{t} a_r\) למטה מהאלכסון. זו **דואליות, duality** בין שני העולמות, ושמה **SSD (state space duality)**. היתרון המעשי: אפשר לחשב בצורת matmul על chunks, וזה מנצל Tensor Cores.

הקשר ליחידה הקודמת: Gated DeltaNet מוסיף ל-linear attention גם חוק דלטא (מחיקה ממוקדת של מפתח), ו-Mamba-2 מסתפק בשער דעיכה סקלרי. אותה משפחה, כוונון אחר של הקיבולת.

### Mamba-3

Mamba-3 (2026) ממשיך באותו כיוון של שיפור הרקורסיה. לפי הפרסום הכיוונים הם דיסקרטיזציה אקספרסיבית יותר, מצב עם ערכים מרוכבים, ונוסחת MIMO שמעלה את עוצמת החישוב לכל קריאת זיכרון. את הפרטים הנוסחאיים יש לקרוא במאמר המקורי ולא להסתמך על סיכום זה.

```concepts
{"items":[{"id":"c-ssm","t":"State Space Model","he":"מודל מרחב מצבים","d":"רקורסיה h_t = A h_{t-1} + B x_t עם פלט y_t = C h_t, מצב בגודל קבוע שלא תלוי באורך הקשר","rel":["c-kv-cache","c-selective-scan"],"node":"llm-core"},{"id":"c-zoh-discretization","t":"ZOH discretization","he":"דיסקרטיזציה ZOH","d":"הופכת SSM רציף לבדיד דרך step size: A-bar = exp(delta A), ו-delta גדול פירושו לשכוח יותר ולכתוב יותר","rel":["c-ssm","c-selective-scan"],"node":"llm-core"},{"id":"c-selective-scan","t":"Selective scan","he":"סריקה סלקטיבית","d":"SSM שבו delta, B ו-C מחושבים מהטוקן הנוכחי, ולכן המודל בוחר מה לזכור ומה לשכוח; מחייב parallel scan ולא convolution","rel":["c-ssm","c-parallel-scan","c-linear-attention"],"node":"llm-core"},{"id":"c-parallel-scan","t":"Parallel scan","he":"סריקה מקבילית","d":"חישוב רקורסיה לינארית ב-O(log T) שלבים בזכות הרכבה אסוציאטיבית של צעדים (a, b)","rel":["c-selective-scan"],"node":"llm-core"},{"id":"c-mamba2-ssd","t":"Mamba-2 SSD","he":"דואליות מרחב מצבים","d":"SSM עם decay סקלרי לכל ראש שווה ל-linear attention עם מסכת דעיכה, ולכן מחושב כ-matmul על chunks","rel":["c-ssm","c-linear-attention"],"node":"llm-core"}]}
```

## דוגמה מחושבת
סקלר \(N = 1\), \(A = -1\), \(B_t = C_t = 1\). לכן \(\bar{A}_t = e^{-\Delta_t}\) ו-\(\bar{B}_t = 1 - e^{-\Delta_t}\). ארבעה טוקנים: \(x = [4,\, 7,\, 2,\, 5]\). הטוקן הראשון הוא "העובדה" שחשוב לזכור, השני הוא רעש.

**מודל סלקטיבי.** \(\Delta = [1,\, 0.1,\, 0.1,\, 2]\), כלומר המודל "מבין" שטוקנים 2 ו-3 לא חשובים.

| t | \(\Delta_t\) | \(\bar{A}_t\) | \(\bar{B}_t\) | חישוב | \(h_t\) |
|---|---|---|---|---|---|
| 1 | 1 | 0.368 | 0.632 | \(0.368 \cdot 0 + 0.632 \cdot 4\) | 2.528 |
| 2 | 0.1 | 0.905 | 0.095 | \(0.905 \cdot 2.528 + 0.095 \cdot 7\) | 2.953 |
| 3 | 0.1 | 0.905 | 0.095 | \(0.905 \cdot 2.953 + 0.095 \cdot 2\) | 2.862 |
| 4 | 2 | 0.135 | 0.865 | \(0.135 \cdot 2.862 + 0.865 \cdot 5\) | 4.710 |

פירוק \(h_3 = 2.862\) לפי מקור: הטוקן הראשון תורם \(2.528 \cdot 0.905^2 = 2.07\), הרעש בטוקן 2 תורם \(0.666 \cdot 0.905 = 0.60\), והטוקן השלישי \(0.19\). העובדה מהטוקן 1 היא 72 אחוז מהמחברת. בטוקן 4, \(\Delta = 2\) הוא "דף חדש": 92 אחוז מ-\(h_4\) מגיע מהטוקן החדש.

**מודל LTI, \(\Delta = 0.5\) קבוע.** \(\bar{A} = 0.607\), \(\bar{B} = 0.393\).

\(h_1 = 1.574\), \(h_2 = 0.607 \cdot 1.574 + 0.393 \cdot 7 = 3.709\), \(h_3 = 0.607 \cdot 3.709 + 0.393 \cdot 2 = 3.037\).

הפירוק של \(h_3\): טוקן 1 תורם \(1.574 \cdot 0.607^2 = 0.58\), הרעש בטוקן 2 תורם \(2.75 \cdot 0.607 = 1.67\). כאן העובדה היא רק 19 אחוז מהמחברת והרעש גדול ממנה פי שלושה, כי מודל קבוע לא יכול להבחין ביניהם.

**ובזיכרון.** עבור \(d_{model} = 1024\), \(d_{inner} = 2048\), ראשים בגודל 64 ו-\(N = 128\): המצב הוא \(32 \cdot 64 \cdot 128 = 262{,}144\) איברים, כלומר 0.5MB ב-bf16 לשכבה, קבוע. ה-KV cache של attention מלא באותו רוחב הוא \(2 \cdot 1024 \cdot 2 = 4\text{KB}\) לטוקן לשכבה. נקודת האיזון היא \(0.5\text{MB} / 4\text{KB} = 128\) טוקנים. בהקשר של 128K טוקנים ה-KV cache הוא 512MB לשכבה מול 0.5MB.

```quiz
{"id":"u-m7-ssm-mamba-q1","tree":"craft","skill":"pytorch","q":"ב-Mamba, מה קורה למצב h כאשר המודל מחשב Delta_t גדול מאוד עבור הטוקן הנוכחי?","options":["A-bar מתקרב ל-1 והמצב נשמר כמעט ללא שינוי, והטוקן החדש כמעט לא נכתב","A-bar מתקרב ל-0 ו-B-bar מתקרב לערך הגדול שלו, כך שהמצב הישן כמעט נמחק והטוקן החדש נכתב","A-bar ו-B-bar שניהם מתקרבים ל-0 והמצב מתאפס בלי כתיבה","הערך של Delta_t לא משפיע על A-bar אלא רק על C_t"],"answer":1,"explain":"A-bar = exp(Delta A) עם A שלילי, ולכן Delta גדול נותן A-bar קרוב ל-0 (שכחה). B-bar גדל עם Delta (ב-A=-1 ו-B=1: 1-exp(-Delta)), כלומר כתיבה חזקה. Delta קטן הוא ההפך: מתעלמים מהטוקן ושומרים את המצב."}
```

```quiz
{"id":"u-m7-ssm-mamba-q2","tree":"craft","skill":"pytorch","q":"מדוע Mamba לא יכול להשתמש ב-convolution עם FFT לאימון כמו S4, ומה משמש במקומו?","options":["כי המצב גדול מדי, ולכן משתמשים ב-KV cache","כי הפרמטרים תלויים בקלט, אין גרעין קבוע, ולכן משתמשים ב-parallel scan על הרכבה אסוציאטיבית של הצעדים","כי Mamba אינו לינארי ברקורסיה, ולכן חייבים לרוץ טוקן אחרי טוקן גם באימון","כי ה-FFT לא עובד על טקסט, רק על תמונות"],"answer":1,"explain":"שקילות ל-convolution דורשת פרמטרים קבועים (LTI). ב-Mamba Delta, B, C תלויים בטוקן, אבל הרקורסיה עדיין לינארית במצב, והצעדים (a, b) מורכבים אסוציאטיבית, ולכן parallel scan נותן O(log T) שלבים."}
```

```quiz
{"id":"u-m7-ssm-mamba-q3","tree":"craft","skill":"pytorch","q":"Which statement best describes the relationship between Mamba-2 (SSD) and linear attention?","options":["Mamba-2 uses softmax attention over a fixed window, so it is unrelated to linear attention","Mamba-2 with a scalar per-head decay is equivalent to linear attention with a data-dependent decay mask, where C plays the query, B the key and x the value","Mamba-2 stores a growing KV cache like a Transformer but compresses it with a convolution","Mamba-2 replaces the state with a lookup table indexed by token id"],"answer":1,"explain":"Unrolling the recurrence gives y_t = sum over s<=t of (prod of a_r) (C_t . B_s) x_s, which is a decay-masked linear attention. This duality is what lets Mamba-2 be computed as chunked matrix multiplications."}
```

```fillin
{"id":"u-m7-ssm-mamba-f1","tree":"craft","skill":"pytorch","prompt":"עם A = -1 ו-Delta = 1, חשב A-bar = exp(Delta * A). כתוב מספר עם שתי ספרות אחרי הנקודה.","answer":"0.37","alt":["0.368","0.3679",".37"],"explain":"A-bar = exp(-1) = 0.3679, כלומר אחרי צעד אחד נשארים 37 אחוז מהמצב הקודם. אם Delta = 2 מתקבל 0.135."}
```

<!-- widget-request: algviz: state-scan: a row of tokens with a slider per token for Delta, showing the scalar state h_t as a bar that decays by exp(-Delta) and is written by 1-exp(-Delta), plus a toggle between fixed Delta and per-token Delta -->

## המקרה שמפיל את האינטואיציה
האינטואיציה אומרת: "מחברת עם החלטה חכמה מה למחוק היא תמיד מספיקה, כי אפשר ללמוד לשמור את מה שחשוב".

היא נשברת בשני מקומות.

**האחד, שליפה מדויקת.** המצב הוא \(N \cdot P\) מספרים לכל ראש, בלי קשר לאורך הקלט. אם בהקשר יש אלף זוגות מפתח-ערך ושואלים על אחד מהם, אי אפשר לשמור את כולם במצב בגודל קבוע בלי התנגשויות. Attention פשוט מחפש. מכאן ההמלצה לשלב כמה שכבות attention בתוך מודל Mamba (hybrid), נושא היחידה הבאה בבלוק.

**השני, "לזכור בבטחה" אינו חינמי.** כדי לא למחוק עובדה חשובה, \(\Delta_t\) חייב להיות קטן בטוקנים הבאים, אבל \(\Delta_t\) מחושב מהטוקן הנוכחי בלבד. אם הטוקן הבא נראה "חשוב" (למשל מספר), המודל יכול למחוק את העובדה הישנה. המחברת מחליטה לפי המילה החדשה ולא לפי מה שכבר כתוב בה.

## טעויות נפוצות

**1. "Mamba הוא RNN רגיל כמו LSTM."**
שגוי. ב-LSTM השער תלוי גם במצב הקודם \(h_{t-1}\), ולכן אי אפשר לעשות parallel scan והאימון טורי. ב-Mamba הפרמטרים תלויים רק בקלט \(x_t\), והרקורסיה לינארית ב-\(h\), ולכן הרכבת הצעדים אסוציאטיבית ואפשר לאמן במקביל.

**2. "Delta קטן פירושו שהטוקן חשוב."**
הפוך. \(\Delta\) קטן נותן \(\bar{B}\) קטן, כלומר הטוקן כמעט לא נכתב, ו-\(\bar{A}\) קרוב ל-1, כלומר המצב נשמר. \(\Delta\) קטן אומר "התעלם מהטוקן הזה", \(\Delta\) גדול אומר "זה דף חדש".

**3. "זיכרון קבוע תמיד קטן מ-KV cache."**
רק מעל נקודת איזון. בדוגמה למעלה היא כ-128 טוקנים לשכבה, ומתחתיה ה-KV cache קטן יותר. היתרון של Mamba נבנה בהקשרים ארוכים.

**4. "Mamba-2 הוא אותו Mamba עם קוד מהיר יותר."**
לא. Mamba-2 משנה את המבנה: \(A\) סקלרי לכל ראש במקום אלכסוני בגודל \(N\). הוא מוותר על חלק מהאקספרסיביות ומקבל בתמורה matmuls על Tensor Cores ו-state גדול יותר באותו תקציב.

**5. "אין צורך ב-convolution קצרה כי יש מצב."**
Mamba כן מוסיף convolution קצרה (באורך 4 בדרך כלל) לפני ה-SSM, כדי לתת לכל טוקן הקשר מקומי מיידי שהמצב איטי להרכיב. ה-convolution הזו נשארת גם ב-Mamba-2 ובגרסאות המאוחרות.

## מתי זה לא משנה
- **הקשר קצר (עד אלפי טוקנים):** attention עם FlashAttention מהיר ומדויק, ו-KV cache קטן. אין סיבה להחליף.
- **משימות שליפה כבדות** (needle in a haystack, in-context lookup): attention עדיף, ו-Mamba טהור נחלש. פתרון נפוץ הוא hybrid.
- **חומרה וכלים:** האקוסיסטמה של Transformer (vLLM, quantization, speculative decoding) בשלה יותר. Mamba דורש kernels ייעודיים.

**ה-trade-off מול Transformer:** Mamba נותן \(O(1)\) זמן וזיכרון לטוקן ב-inference ו-\(O(T)\) באימון, מול \(O(T)\) ו-\(O(T^2)\) ב-attention מלא. מחיר: קיבולת זיכרון קבועה.

**מול Gated DeltaNet:** שניהם מצב בגודל קבוע. Gated DeltaNet מוסיף מחיקה ממוקדת של מפתח (חוק דלטא), ו-Mamba-2 מסתפק בדעיכה סקלרית. בראיון, תשובה טובה היא: "שניהם מקרים של linear recurrence, והשאלה היא איך מכוונים כתיבה ומחיקה".

## חיבור
היחידה הזו נמצאת בבלוק M7, הפנימיות של מודלי שפה:

- **KV cache:** הבעיה ש-Mamba בא לפתור, זיכרון שגדל עם ההקשר.
- **m7-gated-deltanet:** אותה משפחת linear recurrence, עם חוק דלטא.
- **הבא בבלוק:** מודלי hybrid שמשלבים שכבות Mamba או DeltaNet עם מספר שכבות attention, כדי לקבל גם \(O(1)\) לטוקן וגם שליפה מדויקת.
