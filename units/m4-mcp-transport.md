# תעבורת MCP
כשה-agent כותב כלי, ה-transport הוא הצינור שדרכו ה-JSON-RPC עובר.

## מה תדע בסוף
תדע להבחין בין שלושת שכבות ההובלה של MCP (stdio, SSE, Streamable HTTP), לבחור את המתאים לסביבה, ולבצע את ה-initialize handshake נכון.

## האינטואיציה
חשוב על MCP server כמו מלצר במסעדה. ה-client הוא הלקוח שמזמין. ה-transport הוא הדרך שבה ההזמנה עוברת למטבח:

- **stdio**: הלקוח מדבר ישירות למלצר שעומד לידו, בלי רשת, בחדר סגור.
- **SSE**: הלקוח שולח הזמנה דרך אפליקציה (HTTP POST), והמסעדה דוחפת עדכונים דרך ערוץ פתוח.
- **Streamable HTTP**: אותה אפליקציה, אבל גמישה יותר, שמסוגלת לענות גם בתשובה קצרה וגם ב-stream.

הרעיון המרכזי: stdio שייך לתהליך מקומי, HTTP שייך לשרת רשת שיכול לשרת הרבה clients.

## ההגדרות המדויקות

**MCP, Model Context Protocol, פרוטוקול הקשר מודל** הוא תקן JSON-RPC 2.0 פתוח שפרסמה Anthropic ב-2024. כל הודעה היא אובייקט JSON עם ארבעה שדות: `jsonrpc`, `id`, `method` ו-`params`.

**Transport, שכבת הובלה** הוא המנגנון שמוביל הודעות JSON-RPC בין client ל-server. כל transport חייב לממש שלוש פעולות:
1. `send(message)`: שליחת הודעה
2. `onmessage`: callback לקבלת הודעה
3. `close()`: סגירת החיבור

### stdio

**stdio** הוא ה-transport המקומי. ה-client מריץ את ה-server כ-subprocess:

- הודעות מה-client ל-server עוברות דרך `stdin` של ה-subprocess
- תשובות מה-server ל-client עוברות דרך `stdout`
- לוגים ושגיאות יוצאים דרך `stderr` בלבד, שאינו חלק מה-protocol
- כל הודעה היא שורת JSON אחת המסתיימת ב-`\n`

אין פורט, אין URL, אין auth. הכל קורה בזיכרון המחשב המקומי.

### SSE

**SSE, Server-Sent Events, אירועים שנשלחים מהשרת** הוא ה-transport האינטרנטי המקורי של MCP:

- ה-client פותח ערוץ `GET /sse` עם `Accept: text/event-stream`, וה-server שולח event ראשון עם ה-endpoint URL
- ה-client שולח כל הודעה ב-POST לאותו endpoint
- ה-server שולח תשובות חזרה דרך ה-SSE stream

שני HTTP connections פתוחים בו-זמנית: אחד לשליחה (POST) ואחד לקבלה (SSE stream).

### Streamable HTTP

**Streamable HTTP** הוא ה-transport החדש (spec `2025-03-26`) שמחליף את SSE:

- ה-client שולח כל הודעה ב-POST ל-`/mcp`
- ה-server יכול לענות בשתי דרכים: JSON פשוט (חד-פעמי) או SSE stream, לפי הצורך
- connection אחד מספיק; ה-server יכול גם לפתוח "פוש" נפרד עם SSE
- מתאים לסביבות serverless שבהן connections ארוכים אסורים

### lifecycle: initialize

כשפותחים חיבור MCP, בין אם stdio ובין אם HTTP, ה-handshake הוא:

1. client שולח `initialize` עם גרסת פרוטוקול ו-capabilities שלו
2. server מחזיר תוצאת `initialize` עם גרסתו ו-capabilities שלו
3. client שולח `initialized` (notification ללא `id`)
4. רק אחרי שלב 3 מותר להשתמש ב-tools, resources ו-prompts

```quiz
{"id":"u-m4-mcp-transport-q1","tree":"craft","skill":"mcp","q":"באיזה transport מריץ ה-client את ה-MCP server כ-subprocess ומתקשר איתו דרך stdin/stdout?","options":["SSE","Streamable HTTP","stdio","WebSocket"],"answer":2,"explain":"stdio transport מריץ את ה-server כ-subprocess של ה-client. תקשורת דרך stdin/stdout - בלי רשת, בלי פורט."}
```

## דוגמה מחושבת

### stdio עם Python MCP SDK

```python
# server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
import asyncio

app = Server("my-tools")

@app.list_tools()
async def list_tools():
    return []

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await app.run(
            read_stream, write_stream,
            app.create_initialization_options()
        )

asyncio.run(main())
```

```python
# client.py
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
import asyncio

async def main():
    params = StdioServerParameters(command="python", args=["server.py"])
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()   # handshake: initialize + initialized
            tools = await session.list_tools()
            print(tools)

asyncio.run(main())
```

ה-client מריץ `python server.py` כ-subprocess. כל מה שעובר הוא שורות JSON על stdin/stdout. אין צורך בפורט, URL, או auth.

### SSE session בדוגמה גולמית

