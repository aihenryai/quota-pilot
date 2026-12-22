# Quota Pilot

[English below](#english)

<div dir="rtl">

## מה זה

כלי ה-AI שלך עובד עם מכסה: 5 שעות, יום או שבוע. בדרך כלל מגלים שהיא נגמרה באמצע משימה.

Quota Pilot גורם לכלי עצמו לשים לב לזה. הוא בודק כמה נוצל, אומר אם הקצב יספיק עד האיפוס, מזהיר כשעוברים 70% ולפני משימה יקרה, ועובד חסכוני יותר ככל שמתקרבים לגבול.

כך זה נראה (מספרים לדוגמה):

</div>

```
Credit: slightly fast
Week   ███████░░░ 68%   resets Thu
Today  █████░░░░░ 46%   of daily cap
Fine for normal work. I'd leave the video for Thursday.
```

<div dir="rtl">

## מה מתאים לי

| במה אתה משתמש | מה לקחת |
|---|---|
| סוכן עם כלים, כמו Claude Code או Codex | [הסקיל](skills/quota-pilot/SKILL.md) |
| צ'אט רגיל, כמו ChatGPT, Grok או Gemini | [הפרומפט בעברית](prompt/quota-aware-prompt.he.md) |

צ'אט רגיל בדרך כלל לא יכול לראות את השימוש שלך. הוא יחפש את המגבלות הרשמיות, או יבקש ממך צילום מסך פעם אחת.

## התקנה

**צ'אט רגיל:** מעתיקים את הפרומפט ומדביקים בהוראות הקבועות של הצ'אט.

**Claude באתר או באפליקציה:**

1. מורידים את הריפו: כפתור Code ואז Download ZIP.
2. פותחים את הקובץ, נכנסים לתיקיית `skills` ומכווצים ל-ZIP את התיקייה `quota-pilot` שבתוכה.
3. נכנסים ל-claude.ai/plugins, לוחצים Add ואז Upload plugin, ומעלים את ה-ZIP. אם מופיע אצלך Customize, הדרך היא Customize, משם Skills, ואז Upload a skill.

צריך ש-Code execution יהיה פעיל בהגדרות.

**Claude Code:** מעתיקים את התיקייה `skills/quota-pilot` אל `~/.claude/skills/`.

**Codex:** מעתיקים את אותה תיקייה אל `~/.agents/skills/`.

פקודות מוכנות להעתקה נמצאות [בחלק האנגלי](#install).

## עובדים עם כמה סוכנים?

הרעיון: טבלה אחת משותפת, וכל סוכן מעדכן בה רק את השורה שלו - כמה נוצל, מתי מתאפס ומתי עודכן. לפני משימה בודקים בטבלה למי יש מקום, ושולחים אותה אליו.

שני דברים שכדאי לזכור:

- סוכנים שחולקים אותו מנוי חולקים גם את אותה מכסה. להעביר ביניהם משימה לא חוסך כלום.
- 10% ממנוי גדול יכולים להיות יותר מ-50% ממנוי קטן. משווים לפי עלות המשימה, לא לפי אחוזים.

הטבלה יכולה להיות קובץ, גיליון או דף משותף. הפירוט נמצא בסעיף 7 של הסקיל.

## טוב לדעת

- הסקיל לא קורא סיסמאות ולא קונה קרדיט בלי אישור מפורש.
- הוא מסמן כל מספר: נקרא מהמוצר, פורסם רשמית או הערכה.
- זו גרסה 1.1. החישובים נבדקו על נתוני דוגמה, והסקיל עוד לא נוסה בכל המוצרים. מצאת בעיה? אפשר לפתוח Issue.

נוצר על ידי הנרי שטאובר · BinTech AI · [bintechai.com](https://bintechai.com)

</div>

---

## English

### What it is

AI tools run on allowances: 5 hours, a day, a week. Most people find out theirs is gone in the middle of a task.

Quota Pilot makes the tool itself pay attention. It checks how much is used, says whether the pace will last until the reset, warns once you pass 70% and before an expensive job, and works more economically as the limit gets closer.

### Which one do I need

| You use | Take |
|---|---|
| An agent with tools, such as Claude Code or Codex | [The skill](skills/quota-pilot/SKILL.md) |
| A chat app, such as ChatGPT, Grok or Gemini | [The prompt](prompt/quota-aware-prompt.en.md) |

A chat app usually can't see your usage. It will look up the official limits, or ask you once for a screenshot.

### Install

**Chat apps:** copy the prompt and paste it into the app's custom instructions.

**Claude on the web or in the app:**

1. Download this repo: Code, then Download ZIP.
2. Unzip it, open the `skills` folder, and zip the `quota-pilot` folder inside it.
3. Go to claude.ai/plugins, click Add, then Upload plugin, and upload that ZIP. If your sidebar shows Customize, go to Customize > Skills and choose Upload a skill.

Code execution must be turned on in your settings.

**Claude Code:**

```bash
git clone https://github.com/aihenryai/quota-pilot.git
mkdir -p ~/.claude/skills
cp -r quota-pilot/skills/quota-pilot ~/.claude/skills/
```

It loads by itself when relevant, or type `/quota-pilot`.

**Codex:**

```bash
git clone https://github.com/aihenryai/quota-pilot.git
mkdir -p ~/.agents/skills
cp -r quota-pilot/skills/quota-pilot ~/.agents/skills/
```

### Running several agents?

Keep one shared table where each agent updates only its own row: how much is used, when it resets, when the row was updated. Before a job, check who has room and send it there.

Two things to remember:

- Agents on the same plan share the same allowance. Moving a job between them saves nothing.
- 10% of a large plan can be more than 50% of a small one. Compare what the job costs, not the percentages.

The table can be a file, a spreadsheet or a shared page. Section 7 of the skill has the details.

### Good to know

- The skill never reads passwords, and never buys credit without a clear yes.
- It labels every number: read from the product, officially published, or estimated.
- This is version 1.1. The calculations were checked on sample data, and the skill has not been tried in every product yet. Found a problem? Open an issue.

Made by Henry Stauber · BinTech AI · [bintechai.com](https://bintechai.com)

## License

[MIT](LICENSE)
