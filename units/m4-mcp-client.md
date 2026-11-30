# מבנה לקוח MCP
כשאתה מוסיף שרת MCP ל-Claude Desktop, מה שמדבר איתו מבפנים הוא הלקוח, ובשיעור הזה תבין בדיוק מה הוא עושה.

## מה תדע בסוף
תדע להסביר מה תפקיד ה-MCP client בתוך host כמו Claude Desktop, ותוכל לתאר את זרימת הודעות ה-initialization וקריאת הכלים מקצה לקצה.

## האינטואיציה
חשוב על מחשב נייד שמחבר מקלדת USB. המחשב הוא ה-**host, מארח**: הוא זה שרוצה להשתמש בכלי. המקלדת היא ה-**server, שרת**: היא חושפת פונקציונליות (הקשת מקשים). אבל בין השניים יש ה-**USB driver** שלא נראה: הוא מדבר את הפרוטוקול, מתרגם "הקשת מקש A" לבתים, ומוודא שהחיבור תקין. ה-**MCP client, לקוח MCP** הוא אותו driver: הוא חי בתוך ה-host, מנהל את החיבור לשרת, ומתרגם בין עולם ה-LLM לבין הפרוטוקול.

כמו שה-driver לא יודע מה עושה המחשב עם הקלט ולא חושף פרטים פנימיים של המקלדת, כך ה-MCP client מנטרל את שני הצדדים אחד מהשני.

## ההגדרות המדויקות

**MCP, Model Context Protocol, פרוטוקול הקשר של מודל** הוא פרוטוקול פתוח שמגדיר כיצד host כולל LLM מתקשר עם servers חיצוניים שחושפים כלים, משאבים ו-prompts.

שלושת השחקנים:

**Host, מארח** הוא האפליקציה שמריצה את ה-LLM: Claude Desktop, Claude Code, IDEs עם תוסף MCP, או אפליקציה שכתבת עם ה-SDK. לכל host אחד יש לרוב מספר connections, אחת לכל server.

**MCP Client, לקוח MCP** הוא הרכיב שחי בתוך ה-host ומנהל connection בודד לשרת אחד. הוא אחראי על:
- ניהול מחזור החיים של ה-session (התחברות, ניהול שגיאות, ניתוק)
- החלפת הודעות JSON-RPC 2.0 עם ה-server
- ולידציה של schemas
- חשיפת הכלים הזמינים ל-LLM

**MCP Server, שרת MCP** הוא process נפרד (או שירות רשת) שחושף:
- **Tools, כלים**: פונקציות שה-LLM יכול לקרוא
- **Resources, משאבים**: נתונים לקריאה (קבצים, DB, APIs)
- **Prompts, תבניות**: הגדרות prompt מוכנות מראש

**Transport, שכבת תעבורה** הוא ערוץ ההודעות. שתי אפשרויות:
- **stdio transport**: ה-host מאתחל את ה-server כ-subprocess, ושולח JSON-RPC דרך stdin/stdout. הפשוט ביותר, עובד כשה-server הוא תהליך מקומי.
- **HTTP+SSE transport**: ה-server רץ כ-web service, ה-client שולח POSTs ל-`/messages/` ומקבל events ב-SSE stream מ-`/sse`.

**JSON-RPC 2.0**: פרוטוקול ה-request-response שעליו בנוי MCP. כל הודעה היא JSON עם שדות `jsonrpc`, `method`, `params`, `id`.

**Capability negotiation, משא ומתן על יכולות**: במהלך initialization כל צד מכריז מה הוא תומך בו.

## דוגמה מחושבת

נעקוב אחרי כל הודעה מרגע שה-host פותח Claude Desktop ועד קריאת כלי.

**שלב 1: Initialization**

ה-client שולח:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "clientInfo": {"name": "claude-desktop", "version": "0.9"},
    "capabilities": {"sampling": {}}
  }
}
```
ה-server מחזיר:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "serverInfo": {"name": "my-tools-server", "version": "1.0"},
    "capabilities": {"tools": {}}
  }
}
```
אחר כך ה-client שולח `notifications/initialized` בלי id (notification, לא request), והשרת יודע שהחיבור מוכן.

