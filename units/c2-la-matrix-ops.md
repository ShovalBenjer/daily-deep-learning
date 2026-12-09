# פעולות מטריצה
כל פעולת ML, מחישוב loss ועד gradient step, הוא כפל מטריצות מתחת לפני השטח.

## מה תדע בסוף

תבין מה מטריצה מייצגת כמיפוי בין מרחבות וקטוריים. תדע לחשב כפל מטריצות ולהסביר למה הוא לא חילופי. תדע מתי מטריצה היא הפיכה ומה column space ו-null space. ותוכל לזהות שגיאות צורה (shape) ב-PyTorch ולהסביר מה weight matrix עושה לנתונים.

## האינטואיציה

דמיין מכונת צביעה: אתה מכניס ווקטור צבע (ירוק, כחול, אדום) ומקבל ווקטור צבע אחר. המכונה לא זוכרת ולא מחליטה, היא רק מחברת ומגדילה: כל פלט הוא צירוף לינארי של הכניסות.

**Matrix, מטריצה** היא בדיוק הרצפט של המכונה הזאת: כל שורה אומרת "הפלט הראשון מחושב כך, הפלט השני כך...". כשכופלים מטריצה במטריצה, מחברים שתי מכונות: הפלט של הראשונה הוא הכניסה של השנייה. זאת ה-intuition של כפל מטריצות.

## הפורמליזם

### הגדרה בסיסית

**Matrix, מטריצה** \(A \in \mathbb{R}^{m \times n}\) היא טבלה של \(m\) שורות ו-\(n\) עמודות:

\[
A = \begin{pmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{pmatrix}
\]

כל מטריצה מגדירה **Linear Map, מיפוי לינארי** \(T: \mathbb{R}^n \to \mathbb{R}^m\) על ידי \(T(\mathbf{x}) = A\mathbf{x}\). המימד \(n\) הוא גודל הכניסה, \(m\) גודל הפלט.

### כפל מטריצה בוקטור

אם \(A \in \mathbb{R}^{m \times n}\) ו-\(\mathbf{x} \in \mathbb{R}^n\), אזי \(A\mathbf{x} \in \mathbb{R}^m\):

\[
(A\mathbf{x})_i = \sum_{j=1}^{n} a_{ij} x_j
\]

כלומר: הרכיב ה-\(i\) בתוצאה הוא המכפלה הפנימית בין שורה \(i\) של \(A\) לבין \(\mathbf{x}\).

### כפל מטריצות

אם \(A \in \mathbb{R}^{m \times k}\) ו-\(B \in \mathbb{R}^{k \times n}\), אזי \(AB \in \mathbb{R}^{m \times n}\):

\[
(AB)_{ij} = \sum_{l=1}^{k} a_{il} b_{lj}
\]

**כלל צורות**: הממד הפנימי חייב להתאים. \((m \times k)(k \times n) = (m \times n)\). ב-PyTorch זה `torch.matmul(A, B)`.

**לא חילופי**: בדרך כלל \(AB \neq BA\). לעיתים \(BA\) כלל לא מוגדרת (אם ממדי \(B\) ו-\(A\) לא מתאימים). גם כשמוגדרת, הסדר משנה.

### Transpose, טרנספוז

**Transpose, טרנספוז** של \(A \in \mathbb{R}^{m \times n}\) הוא \(A^\top \in \mathbb{R}^{n \times m}\) כאשר:

\[(A^\top)_{ij} = a_{ji}\]

כלומר: מחליפים שורות ועמודות. תכונות:
- \((AB)^\top = B^\top A^\top\) (הסדר מתהפך)
- \((A^\top)^\top = A\)

**Symmetric Matrix, מטריצה סימטרית**: \(A = A^\top\). מטריצת הסהות (**Covariance Matrix, מטריצת שונות-משותפת**) תמיד סימטרית.

### מטריצות מיוחדות

**Identity Matrix, מטריצת יחידה** \(I_n\): \(1\)-ים על הסכל האלכסוני, \(0\)-ים בשאר. תפקידה: \(IA = A\) ו-\(AI = A\).

\[
I_3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}
\]

