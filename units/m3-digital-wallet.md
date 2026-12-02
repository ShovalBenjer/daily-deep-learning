# ארנק דיגיטלי

כשמשלמים ב-Apple Pay, מנגנון אחד בלבד מונע שהכסף יצא פעמיים, גם אם הרשת נקטעה באמצע העברה.

## מה תדע בסוף

לתכנן ארנק דיגיטלי ברמת ראיון: להסביר מדוע חשבונאות כפולה היא הגרעין שמבטיח שהכסף לא נעלם; לנמק את השימוש ב-idempotency keys למניעת ספירה כפולה; לתאר את ה-schema המינימלי עם transactions table ו-balances table; ולדון ב-trade-off בין ACID לבין eventual consistency בהעברת כספים בין שירותים.

## האינטואיציה

חשוב על פנקס חשבונות של בנקאי מהמאה ה-15 בפירנצה. לכל תנועת כסף יש שתי שורות: אחת מצד מי שמשלם (חיוב, **debit, חובה**) ואחת מצד מי שמקבל (זיכוי, **credit, זכות**). הסכום תמיד מתאזן: כסף לא נולד ולא נעלם, הוא רק עובר. עיקרון זה, שנקרא **חשבונאות כפולה, Double-entry Accounting**, הוא הגרעין של כל ארנק דיגיטלי.

הארנק הדיגיטלי מוסיף שאלה אחת על חשבונאות כפולה: מה קורה כשהרשת קורסת בין רישום ה-debit לרישום ה-credit? הפתרון הוא: לעולם לא לרשום רק אחד מהם. שניהם יחד בתוך טרנזקציה אחת (ACID), או שניהם בכלל לא.

## ההגדרות המדויקות

**Double-entry Accounting, חשבונאות כפולה**: כל תנועת כסף נרשמת כזוג שורות שיוצרות אפס נקי. sum(debits) = sum(credits) בכל עת. חריגה מזו היא באג.

**Wallet balance, יתרת ארנק**: הסכום הנוכחי בחשבון. אפשר לשמור אותו בשתי גישות:
- **Stored balance, יתרה שמורה**: שדה `balance` בטבלת חשבון, מתעדכן עם כל עסקה. קריאה מהירה, אבל דורש נעילה.
- **Computed balance, יתרה מחושבת**: `SELECT SUM(amount) FROM transactions WHERE account_id = ?`. תמיד נכון, איטי בהיקף גדול.
בפרקטיקה: יתרה שמורה עם optimistic locking, ומחשבים מחדש בתהליך daily reconciliation.

**Idempotency key, מפתח אידמפוטנטיות**: מזהה ייחודי שהלקוח שולח עם כל בקשת תשלום. אם הבקשה מגיעה פעמיים (timeout ו-retry), השרת מזהה את המפתח הכפול ומחזיר את תוצאת הבקשה הראשונה במקום לבצע תשלום נוסף. זה הכלי המרכזי למניעת **double charge, חיוב כפול**.

**ACID transaction, עסקת ACID**: רצף פעולות על DB שמבטיח:
- **Atomicity, אטומיות**: הכל מצליח או הכל נכשל.
- **Consistency, עקביות**: DB נשאר בסכמה תקינה.
- **Isolation, בידוד**: עסקות מקבילות לא רואות אחת את השנייה עד שמסתיימות.
- **Durability, עמידות**: commit שנשמר לא הולך לאיבוד.

**SELECT FOR UPDATE, נעילת שורה לעדכון**: פקודת SQL שנועלת שורה לקריאה כדי שעדכון אחר לא יתחרה עליה באותה עסקה. קריטי בהעברת כספים כדי למנוע race condition על balance.

**SAGA pattern, תבנית SAGA**: דרך לנהל עסקה מבוזרת בין שירותים מרובים ללא ACID אחד. במקום transaction אחד ענק, יש רצף של עסקאות מקומיות: אם שלב נכשל, מריצים compensating transactions שמבטלים את מה שנעשה. מתאים כשהכסף עובר בין wallet service לבין payment gateway חיצוני.

### API

```
POST /v1/wallets/{wallet_id}/transfer
Body: {
  "idempotency_key": "uuid-here",
  "to_wallet_id":    "uuid-other",
  "amount":          10000,          // בגרושים, לא שקלים - מונע float bugs
  "currency":        "ILS",
  "description":     "split bill"
}
Response 200: { "transaction_id": "...", "status": "completed" }
Response 409: { "error": "duplicate_idempotency_key", "original_transaction_id": "..." }
```

### Schema מינימלי

