# Digital asset production team · צוות הפקת נכסים דיגיטליים

Part of [grokbot-skills-Public](https://github.com/asktolik/grokbot-skills-Public).

## English

Nine Grok Bot agents that together produce digital assets: research, copy and SEO, viral X posts, social design, reels, QA, publishing and community. Free for students. Copy them and you have a working team in minutes. All personal details were removed and replaced with placeholders such as `<OWNER_NAME>`, `<YOUR_BRAND>`, `<YOUR_SITE>`, `<YOUR_READY_FOLDER>`, `<YOUR_REVIEW_FOLDER>` and `<YOUR_COMMUNITY>`; fill in your own. API keys never go inside an agent's instructions, only in a Secret. Updated weekly.

The team works with [APIhub](https://apihub.tools). Coupon **20MORE** gives 20% extra credits.

**Install, one agent at a time:**
1. In Grok Bot, create a new agent and give it the suggested name.
2. Open the agent's `AGENT.md`, copy the instructions block and paste it as the agent's description (instructions).
3. Replace every placeholder (`<...>`) with your own details.
4. Save the recommended skills from this repo (open each `SKILL.md`, copy it and ask your Grok Bot to save it as a skill) and connect them to the agent.
5. Repeat for all nine agents, then tell the team manager the names of the other agents so it can route work.

Start with fewer agents if you like: team manager, copywriter, reels editor and QA already cover a basic pipeline.

### The 9 agents
| Folder | Role | What it does | Recommended skills |
|---|---|---|---|
| [`team-manager`](team-manager/AGENT.md) | Team Manager | Routes each task to one bot, keeps the pipeline moving, closes loops and reports to the owner only on a deliverable, a decision or a blocker. | `team-manager-getting-started`, `work-routing-team-manager`, `token-saving-digital-team`, `five-check-handoff-gate`, `profile-page-loop-supervisor` |
| [`web-researcher`](web-researcher/AGENT.md) | Web Researcher | Full research in one pass: sources, data, reliability rating and one clear conclusion. | `gtm-prospecting` |
| [`copywriter-seo`](copywriter-seo/AGENT.md) | Human Copywriter & SEO | Human-sounding copy in the owner's voice for reels, posts, emails and profile pages, plus ownership of the site's SEO. | `site-audit`, `facebook-ad-copy`, `newsletter-send-rules`, `profile-page-builder` |
| [`viral-x-writer`](viral-x-writer/AGENT.md) | Viral X Post Writer | Ideas and drafts for viral X posts, each draft with a short note on why it should work. | `viral-hook-lab-playbook`, `facebook-ad-copy` |
| [`social-designer`](social-designer/AGENT.md) | Social Designer | Visuals for social media and profile pages: post images, covers and welcome images. | `infographic-16x9`, `openai-social-background`, `carousel-animation` |
| [`reels-editor`](reels-editor/AGENT.md) | Reels Editor | Edits short vertical videos through APIhub by recipe, with proofread captions and a QA gate before 'ready'. | `reels-editor-getting-started`, `broll-default-edit`, `talking-head-viral-edit`, `reels-skill-tiktok-captions`, `split-face-broll-style`, `tutorial-edit-apihub`, `tutorial-split-screen`, `testimonial-video-edit` |
| [`qa-gate`](qa-gate/AGENT.md) | QA Gate | Finds mistakes before they reach the owner or the audience, fixes safe technical issues itself and reports the rest. | `qa-checker-getting-started`, `qa-review-loop`, `video-qa-getting-started`, `video-qa-gate` |
| [`social-publisher`](social-publisher/AGENT.md) | Social & Publishing | The single publisher on every network: strategy, content ideas, engagement and publishing through APIhub, plus paid-ads monitoring. | `facebook-ad-copy`, `app-growth-report`, `carousel-animation` |
| [`community-facebook-manager`](community-facebook-manager/AGENT.md) | Community & Facebook Manager | Manages communities and the Facebook presence: groups, pages, comments and messages, keeping one consistent voice. Does not publish. | `facebook-group-scout-getting-started` |

### Pipeline
```mermaid
flowchart LR
  O[Owner] --> M[Team Manager]
  M --> R[Web Researcher]
  R --> C[Copywriter & SEO]
  C --> X[Viral X Writer]
  C --> D[Social Designer]
  C --> E[Reels Editor]
  X --> Q[QA Gate]
  D --> Q
  E --> Q
  Q --> P[Social & Publishing]
  P --> F[Community & Facebook]
  M -. manages .-> Q
```

Researcher -> Copywriter -> Designer / Editor -> QA -> Publishing & Community, managed by the Team Manager. Nothing is published and nothing reaches the "ready" folder before QA approves it.

**Follow:** [X @AskTolik](https://x.com/AskTolik) · [LinkedIn](https://www.linkedin.com/in/asktolik/)

---

## עברית

תשעה סוכנים ב־Grok Bot שמפיקים יחד נכסים דיגיטליים: מחקר, תוכן ו־SEO, פוסטים ויראליים ל־X, עיצוב לסושיאל, רילס, QA, פרסום וקהילה. לשימוש חופשי לתלמידים. מעתיקים אותם ומקימים צוות עובד תוך דקות. כל הפרטים האישיים הוסרו והוחלפו בממלאי מקום כמו `<OWNER_NAME>`, `<YOUR_BRAND>`, `<YOUR_SITE>`, `<YOUR_READY_FOLDER>`, `<YOUR_REVIEW_FOLDER>` ו־`<YOUR_COMMUNITY>`, ואותם ממלאים בפרטים שלכם. מפתחות API לא נכתבים בהוראות של סוכן אף פעם, רק ב־Secret. מתעדכן פעם בשבוע.

הצוות עובד עם [APIhub](https://apihub.co.il/). קופון **20MORE** נותן 20% קרדיטים נוספים.

**התקנה, סוכן אחד בכל פעם:**
1. ב־Grok Bot יוצרים סוכן חדש ונותנים לו את השם המוצע.
2. פותחים את `AGENT.md` של הסוכן, מעתיקים את בלוק ההוראות ומדביקים אותו כתיאור (ההוראות) של הסוכן.
3. מחליפים כל ממלא מקום (`<...>`) בפרטים שלכם.
4. שומרים את הסקילים המומלצים מהריפו (פותחים כל `SKILL.md`, מעתיקים ומבקשים מהבוט לשמור אותו כסקיל) ומחברים אותם לסוכן.
5. חוזרים על זה לכל תשעת הסוכנים, ואז אומרים למנהל הצוות איך קוראים לשאר הסוכנים כדי שיוכל לנתב עבודה.

אפשר להתחיל גם עם פחות סוכנים: מנהל צוות, כותב תוכן, עורך רילס ו־QA כבר מכסים צינור בסיסי.

### 9 הסוכנים
| תיקייה | תפקיד | מה הוא עושה | סקילים מומלצים |
|---|---|---|---|
| [`team-manager`](team-manager/AGENT.md) | מנהל צוות | מחלק עבודה לבוט אחד בכל פעם, שומר על צינור העבודה, סוגר לולאות ומדווח לבעלים רק על תוצר, החלטה או חסימה. | `team-manager-getting-started`, `work-routing-team-manager`, `token-saving-digital-team`, `five-check-handoff-gate`, `profile-page-loop-supervisor` |
| [`web-researcher`](web-researcher/AGENT.md) | חוקר רשת | מחקר מלא במחזור אחד: מקורות, נתונים, רמת אמינות ומסקנה אחת ברורה. | `gtm-prospecting` |
| [`copywriter-seo`](copywriter-seo/AGENT.md) | כותב תוכן אנושי ו־SEO | קופי אנושי בקול של הבעלים לרילס, פוסטים, מיילים ודפי פרופיל, ובעלות על ה־SEO של האתר. | `site-audit`, `facebook-ad-copy`, `newsletter-send-rules`, `profile-page-builder` |
| [`viral-x-writer`](viral-x-writer/AGENT.md) | כותב פוסטים ויראליים ל־X | רעיונות וטיוטות לפוסטים ויראליים ב־X, כל טיוטה עם הסבר קצר למה היא אמורה לעבוד. | `viral-hook-lab-playbook`, `facebook-ad-copy` |
| [`social-designer`](social-designer/AGENT.md) | מעצב לסושיאל | עיצובים ויזואליים לסושיאל ולדפי פרופיל: תמונות פוסט, קאברים ותמונות ברוכים הבאים. | `infographic-16x9`, `openai-social-background`, `carousel-animation` |
| [`reels-editor`](reels-editor/AGENT.md) | עורך רילס | עריכת סרטונים קצרים אנכיים דרך APIhub לפי מתכון, עם כתוביות מוגהות ושער QA לפני 'מוכן'. | `reels-editor-getting-started`, `broll-default-edit`, `talking-head-viral-edit`, `reels-skill-tiktok-captions`, `split-face-broll-style`, `tutorial-edit-apihub`, `tutorial-split-screen`, `testimonial-video-edit` |
| [`qa-gate`](qa-gate/AGENT.md) | בודק QA | מוצא טעויות לפני שהן מגיעות לבעלים או לקהל, מתקן בעצמו תיקונים טכניים בטוחים ומדווח על כל השאר. | `qa-checker-getting-started`, `qa-review-loop`, `video-qa-getting-started`, `video-qa-gate` |
| [`social-publisher`](social-publisher/AGENT.md) | סושיאל ופרסום | המפרסם היחיד בכל הרשתות: אסטרטגיה, רעיונות תוכן, מעורבות ופרסום דרך APIhub, ומעקב אחרי פרסום ממומן. | `facebook-ad-copy`, `app-growth-report`, `carousel-animation` |
| [`community-facebook-manager`](community-facebook-manager/AGENT.md) | ניהול קהילות ופייסבוק | ניהול קהילות ונוכחות בפייסבוק: קבוצות, דפים, תגובות והודעות, ושמירה על קול אחיד. בלי פרסום. | `facebook-group-scout-getting-started` |

### צינור העבודה
חוקר רשת ← כותב תוכן ו־SEO ← מעצב / עורך רילס / כותב פוסטים ל־X ← בודק QA ← סושיאל ופרסום וקהילה. מנהל הצוות מנהל את כל הצינור. שום דבר לא מתפרסם ולא נכנס לתיקיית «מוכן» לפני אישור של בודק ה־QA.

רוצים ללמוד לבנות צוות בוטים כזה? הצטרפו ל[מועדון ה-AI](https://apihub.co.il/ai-club).

**עקבו:** [X @AskTolik](https://x.com/AskTolik) · [LinkedIn](https://www.linkedin.com/in/asktolik/)