**Orthogonal Matrix, מטריצה אורתוגונלית**: \(Q^\top Q = I\). כלומר \(Q^\top = Q^{-1}\). מייצגת סיבובים ורפלקציות: שומרת אורכים וזוויות.

### Column Space ו-Null Space

**Column Space, מרחב עמודות**: \(\text{col}(A) = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\} \subseteq \mathbb{R}^m\). כל הפלטים שהמיפוי יכול לייצר. הוא span של עמודות \(A\).

**Null Space, מרחב אפסי** (Kernel): \(\text{null}(A) = \{\mathbf{x} : A\mathbf{x} = \mathbf{0}\} \subseteq \mathbb{R}^n\). כל הקלטים שמגיעים לאפס.

**Rank, דרגה**: \(\text{rank}(A) = \dim(\text{col}(A))\). מספר העמודות ה"באמת עצמאיות".

**Rank-Nullity Theorem**: \(\text{rank}(A) + \dim(\text{null}(A)) = n\). המיפוי "שוחק" \(\dim(\text{null})\) ממדים.

### Matrix Inverse, מטריצה הפוכה

**Invertible Matrix, מטריצה הפיכה**: \(A \in \mathbb{R}^{n \times n}\) הפיכה אם קיים \(A^{-1}\) כך ש-\(A A^{-1} = A^{-1} A = I\). תנאי שקול: \(\text{rank}(A) = n\) (מלאה בדרגה), כלומר \(\text{null}(A) = \{\mathbf{0}\}\).

**מתי לא הפיכה**: אם עמודה אחת היא צירוף לינארי של האחרות. דוגמה: מטריצה עם שורה אפס.

```concepts
{"items":[{"id":"la-linear-map","t":"Linear Map","he":"מיפוי לינארי","d":"פונקציה T(cv+u)=cT(v)+T(u); כל מטריצה מגדירה מיפוי לינארי","rel":["la-vector-spaces","la-matrix-multiplication"],"node":"math-la"},{"id":"la-matrix-multiplication","t":"Matrix Multiplication","he":"כפל מטריצות","d":"(AB)_{ij}=sum_l a_{il}b_{lj}; רכיב הוא מכפלה פנימית שורה-עמודה; לא חילופי","rel":["la-linear-map","la-column-space"],"node":"math-la"},{"id":"la-transpose","t":"Transpose","he":"טרנספוז","d":"A^T: חלפת שורות ועמודות; (AB)^T=B^T A^T","rel":["la-matrix-multiplication"],"node":"math-la"},{"id":"la-column-space","t":"Column Space","he":"מרחב עמודות","d":"כל הפלטים האפשריים Ax; span של עמודות A","rel":["la-linear-map","la-null-space","la-rank"],"node":"math-la"},{"id":"la-null-space","t":"Null Space","he":"מרחב אפסי","d":"כל הקלטים x שמקיימים Ax=0; ממד משלים ל-rank","rel":["la-column-space","la-rank"],"node":"math-la"},{"id":"la-rank","t":"Rank","he":"דרגה","d":"מספר העמודות הבלתי-תלויות של מטריצה; dim(col(A))","rel":["la-column-space","la-null-space","la-matrix-inverse"],"node":"math-la"},{"id":"la-matrix-inverse","t":"Matrix Inverse","he":"מטריצה הפוכה","d":"A^{-1} קיים אם ורק אם rank(A)=n; AA^{-1}=I","rel":["la-rank","la-identity-matrix"],"node":"math-la"},{"id":"la-identity-matrix","t":"Identity Matrix","he":"מטריצת יחידה","d":"1 על האלכסון, 0 בשאר; IA=A=AI","rel":["la-matrix-inverse"],"node":"math-la"}]}
```

## דוגמה מחושבת

נחשב כפל מטריצות ב-\(\mathbb{R}^{2 \times 2}\):

\[
A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 4 \\ 2 & 0 \end{pmatrix}
\]

