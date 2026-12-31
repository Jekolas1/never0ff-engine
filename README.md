# never0ff engine

המנוע של הצוות הדיגיטלי שלכם: שרת קטן שרץ ב-Railway, קורא את דפי ההוראות של הסוכנים, שולח אותם לקלוד, שומר את השיחות במסד הנתונים, ומדבר איתכם בוואטסאפ. גם כשהמחשב כבוי.

לא צריך לשנות כאן קוד. כל ההגדרות של הסוכנים שלכם נמצאות בתיקייה שלכם במחשב (`never0ff-work`), לא בריפו הזה.

## הקמה (שיעור 3 בקורס)

1. **עותק משלכם:** בעמוד הזה לוחצים `Use this template` ← `Create a new repository`, נותנים שם (למשל `never0ff-office`) ובוחרים **Private**.
2. **Railway:** `New Project` ← `Deploy from GitHub repo` ← בוחרים את העותק. Railway בונה לפי ה-`Dockerfile`.
3. **מסד נתונים:** באותו פרויקט `+ New` ← `Database` ← `PostgreSQL`.
4. **משתנים** (בלשונית `Variables` של המנוע):

| שם | מה כותבים |
|---|---|
| `DATABASE_URL` | בוחרים מהרשימה את המשתנה של ה-PostgreSQL (Reference variable), לא מעתיקים סיסמה |
| `HUB_TOKEN` | סיסמה ארוכה ואקראית שאתם ממציאים (32 תווים לפחות) |
| `ANTHROPIC_API_KEY` | המפתח מ-console.anthropic.com |
| `CLAUDE_MODEL` | `claude-haiku-5-5` (ברירת המחדל לכל סוכן שלא נקבע לו מודל) |

5. `Settings` ← `Networking` ← `Generate Domain`.
6. **בדיקה:** פותחים `https://<הכתובת>/health`. אם כתוב `"database":"connected"`, המנוע עובד.

⚠️ מפתחות וסיסמאות נכנסים **רק** ללשונית Variables של Railway. לא לקוד, לא לקבצים ולא לצ'אט.

## חיבור התיקייה שלכם (סנכרון)

1. מעתיקים את `tools/sync.pl` לתיקייה `~/never0ff-work/sync.pl`.
2. מעתיקים את `tools/agents.example.json` ל-`~/never0ff-work/agents.json`, ומעדכנים: את `hub_url` (הכתובת מצעד 5) ואת רשימת הסוכנים שלכם.
3. בדיקה בלי לשנות כלום: `perl ~/never0ff-work/sync.pl --dry-run`
4. סנכרון אמיתי: `perl ~/never0ff-work/sync.pl`. הסקריפט מבקש את ה-`HUB_TOKEN` (ההקלדה מוסתרת).

הסנכרון עובד לשני הכיוונים ולא מוחק כלום. דפי ההוראות של הסוכנים עוברים תמיד מהמחשב לענן בלבד, לכן עורכים אותם רק במחשב. קובץ שהשתנה גם במחשב וגם בענן לא נדרס: הגרסה מהענן נשמרת לידו בשם `<שם>.cloud-conflict-<תאריך>.<סיומת>`.

### agents.json

```json
{
  "hub_url": "https://YOUR-ENGINE.up.railway.app",
  "shared": ["clients", "shared"],
  "agents": {
    "ceo": { "instructions": "Agents/ceo/ceo.md", "names": ["מני"], "tools": ["ask_agents"], "shared_write": true },
    "quotes": { "instructions": "Agents/quotes/role.md", "names": ["דנה"], "model": "claude-haiku-5-5" }
  }
}
```

- **מזהה הסוכן** (`ceo`, `quotes`): אותיות באנגלית, ספרות, `-` ו-`_`.
- `instructions`: הקובץ עם ההוראות, ביחס ל-`never0ff-work`. אם לא כתוב, נבדקים `Agents/<id>/role.md`, `Agents/<id>/ceo.md` ו-`Agents/<id>/plugin/skills/<id>/SKILL.md`.
- `names`: השמות שבהם פונים לסוכן בוואטסאפ ("דנה, ...").
- `tools`: יכולות נוספות. ראו בהמשך.
- `shared_write`: האם הסוכן רשאי לכתוב לתיקיות המשותפות (`shared` ברשימה למעלה). בלי זה הוא כותב רק ל-`Agents/<id>/`.
- `model`: מודל לסוכן הזה. ריק = `CLAUDE_MODEL`.
- `schedule` (לא חובה): `{"at": "08:30", "message": "...", "notify": "9725XXXXXXXX"}` מריץ את הסוכן כל יום בשעה הזאת. עם `notify`, התוצאה נשלחת למספר הזה בוואטסאפ.

## וואטסאפ (שיעור 4 בקורס)

### דרך Whapi