```sql
CREATE TABLE wallets (
  id         UUID         PRIMARY KEY,
  owner_id   UUID         NOT NULL,
  currency   CHAR(3)      NOT NULL,
  balance    BIGINT       NOT NULL DEFAULT 0,  -- בגרושים
  version    INT          NOT NULL DEFAULT 0,  -- לoptimistic locking
  created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE transactions (
  id               UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key  UUID         NOT NULL UNIQUE,
  from_wallet_id   UUID         REFERENCES wallets(id),
  to_wallet_id     UUID         REFERENCES wallets(id),
  amount           BIGINT       NOT NULL CHECK(amount > 0),
  currency         CHAR(3)      NOT NULL,
  status           TEXT         NOT NULL DEFAULT 'pending',  -- pending/completed/failed
  created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE ledger (
  id             UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
  transaction_id UUID         NOT NULL REFERENCES transactions(id),
  wallet_id      UUID         NOT NULL REFERENCES wallets(id),
  entry_type     TEXT         NOT NULL,  -- 'debit' או 'credit'
  amount         BIGINT       NOT NULL,
  created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

טבלת `ledger` היא חשבונאות כפולה: לכל `transactions` רשומה יש תמיד שתי שורות ב-`ledger`: debit ב-from_wallet וcredit ב-to_wallet.

## דוגמה מחושבת

### העברת 100 ש"ח מאלה לבוב

יתרות לפני: אלה = 50000 גרושים (500 ש"ח), בוב = 20000 גרושים (200 ש"ח).

```sql
BEGIN;

-- 1. בדוק idempotency key
SELECT id FROM transactions WHERE idempotency_key = 'abc-123';
-- לא קיים -> ממשיך

-- 2. נעול את שתי הארנקות (סדר עקבי למניעת deadlock)
SELECT id, balance, version
FROM wallets
WHERE id IN ('alice-id', 'bob-id')
ORDER BY id  -- חשוב: סדר קבוע!
FOR UPDATE;

-- 3. בדוק יתרה
-- אלה: 50000 >= 10000 -> אפשר

-- 4. הורד מאלה
UPDATE wallets
SET balance = balance - 10000, version = version + 1
WHERE id = 'alice-id' AND version = 5;  -- optimistic check
-- affected rows = 1 -> המשך; 0 -> ROLLBACK

-- 5. הוסף לבוב
UPDATE wallets
SET balance = balance + 10000, version = version + 1
WHERE id = 'bob-id';

-- 6. רשום transaction
INSERT INTO transactions (id, idempotency_key, from_wallet_id, to_wallet_id, amount, currency, status)
VALUES (gen_random_uuid(), 'abc-123', 'alice-id', 'bob-id', 10000, 'ILS', 'completed');

-- 7. רשום ledger (חשבונאות כפולה)
INSERT INTO ledger (transaction_id, wallet_id, entry_type, amount) VALUES
  ('tx-id', 'alice-id', 'debit',  10000),
  ('tx-id', 'bob-id',   'credit', 10000);

COMMIT;
```

יתרות אחרי: אלה = 40000 גרושים, בוב = 30000 גרושים. sum(all balance changes) = -10000 + 10000 = 0. עקביות שמורה.

### בדיקת reconciliation

```sql
SELECT
  SUM(CASE WHEN entry_type = 'debit'  THEN amount ELSE 0 END) AS total_debits,
  SUM(CASE WHEN entry_type = 'credit' THEN amount ELSE 0 END) AS total_credits,
  SUM(CASE WHEN entry_type = 'credit' THEN amount
           WHEN entry_type = 'debit'  THEN -amount ELSE 0 END) AS net
