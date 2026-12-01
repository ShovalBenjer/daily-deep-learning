# מערכת תשלומים
כשמשלמים ב-Amazon ב-Prime Day, מאות מיליוני עסקאות מתרחשות בשעות ספורות - ואף אחת מהן לא יכולה להחסיר ₪1 אפילו אם שרת קרס באמצע.

## מה תדע בסוף
לתכנן מערכת תשלומים ברמת ראיון בכיר: לתאר pay-in flow ו-pay-out flow ואת הרכיבים שבניהם; לנמק מדוע double-entry ledger הוא חובה ולא אופציה; להסביר כיצד idempotency key מונע חיוב כפול לאחר network timeout; ולמפות את גבולות האחריות בין מערכת הפנימית לבין PSP.

## האינטואיציה

חשבו על ברוקר בורסה של הדור הישן. לא מספיק שהקונה מסר צ'ק; הפקיד צריך לרשום גם "יצא 100₪ מחשבון Alice" וגם "נכנס 100₪ לחשבון Bob". אם אחת הרשומות אובדת - הכסף נעלם מנקודת המבט של המערכת.

**Payment Service Provider (PSP), ספק שירותי תשלום**: הארגון שמחזיק ברישיונות להעביר כסף. מפתחים קוראים Stripe, Square, PayPal, אבל מאחורי הקלעים כל אחד מהם מתחבר לרשת VISA/Mastercard/ACH. ה-PSP הוא "הפקיד" שמתרגם בקשת API לתנועה ברשת הבנקאית.

המודל מורכב משלושה שכבות:
1. **Payment Service** - שכבת ה-API: מקבלת בקשות, מאמתת, מתקשרת עם PSP.
2. **Ledger Service** - ספר החשבונות: כל עסקה = שתי שורות, DEBIT ו-CREDIT.
3. **Wallet Service** - יתרת הכסף הנוכחית של כל משתמש: מחושבת מתוך ה-Ledger.

## ההגדרות המדויקות

**Pay-in flow, זרימת הכנסת כסף**: הכסף זז מהמשתמש לחשבון הנאמנות של הפלטפורמה. הפלטפורמה לא מחזיקה את הכסף הישר - הוא נשמר ב-escrow account שרק ה-PSP מנהל.

**Pay-out flow, זרימת הוצאת כסף**: הכסף זז מחשבון הנאמנות של הפלטפורמה למוכר. ברוב המערכות זהו batch job יומי, לא real-time, כדי למזער עלות העברות בנקאיות.

**Double-entry ledger, ספר חשבונות כפול**: כל תנועת כסף יוצרת שתי שורות: DEBIT (חיוב) ו-CREDIT (זיכוי) בסכום שווה. תמיד מתקיים:

\[\text{סכום כל DEBIT} = \text{סכום כל CREDIT}\]

אם המאזן שבור - ה-ledger שקרן. זו ה-invariant שמנוטרת רציף.

**Idempotency key, מפתח אידמפוטנטיות**: מזהה ייחודי שהלקוח כולל בכל בקשה. אם אותו מפתח מגיע שוב (retry), השרת מחזיר את תוצאת הפעם הראשונה מבלי לבצע את הפעולה שנית. נאחסן ב-DB עם unique constraint על ה-key.

**PSP token, אסימון PSP**: כשמשתמש מכניס פרטי כרטיס, ה-PSP מחזיר token (מחרוזת כמו `pm_abc123`) שמייצג את שיטת התשלום. שומרים את ה-token, לא את המספר הממשי - פרקטיקה חובה לפי PCI-DSS.

**Reconciliation, פיוס**: השוואה יומית בין הרשומות הפנימיות של המערכת לבין דוח ה-PSP. כל פער מייצר alert לצוות הפיננסי.

### ארכיטקטורה

```
Client
  │
  ▼
Payment Service ──► PSP (Stripe/PayPal)
  │                    │
  │                    │ webhook (async confirmation)
  ▼                    ▼
Ledger Service ◄── Event Bus (Kafka)
  │
  ▼
Wallet Service
  │
  ▼
Payout Scheduler ──► PSP (ACH/Wire)
```