**חישוב \(AB\)**:

\[
(AB)_{11} = 2 \cdot 1 + 1 \cdot 2 = 4
\]
\[
(AB)_{12} = 2 \cdot 4 + 1 \cdot 0 = 8
\]
\[
(AB)_{21} = 0 \cdot 1 + 3 \cdot 2 = 6
\]
\[
(AB)_{22} = 0 \cdot 4 + 3 \cdot 0 = 0
\]

\[
AB = \begin{pmatrix} 4 & 8 \\ 6 & 0 \end{pmatrix}
\]

**האם \(AB = BA\)?** נחשב \(BA\):

\[
(BA)_{11} = 1 \cdot 2 + 4 \cdot 0 = 2, \quad (BA)_{12} = 1 \cdot 1 + 4 \cdot 3 = 13
\]

\[
BA = \begin{pmatrix} 2 & 13 \\ 4 & 2 \end{pmatrix} \neq AB
\]

**דוגמה: weight matrix ב-neural network.** שכבה לינארית עם 3 כניסות ו-2 יציאות:

\[
W \in \mathbb{R}^{2 \times 3}, \quad \mathbf{x} \in \mathbb{R}^3
\]
\[
\mathbf{h} = W\mathbf{x} + \mathbf{b} \in \mathbb{R}^2
\]

אם \(W = \begin{pmatrix} 1 & 0 & -1 \\ 0 & 2 & 1 \end{pmatrix}\) ו-\(\mathbf{x} = (3, 1, 2)^\top\):

\[
h_1 = 1 \cdot 3 + 0 \cdot 1 + (-1) \cdot 2 = 1
\]
\[
h_2 = 0 \cdot 3 + 2 \cdot 1 + 1 \cdot 2 = 4
\]
\[
\mathbf{h} = \begin{pmatrix} 1 \\ 4 \end{pmatrix}
\]

```quiz
{"id":"u-c2-la-matrix-ops-q1","tree":"systems","skill":"ml-classic","q":"מה מימד התוצאה של כפל מטריצה \\(A \\in \\mathbb{R}^{3 \\times 4}\\) במטריצה \\(B \\in \\mathbb{R}^{4 \\times 2}\\)?","options":["\\(3 \\times 2\\)","\\(4 \\times 4\\)","\\(3 \\times 4\\)","\\(2 \\times 3\\)"],"answer":0,"explain":"בכפל (m×k)(k×n), המימדים הפנימיים (k=4) חייבים להיות שווים, והתוצאה היא (m×n)=(3×2). בדיקה: כל שורה של A (באורך 4) מכפלה בכל עמודה של B (באורך 4), ויוצרת מספר אחד; יש 3 שורות ב-A ו-2 עמודות ב-B, לכן 3×2."}
```

```fillin
{"id":"u-c2-la-matrix-ops-f1","tree":"systems","skill":"ml-classic","prompt":"אם \\(A \\in \\mathbb{R}^{5 \\times 3}\\) ו-\\(\\text{rank}(A) = 2\\), מה מימד ה-null space?","answer":"1","alt":["dim 1","one","1-dimensional"],"explain":"לפי Rank-Nullity: rank + dim(null) = n = 3. אם rank=2 אז dim(null) = 3-2 = 1."}
```

## המקרה שמפיל את האינטואיציה

**כפל מטריצות אינו חילופי, אבל trace כן.** \(\text{tr}(AB) = \text{tr}(BA)\) תמיד, גם כש-\(AB \neq BA\). זה שימושי בנגזרות מטריצות.

**מטריצה \(2 \times 2\) שאינה הפיכה:**

\[
A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}
\]

שורה 2 היא פי 2 משורה 1. rank = 1, לא 2. \(\det(A) = 4 - 4 = 0\). column space הוא רק הקו \(\{t(1,2)^\top\}\). הרבה ווקטורי קלט נדחסים לאותו ממד.