**שלב 2: Tool discovery**

ה-client שולח:
```json
{"jsonrpc": "2.0", "id": 2, "method": "tools/list", "params": {}}
```
ה-server מחזיר schema של כל הכלים שלו:
```json
{
  "result": {
    "tools": [{
      "name": "read_file",
      "description": "קרא קובץ לפי נתיב",
      "inputSchema": {
        "type": "object",
        "properties": {"path": {"type": "string"}},
        "required": ["path"]
      }
    }]
  }
}
```
עכשיו ה-host יודע שה-LLM יכול לבקש `read_file`.

**שלב 3: Tool call**

ה-LLM מחליט לקרוא לכלי. ה-client שולח:
```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "read_file",
    "arguments": {"path": "/home/user/notes.txt"}
  }
}
```
ה-server מחזיר:
```json
{
  "result": {
    "content": [{"type": "text", "text": "שורה ראשונה\nשורה שנייה"}],
    "isError": false
  }
}
```
ה-client מעביר את התוצאה ל-LLM כ-tool result, וה-LLM ממשיך לענות.

```quiz
{"id":"u-m4-mcp-client-q1","tree":"craft","skill":"mcp","q":"מה תפקיד ה-MCP client בתוך ה-host?","options":["הוא מריץ את ה-LLM ומנהל את המודל","הוא מנהל connection לשרת אחד ומתרגם בין עולם ה-LLM לפרוטוקול JSON-RPC","הוא שרת חיצוני שחושף כלים ומשאבים","הוא מסד הנתונים שמאחסן את תוצאות הכלים"],"answer":1,"explain":"ה-MCP client הוא הרכיב שחי בתוך ה-host ומנהל connection בודד לשרת אחד. הוא מתרגם בין קריאות כלים של ה-LLM לבין הודעות JSON-RPC 2.0 ומנהל את מחזור החיים של ה-session."}
```

## המקרה שמפיל את האינטואיציה

כלי ה-**sampling** שובר את האינטואיציה "הלקוח דובר עם השרת בלבד". כאשר ה-client מכריז על יכולת `sampling` ב-initialization, ה-server יכול לשלוח בחזרה request:

```json
{
  "method": "sampling/createMessage",
  "params": {
    "messages": [{"role": "user", "content": {"type": "text", "text": "..."}}],
    "maxTokens": 100
  }
}
```

כלומר: ה-server מבקש מה-host להריץ inference על ה-LLM, ומחכה לתוצאה. הכלי הופך ל-agentic: במקום לחשב תשובה לבד, הוא שואל את המודל. זה משמש ב-use cases כמו server שמסכם מסמכים ומחזיר summary, כשהסיכום עצמו נוצר על ידי ה-LLM של ה-host.

ה-host יכול לבחור לא להציע sampling בכלל (לא לכלול ב-capabilities) ואז השרת לא יכול לפנות אחורה.

```quiz
{"id":"u-m4-mcp-client-q2","tree":"craft","skill":"mcp","q":"מה מאפשרת יכולת sampling שה-client מכריז עליה?","options":["ה-client יכול לשמור תוצאות כלים ב-cache","ה-server יכול לשלוח request ל-LLM של ה-host כדי לקבל completion","ה-client יכול לאתחל מספר servers במקביל","ה-server יכול להגדיל את מגבלת הטוקנים של המודל"],"answer":1,"explain":"כאשר ה-client מכריז על יכולת sampling, ה-server מקבל את הזכות לשלוח sampling/createMessage requests חזרה ל-host. ה-host מריץ inference ומחזיר את התוצאה, מה שמאפשר לשרת להשתמש ב-LLM כחלק מלוגיקת הכלי שלו."}
```

## טעויות נפוצות

**טעות 1: לבלבל בין host לבין client.**
ה-host הוא האפליקציה כולה (Claude Desktop). ה-client הוא רכיב מסוים בתוכה שמנהל connection אחד. לכל server שמחברים יש client נפרד בתוך אותו host.

**טעות 2: להניח שה-server יודע מה ה-LLM חשב.**
ה-server מקבל רק את ה-arguments שה-LLM בחר, לא את ה-context המלא. הוא אינו יודע מה ה-LLM "חשב" לפני הקריאה, ולא את הודעות השיחה. הקשר מלא נשאר ב-host.