קריאת ה-PSP היא synchronous (מחכים לתשובה). אבל ה-settlement הסופי - שהכסף הגיע לחשבון הבנק - מגיע אסינכרונית כ-webhook event.

## דוגמה מחושבת

Alice קונה מ-Bob (מוכר) ב-100₪ דרך פלטפורמה marketplace.

**שלב 1: Pay-in**

```
POST /v1/payments
{
  "amount": 100,
  "currency": "ILS",
  "payment_method": "pm_abc123",
  "idempotency_key": "ord-7291-attempt-1"
}
```

Payment Service:
1. בודק ש-`ord-7291-attempt-1` לא נרשם קודם.
2. שולח ל-Stripe: `charge(pm_abc123, 100 ILS, idempotency_key: ord-7291-attempt-1)`.
3. Stripe מחזיר `charge_id: ch_XYZ789`.
4. Ledger רושם:

| id | type | account | amount |
|----|------|---------|--------|
| 1 | DEBIT | alice | 100 ₪ |
| 2 | CREDIT | platform-escrow | 100 ₪ |

יתרה: `0 - 100 + 100 = 0` (הכסף עבר, המאזן שמור).

**שלב 2: Pay-out (batch, הלילה)**

Payout Scheduler שולח ACH transfer ל-Bob:

| id | type | account | amount |
|----|------|---------|--------|
| 3 | DEBIT | platform-escrow | 100 ₪ |
| 4 | CREDIT | bob | 100 ₪ |

**שלב 3: Reconciliation (הבוקר)**

Stripe שולח CSV עם כל ה-charges של אמש. המערכת משווה: `ch_XYZ789 = 100 ILS settled`. רשומה 1+2 מסומנות `reconciled: true`. פערים מייצרים ticket.

## המקרה שמפיל את האינטואיציה

**Timeout לאחר ביצוע**: Payment Service שולח POST ל-Stripe. Stripe מבצע את החיוב. התשובה נאבדת בגלל network timeout לפני שהגיעה ל-Payment Service.

Payment Service לא יודע אם הצליח. אם שולח retry ללא idempotency key - Alice מחויבת פעמיים. עם idempotency key: Stripe מזהה שכבר ביצע `ord-7291-attempt-1`, מחזיר `charge_id: ch_XYZ789` מהפעם הראשונה, ולא מבצע חיוב חדש.

**הלקח**: בכל קריאה לשירות חיצוני שמשנה מצב (פוסטים, תשלומים, SMS), תמיד לכלול idempotency key. זה לא רק best practice - זה החוזה עם ה-PSP.

## טעויות נפוצות

1. **שמירת מספר כרטיס אשראי ב-DB הפנימי** - הפרה ישירה של PCI-DSS. ה-PSP מחזיר token; שומרים רק אותו. מי שמאחסן מספרי כרטיס בלי PCI certification חושף את העסק לקנסות של מאות אלפי דולרים.

2. **Single-entry ledger** - רושמים רק "נכנסו 100₪ מ-Alice" בלי לרשום "יצאו 100₪ מ-Alice". ללא double-entry אי-אפשר לאמת את היתרה: אם אובד record אחד, אין invariant שמגלה זאת.

3. **Reconciliation רק בזמן תקלה** - Reconciliation חייבת לרוץ daily גם כשהכל נראה תקין. בעיות קטנות (רשומות חלקיות, failed webhooks) מצטברות ל"הפסדים בלתי מוסברים" שחקירתם לוקחת שבועות.

4. **PSP = המערכת כולה** - Stripe מנהלת העברת כסף; היא לא מנהלת wallet, ledger, payout scheduling, או reconciliation. אלה האחריות של מערכת הפנימית.

5. **חיוב synchronous = חיוב מאושר** - PSP מחזיר `charge_id` תוך שניות, אבל ה-settlement בבנק לוקח 1-3 ימי עסקים. מערכת שמוציאה כסף ב-pay-out מיידי מסתמכת על כסף שעדיין לא הגיע.

## מתי זה לא משנה

**B2B SaaS עם לקוחות ספורים**: Stripe Billing + webhooks מנהלים את כל ה-pay-in flow. אין צורך ב-custom ledger; event log של Stripe מספיק לרוב ה-audit trails.