```
# 1. פתיחת SSE stream
GET /sse HTTP/1.1
Accept: text/event-stream

# 2. server שולח endpoint
event: endpoint
data: /message?sessionId=abc123

# 3. client שולח initialize
POST /message?sessionId=abc123 HTTP/1.1
Content-Type: application/json

{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{}}}

# 4. server מחזיר תוצאה דרך ה-SSE stream
event: message
data: {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-03-26","capabilities":{"tools":{}}}}
```

```quiz
{"id":"u-m4-mcp-transport-q2","tree":"craft","skill":"mcp","q":"מה על ה-client לשלוח אחרי שה-server אישר את הודעת initialize?","options":["tools/list","ping","initialized","connect"],"answer":2,"explain":"לאחר שה-server מחזיר תוצאת initialize, ה-client חייב לשלוח notification בשם initialized (ללא id). בלי זה ה-handshake לא נשלם."}
```

## המקרה שמפיל את האינטואיציה

"SSE שומר connection פתוח, אז הוא שומר state בין קריאות."

זה לא נכון. ה-connection הפתוח הוא רק ל-push מהשרת לclient. כל POST שה-client שולח הוא request חדש. אם ה-server מחזיק state בזיכרון (session object), זה נשבר כשה-server מחדש את עצמו, או בסביבות serverless שבהן לכל request יכול להיות instance אחר. Streamable HTTP אינו פותר את זה. state אמיתי בין קריאות דורש store חיצוני (Redis, Cloudflare KV).

## טעויות נפוצות

1. **שימוש ב-SSE בסביבת serverless.** SSE מניחה connection ארוך. Cloudflare Workers, AWS Lambda ו-Vercel Functions מגבילים connection duration. לסביבות אלה, Streamable HTTP עדיף כי כל POST נסגר מיד.

2. **שכחת `initialized` notification.** לאחר ששני הצדדים מחליפים `initialize`, חובה לשלוח `initialized` ללא `id`. בלי זה, חלק מה-servers מסרבים לענות ל-tools ו-resources.

3. **ניתוב לוגים ל-stdout ב-stdio server.** אם ה-server מדפיס לוגים ל-stdout, הם מגיעים כ-JSON corrupted. תמיד route לוגים ל-stderr בלבד.

4. **ניחוש ה-endpoint URL ב-SSE.** ה-SSE transport שולח את ה-endpoint URL ב-event הראשון. לא להניח `/message` בלי לחכות ל-event הזה.

5. **גרסת spec לא מוסכמת.** ה-client שולח `protocolVersion: "2024-11-05"` והשרת מצפה `"2025-03-26"`. הם ינסו לנהל משא ומתן, אבל features חדשים לא זמינים. תמיד שלח את הגרסה האחרונה שה-client תומך בה.

## מתי זה לא משנה

כשה-MCP server רץ **בתוך אותו process** כמו ה-client (embedded, in-memory transport), אין צורך ב-stdio או HTTP בכלל. ספריות מסוימות מאפשרות את זה עבור בדיקות.

כמו כן, אם ה-tools שה-agent צריך פשוטים וסטטיים, function call ישיר ב-Python עדיף על פני MCP server שלם. MCP מצטדק כשצריך: isolation, versioning, sharing בין clients שונים.

בראיון: "מתי לא MCP?" כשה-tools הן פונקציות באותו codebase ואין צורך ב-isolation. MCP עבור גבול בין processes ו-standardization.

## חיבור

יחידה זו שייכת ל-M4 (agent engineering). היא בונה על `c-mcp-protocol` ו-`c-mcp-server`. היחידות שנפתחות ממנה:

- `m4-mcp-server-drill`: ליישם server בפועל עם stdio transport
- `m4-trust-tiering`: האמינות של tool calls תלויה ב-transport (local stdio vs. remote HTTP)
- `m4-prompt-injection`: ה-attack surface שונה ב-stdio ו-HTTP

```concepts
{"items":[{"id":"c-mcp-stdio","t":"MCP stdio transport","he":"הובלת stdio","d":"transport מקומי: ה-client מריץ את ה-MCP server כ-subprocess ומתקשר איתו דרך stdin/stdout ב-JSON lines","rel":["c-mcp-transport","c-mcp-server"],"node":"agents-loop"},{"id":"c-mcp-sse","t":"MCP SSE transport","he":"הובלת SSE","d":"transport רשתי מקורי: client שולח POST ל-endpoint, server דוחף תשובות דרך Server-Sent Events stream","rel":["c-mcp-transport","c-mcp-streamable-http"],"node":"agents-loop"},{"id":"c-mcp-streamable-http","t":"MCP Streamable HTTP","he":"Streamable HTTP","d":"transport רשתי מ-spec 2025-03-26: POST ל-/mcp, server עונה ב-JSON או SSE לפי הצורך; מתאים לסביבות serverless","rel":["c-mcp-sse","c-mcp-transport"],"node":"agents-loop"},{"id":"c-mcp-lifecycle","t":"MCP initialize lifecycle","he":"מחזור חיים של initialize","d":"handshake חובה בפתיחת כל חיבור MCP: client שולח initialize, server עונה, client שולח initialized; רק אחר כך tools זמינים","rel":["c-mcp-transport","c-mcp-server"],"node":"agents-loop"}]}
```
<!-- audited -->