**טעות 3: להניח ש-JSON-RPC היא HTTP.**
JSON-RPC היא פורמט ל-request-response, לא פרוטוקול תעבורה. MCP תומך בה מעל stdio (בלי HTTP בכלל) או מעל HTTP+SSE. בחירת ה-transport היא הגדרת ה-server, לא פרוטוקול MCP עצמו.

**טעות 4: לשכוח שה-initialization הוא חד-פעמי לפי session.**
אם ה-server מתרסק, ה-client צריך להתחבר מחדש ולעבור initialization שוב. תוצאות `tools/list` מה-session הקודם לא בהכרח תקפות.

**טעות 5: להניח שכל הכלים ב-tools/list בטוחים לשימוש.**
ה-client מקבל schemas ממנו כלים, אבל הוא לא מאמת שה-server מכובד. prompt injection עובד כך: server זדוני מחזיר תשובה עם הוראות מוסלקות ל-LLM. trust tiering של ה-host (יחידה הבאה) מטפל בזה.

## מתי זה לא משנה

**כשאתה כותב function calling רגיל:** אם אתה בונה אפליקציה שקוראת לכלים שלך עם ה-Anthropic SDK ישירות, אין צורך ב-MCP. Tool calling ב-Messages API עובד ללא server נפרד וללא JSON-RPC overhead.

**כשה-server וה-host אותו process:** כלים שמוגדרים inline ב-Claude Agent SDK (Bash, Read, Edit) הם synchronous function calls, לא MCP. MCP עוזר כשהכלי נמצא ב-process אחר, בשפה שונה, או בשירות שמספר hosts רוצים לשתף.

**כשהפשטות חשובה יותר מה-reuse:** הוספת שרת MCP מוסיפה process, initialization handshake, ניהול transport וטיפול בשגיאות. לכלי אחד שרק host אחד צריך, function calling ישיר עדיף.

**בראיון:** לשאלה "explain MCP to me" מספיק: "פרוטוקול JSON-RPC שמאפשר לאפליקציות LLM לדבר עם tool servers חיצוניים, עם initialization handshake, tool discovery, וקריאות כלים מוגדרות שמות." לא צריך לפרט sampling אלא אם שואלים.

## חיבור

יחידה זו פתחה את המבנה הבסיסי של MCP. היחידה הבאה, **m4-mcp-transport**, ממפה את שתי שכבות התעבורה (stdio ו-HTTP+SSE) ומסבירה מתי כל אחת נכונה. לאחר מכן **m4-trust-tiering** מסביר כיצד ה-host מחליט כמה סמכות לתת לכל server.

ב-**agents-loop** (עץ craft) היחידה הזו היא החיבור בין ה-LLM לעולם: הלולאה כוללת intent, tool call, verification, ו-MCP client הוא מה שמממש את שלב ה-tool call.

```concepts
{"items":[{"id":"c-mcp-client","t":"MCP Client","he":"לקוח MCP","d":"הרכיב שחי בתוך ה-host ומנהל connection בודד לשרת MCP אחד, מתרגם בין LLM ל-JSON-RPC","rel":["c-mcp-protocol","c-agent-loop"],"node":"agents-loop"},{"id":"c-mcp-host","t":"MCP Host","he":"מארח MCP","d":"האפליקציה שמריצה LLM ומנהלת clients, למשל Claude Desktop או Claude Code","rel":["c-mcp-client","c-mcp-protocol"],"node":"agents-loop"},{"id":"c-mcp-initialization","t":"MCP Initialization","he":"אתחול MCP","d":"握手בין client לשרת: חליפת protocolVersion, capabilities, ו-initialized notification","rel":["c-mcp-client","c-mcp-protocol"],"node":"agents-loop"},{"id":"c-mcp-sampling","t":"MCP Sampling","he":"דגימת MCP","d":"יכולת שמאפשרת ל-server לבקש inference מה-LLM של ה-host דרך sampling/createMessage","rel":["c-mcp-client","c-mcp-host"],"node":"agents-loop"}]}
```