**מה זה אומר ב-ML**: אם מטריצת ה-features שלך (**Design Matrix, מטריצת תכנון**) לא בעלת rank מלא, ה-linear regression לא מוגדרת ייחודית. עמודה אחת שהיא צירוף של אחרות = multicollinearity. sklearn פותר זאת עם pseudoinverse.

**פרדוקס ממדים**: ב-\(\mathbb{R}^{768}\) (embedding space), מטריצה עם 768 שורות ועמודות היא "ריבועית בגדול". אבל אם הנתונים חיים על manifold בעל מימד 50, ה-effective rank של מטריצת ה-embeddings הוא 50, לא 768.

## טעויות נפוצות

1. **"כפל מטריצות חילופי"**: לא. \(AB \neq BA\) בדרך כלל, ולעיתים \(BA\) כלל לא מוגדרת. בדקו תמיד את הצורות: \((m \times k)(k \times n)\).

2. **"מטריצה ריבועית תמיד הפיכה"**: לא. תנאי: rank מלא. מטריצה עם עמודה שהיא צירוף של האחרות, או עם שורת אפסים, אינה הפיכה.

3. **"Column space = כל \(\mathbb{R}^m\)"**: רק אם rank = m. בדרך כלל column space הוא תת-מרחב קטן יותר של \(\mathbb{R}^m\).

4. **"Transpose = Inverse"**: רק עבור מטריצות אורתוגונליות (\(Q^\top Q = I\)). בדרך כלל \(A^\top \neq A^{-1}\).

5. **"אם \(A\mathbf{x} = A\mathbf{y}\) אז \(\mathbf{x} = \mathbf{y}\)"**: רק אם \(A\) הפיכה. אם null space לא טריוויאלי, שני קלטים שונים יכולים לתת אותו פלט.

## מתי זה לא משנה

ב-high-level ML (sklearn pipelines, Hugging Face `AutoModel`) לרוב לא מחשבים כפל מטריצות ידנית. אבל הבנה עוזרת:

- **Debug shape errors**: `RuntimeError: mat1 and mat2 shapes cannot be multiplied (3×4 and 3×2)` -- המימד הפנימי לא מתאים. פתרון: `A.T` או שינוי צורה.
- **כתיבת loss functions**: cross-entropy, MSE כוללים סכומים שמיושמים כ-`@` (matmul operator).
- **ראיונות**: "מה matrix multiplication?" ו-"מה column space?" הן שאלות ניכוי בראיונות ML/DS.

**vs. Element-wise operations**: `A * B` ב-NumPy/PyTorch הוא כפל איבר-באיבר (Hadamard), לא כפל מטריצות. `A @ B` הוא כפל מטריצות. בלבול נפוץ.

**Gradient descent**: עדכון \(\theta \leftarrow \theta - \alpha \nabla_\theta L\) הוא חיסור ווקטורי. ה-Jacobian של שכבה לינארית \(\mathbf{h} = W\mathbf{x}\) ביחס ל-\(W\) הוא מטריצה: \(\partial L / \partial W = (\partial L / \partial \mathbf{h}) \mathbf{x}^\top\).

## חיבור

יחידה זו ממשיכה מ-c2-la-vector-spaces ומטריצה כמיפוי מרחבות. ממנה מתפצלות:

- **c2-la-rank**: rank, row reduction, מה column space בעל rank נמוך אומר על הנתונים
- **c2-la-eigen**: ערכים עצמיים כמיפויים שמותירים כיוונים ספציפיים קבועים; בסיס ל-PCA
- **c2-la-svd**: SVD = הפירוק המלא של כל מיפוי לינארי; הכלי המרכזי ב-dimensionality reduction
- **c2-la-projections**: projection matrices, least-squares, ה-pseudoinverse של sklearn

ב-הסדנה: MatchIQ מחשב embeddings ב-\(\mathbb{R}^k\), ואז מחשב מרחקים. ה-weight matrices של ה-encoder הן בדיוק מה שעסקנו בו; כשה-rank שלהן נמוך מדי, ה-embeddings מכווצים לתת-מרחב עני.