FROM ledger;
-- net חייב להיות 0 תמיד
```

## המקרה שמפיל את האינטואיציה

"נשתמש ב-eventual consistency: נוריד קודם מאלה, נשלח event ל-queue, ו-consumer יוסיף לבוב."

אם ה-consumer נכשל לאחר שאלה כבר חויבה, הכסף נעלם: אלה מינוס 100, בוב אפס. בלי compensating transaction מובנה (SAGA), אין שחזור אוטומטי. ב-Grab Wallet (פיצ'ר pay בין נוסעים), הסיבה לבחירה ב-ACID על פני Kafka לפעולות בין ארנקות היא בדיוק זו.

## טעויות נפוצות

1. **שמירת amounts כ-float**: `0.1 + 0.2 = 0.30000000000000004` ב-floating point. ארנקות מאחסנים תמיד ב-integers (גרושים, cents, satoshi). לעולם לא `DECIMAL` מחושב ב-code, רק DB-side.

2. **שכחת idempotency key**: לקוח שקיבל timeout שולח retry. ללא idempotency key, שני ה-requests מגיעים לשרת ואלה משלמת פעמיים. זה common bug ב-mobile apps עם גרוע connectivity.

3. **קריאת balance ללא FOR UPDATE**: שתי בקשות מקבילות קוראות balance=500, שתיהן רואות שיש כסף, שתיהן מנכות 300. תוצאה: balance=-100. `SELECT FOR UPDATE` נועל את השורה.

4. **סדר נעילה לא עקבי**: אם request A נועל alice ואז bob, וrequest B נועל bob ואז alice, שניהם ינחלו deadlock. פתרון: תמיד לנעול לפי ORDER BY id.

5. **עדכון balance ו-ledger בנפרד**: שתי transactions נפרדות שלאחת מהן עלולה להיכשל. חובה: הכל בתוך BEGIN...COMMIT אחד.

## מתי זה לא משנה

ב-virtual currency בגיים (gems, coins, gold) ב-single-player: אין transfer בין users, DB יחיד, אין צורך ב-idempotency key או SAGA. `UPDATE wallet SET balance = balance - 10 WHERE user_id = ? AND balance >= 10` מספיק.

ב-MVP של startup עם מאות משתמשים: single Postgres, ACID, ללא microservices. אפשר להוסיף sharding ו-SAGA בהמשך כשהיקף מצדיק זאת.

SAGA נחוצה רק כשהכסף חוצה גבול שירות: מארנק פנימי לbooking service חיצוני, מ-wallet לפשרה עם clearing house. ב-whiteboard interview: אם המראיין לא שאל "multi-service", ACID מספיק.

בראיון, זו שאלה ב-M3 כמו URL shortener: הראיין מצפה ל-double-entry accounting עם ניסוח ברור, idempotency key, schema עם ledger table, ו-SELECT FOR UPDATE. SAGA הוא bonus לשאלת follow-up.

## חיבור

יחידה זו שייכת ל-M3 (System Design, node `sysdesign`).

**מה זה מאפשר**:
- **m3-stock-exchange**: בורסת מניות היא ארנק עם order matching; העקרונות של atomic transactions ו-idempotency זהים.
- **m3-consistent-hashing**: ב-scale גדול, ארנקות מחולקים ל-shards; consistent hashing קובע איזה shard מחזיק כל user.
- **m3-unique-id**: idempotency keys הם UUIDs שנוצרים על ידי הלקוח, אבל transaction_id הוא Snowflake ID שנוצר על ידי השרת.

```quiz
{"id":"u-m3-digital-wallet-q1","tree":"systems","skill":"system-design","q":"מה עושה idempotency key בארנק דיגיטלי?","options":["מצפין את הסכום כדי שלא יגנבו","מזהה request כפול ומחזיר את תוצאת ה-request הראשון במקום לחייב שנית","מונע שמשתמשים לא מורשים יגשו לארנק","מבטיח שמספר ה-transactions השמור ב-DB תואם ל-ledger"],"answer":1,"explain":"כשיש timeout ב-mobile, הלקוח שולח retry. ללא idempotency key, שני ה-requests מחייבים. עם המפתח, השרת שומר את תוצאת הראשון ומחזיר אותה לshני ללא חיוב נוסף. זה הכלי הראשון למניעת double charge."}
```

```fillin
{"id":"u-m3-digital-wallet-f1","tree":"systems","skill":"system-design","prompt":"בחשבונאות כפולה, כל העברת כסף נרשמת כ_____ שורות ב-ledger, אחת debit ואחת credit, כך שסכומן הנטו הוא תמיד _____.","answer":"שתי","alt":["2","שתיים"],"explain":"Double-entry accounting: כל transaction מייצר בדיוק שתי שורות ב-ledger. sum(debits) = sum(credits) בכל עת, כלומר הסכום הנטו הוא 0. זה מבטיח שכסף לא נולד ולא נעלם."}
```

```concepts
{"items":[{"id":"digital-wallet","t":"Digital Wallet","he":"ארנק דיגיטלי","d":"שירות שמנהל יתרות ומאפשר העברות כסף עם ACID, חשבונאות כפולה ו-idempotency keys","rel":["double-entry-accounting","idempotency-key-payment","acid-transaction"],"node":"sysdesign"},{"id":"double-entry-accounting","t":"Double-Entry Accounting","he":"חשבונאות כפולה","d":"כל תנועת כסף נרשמת פעמיים: debit ו-credit. sum(debits)=sum(credits) בכל עת","rel":["digital-wallet","ledger-table"],"node":"sysdesign"},{"id":"idempotency-key-payment","t":"Idempotency Key (Payments)","he":"מפתח אידמפוטנטיות לתשלומים","d":"מזהה ייחודי שהלקוח שולח עם בקשה; השרת מזהה retry ומחזיר תוצאת הבקשה המקורית ללא חיוב נוסף","rel":["digital-wallet","double-charge"],"node":"sysdesign"},{"id":"saga-pattern","t":"SAGA Pattern","he":"תבנית SAGA","d":"ניהול עסקה מבוזרת בין שירותים: רצף עסקאות מקומיות עם compensating transactions לכל כישלון","rel":["digital-wallet","distributed-transaction"],"node":"sysdesign"},{"id":"select-for-update","t":"SELECT FOR UPDATE","he":"נעילת שורה לעדכון","d":"פקודת SQL שנועלת שורה בין SELECT לUPDATE למניעת race condition על balance","rel":["digital-wallet","double-entry-accounting"],"node":"sysdesign"}]}
```