| שם | מה כותבים |
|---|---|
| `WHAPI_TOKEN` | ה-Token של הערוץ ב-Whapi |
| `WEBHOOK_SECRET` | עוד סיסמה אקראית שאתם ממציאים |
| `ALLOWED_NUMBERS` | המספרים שמורשים לדבר עם הצוות, מופרדים בפסיק, למשל `972501234567` |

ב-Whapi מגדירים Webhook להודעות נכנסות: `https://<הכתובת>/whapi/<WEBHOOK_SECRET>`, ומדליקים **Auto Download** כדי שתמונות ומסמכים יגיעו.

פונים לסוכן בשמו ("מני, מה המצב?"). הודעות הבאות נשארות אצל אותו סוכן, עד שפונים לסוכן אחר בשמו. הודעות ממספרים שלא ברשימה, ומקבוצות, לא מקבלות תשובה.

### דרך Meta WhatsApp Cloud API (לא חובה, אפשר במקביל ל-Whapi)

`META_TOKEN`, `META_PHONE_NUMBER_ID`, `META_VERIFY_TOKEN`, `META_APP_SECRET` (ולא חובה `META_GRAPH_VERSION`, ברירת מחדל `v23.0`). כתובת ה-Callback אצל Meta: `https://<הכתובת>/meta/<WEBHOOK_SECRET>`, עם המנוי לשדה `messages`. מחוץ לחלון של 24 שעות Meta מקבלת רק תבניות מאושרות.

## יכולות נוספות לסוכן (`tools`)

| כלי | מה הוא נותן |
|---|---|
| `web_search` | חיפוש באינטרנט (של Anthropic) |
| `code_execution` | הרצת Python בסביבה סגורה של Anthropic (גרפים, תמונות, מסמכים). קבצים שנשמרים ב-`$OUTPUT_DIR` נשלחים עם התשובה |
| `ask_agents` | העברת משימה לסוכן אחר בצוות וקבלת התשובה שלו (למשל המנכ״ל מעביר לסוכן מנהל) |
| `fetch_image` | הורדת תמונות מאתרים מאושרים בלבד (הרשימה בקובץ `Agents/<id>/current-state.md` של הסוכן) |
| `remove_background` | הסרת רקע מתמונה (rembg). צריך כ-1.5GB זיכרון בזמן הריצה |
| `gemini` | שאלת מחקר ל-Google Gemini עם חיפוש בגוגל. דורש משתנה `GEMINI_API_KEY` |

## משתנים לא חובה

- `TZ_NAME`: אזור הזמן של התזמונים. ברירת מחדל `Asia/Jerusalem`.
- `WORK_FOLDER`: שם התיקייה במחשב שההוראות מזכירות. ברירת מחדל `never0ff-work`.
- `GEMINI_API_KEY`, `GEMINI_MODEL`: לכלי `gemini`.

## מה נשמר איפה

- **בריפו (GitHub):** רק הקוד של המנוע. בלי מידע על לקוחות ובלי מפתחות.
- **במסד הנתונים:** הסוכנים, דפי הידע והקבצים, השיחות בוואטסאפ, והיומנים של הריצות המתוזמנות. אפשר למחוק ממנו מידע על לקוח שמבקש.
- **ב-Railway Variables:** כל המפתחות והסיסמאות.

## API (לסקריפטים ול-Claude Code)

כל הבקשות, חוץ מ-`/health`, צריכות `Authorization: Bearer <HUB_TOKEN>`.

- `GET /health`: מצב המנוע ומסד הנתונים.
- `GET /agents` · `PUT /agents/{id}` `{"instructions", "tools", "shared_write", "names", "model"}`
- `POST /agents/{id}/chat` `{"conversation_id", "message"}` מחזיר `reply` ו-`files`.
- `GET|PUT /agents/{id}/knowledge/<key>` (ידע בטקסט) · `GET|PUT /agents/{id}/files/<key>` (קבצים). `_shared` הוא המרחב המשותף לכל הסוכנים.
- `PUT|DELETE /agents/{id}/schedule` · `POST /agents/{id}/schedule/run` · `GET /schedules`
- `GET /sync/manifest`: רשימת כל הידע והקבצים עם sha256, לסנכרון.

מפתחות ידע הם נתיבי קבצים (`clients/acme.md`). מפתחות תחת `Agents/<id>/` פרטיים לסוכן; כל השאר משותפים, וכל סוכן יכול לקרוא אותם.

## עלויות

- כל סוכן יכול לקבל מודל משלו: Sonnet לסוכנים שצריכים שיקול דעת, Haiku למשימות פשוטות.
- המנוע משתמש ב-prompt caching, כך שצעדים חוזרים באותה ריצה זולים יותר. כל צעד נרשם ביומן של Railway עם מספר הטוקנים.
- הודעות ממספרים שלא ב-`ALLOWED_NUMBERS` לא מגיעות לקלוד ולא עולות כסף.