**Marketplace קטן**: Stripe Connect מנהל pay-out למוכרים ישירות ופוטר מהצורך לנהל escrow. מתאים עד כמה מאות מוכרים.

תכנון מלא של מערכת תשלומים מוצדק כש: יש מאות אלפי עסקאות ביום, מוכרים עצמאיים עם לוחות זמנים שונים לתשלום, דרישות רגולטוריות ספציפיות (PSD2 באירופה, חוק כרטיסי אשראי בישראל), או כשעלות ה-PSP per-transaction הופכת גבוהה מהשקעה בתשתית עצמית.

ב-system design interview: תמיד שאלו מה scale ה-transactions per day. תחת 10K/day - Stripe Billing. מעל - כנראה צריך custom payment service.

## חיבור

יחידה זו פותחת את גוש M3 הפיננסי. **double-entry ledger** ו-**idempotency key** הם pattern כללי שחוזר בכל מערכת distributed שדורשת exactly-once semantics - לא רק תשלומים. היחידה הבאה `m3-digital-wallet` מרחיבה את ה-wallet layer: multi-currency balances, spending limits, transfer בין משתמשים. `m3-stock-exchange` שמה את אותה infra תחת latency של מילישניות.

```quiz
{"id":"u-m3-payment-system-q1","tree":"systems","skill":"system-design","q":"מה עושה PSP בתהליך payment?","options":["מנהל את ה-wallet של הלקוח ואת יתרתו","מחזיק ברישיונות הרגולטוריים ומתחבר לרשת VISA/Mastercard","מאחסן פרטי כרטיס אשראי בצורה מוצפנת","מבצע reconciliation יומי מול חשבון הבנק"],"answer":1,"explain":"PSP מחזיק ברישיונות להעביר כסף ברשת הבנקאית. ניהול wallet הוא אחריות המערכת הפנימית. PSP מחזיר token ולא שומר מספרי כרטיס. Reconciliation היא אחריות ה-payment service הפנימי."}
```

```quiz
{"id":"u-m3-payment-system-q2","tree":"systems","skill":"system-design","q":"Alice שלחה POST לתשלום. PSP ביצע את החיוב, ואז חזרה network timeout. מה יקרה כשהיא שולחת retry עם אותו idempotency_key?","options":["PSP יחייב אותה שוב כי זו בקשה HTTP חדשה","PSP יחזיר את תוצאת הפעם הראשונה ללא חיוב נוסף","Payment Service ימחק את הרשומה הראשונה ויתחיל מחדש","יש להנפיק refund לפני כל retry"],"answer":1,"explain":"כשה-PSP כבר ראה את ה-idempotency_key הזה, הוא מחזיר את אותה תשובה ולא מבצע חיוב חדש. זהו המנגנון המרכזי נגד double-charge במצבי network failure."}
```

```concepts
{"items":[{"id":"psp","t":"PSP","he":"ספק שירותי תשלום","d":"ישות עם רישיון רגולטורי המתחברת ל-VISA/Mastercard/ACH. מחזירה payment token במקום לשמור פרטי כרטיס.","rel":["idempotency-key","payment-reconciliation"],"node":"sysdesign"},{"id":"double-entry-ledger","t":"Double-Entry Ledger","he":"ספר חשבונות כפול","d":"כל תנועת כסף רושמת DEBIT ו-CREDIT תואמים. סכום DEBIT = סכום CREDIT תמיד; שבר ב-invariant חושף שגיאה.","rel":["psp","payment-reconciliation"],"node":"sysdesign"},{"id":"payment-reconciliation","t":"Payment Reconciliation","he":"פיוס תשלומים","d":"השוואה יומית בין רשומות פנימיות לדוח ה-PSP. כל פער מייצר אלרט פיננסי.","rel":["double-entry-ledger","psp"],"node":"sysdesign"},{"id":"payment-system","t":"Payment System","he":"מערכת תשלומים","d":"ארכיטקטורת pay-in/pay-out עם PSP, double-entry ledger ו-idempotency. כוללת wallet service ו-reconciliation.","rel":["psp","double-entry-ledger","idempotency-key","payment-reconciliation"],"node":"sysdesign"}]}
```
