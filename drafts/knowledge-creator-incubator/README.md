# 孵化知識型網紅 skill（Knowledge Creator Incubator）

> 草稿版本 0.1.0-draft，尚未發布。作者署名：＜待確認＞

## 這是什麼

這是一個通用的 agent skill（Agent Skills 格式，可用於 Claude Code、Cursor 和其他支援 SKILL.md 的 AI agent），讓 AI agent 陪著一位年輕人或個人創作者，用 **2 週、5 個實作階段**，把自己的經驗做成第一門小課程，並且真的把第一件內容公開發布。

**它的精神：**

- 很多年輕人在社會上拿不到機會：很多地方要你先有經驗、先有作品，才願意給你一個機會。這個方法的做法是反過來的，先讓你動手做，你做出來的作品，就是你的經驗。
- 不教很多堂理論，只做實作，因為理論聽再多，到了市場上面也不一定用得上。
- AI 是幫你的工具，題目、故事和判斷，都是你自己的。
- 2 週是一個簡單的篩選與啟動；上播之後，還有 1 到 2 個月的試錯，一起看數據、一起調整。
- 流量和收入，沒有人說得準，這個 skill 不做任何保證。

## 給誰用

- **想開始做知識型內容的年輕人或個人創作者：** 讓你的 AI agent 載入這個 skill，說「我想用孵化知識型網紅的方法開始做內容」，它會一題一題帶你做。
- **想篩選、陪跑多位創作者的組織：** 看 `references/organization-playbook.md`，把這個 skill 當成可以反覆執行的實驗，記錄結果，找出有效的賽道，並把有效的做法整理成課程與內容。

## 內容

```
knowledge-creator-incubator/
├── SKILL.md                         # agent 的主要工作流程（5 個階段、6 樣成品、2 週進度表、試錯循環）
├── README.md                        # 本檔
├── LICENSE-OPTIONS.md               # 授權選項說明（尚未選定）
└── references/
    ├── positioning-worksheet.md     # 定位工作單
    ├── script-template.md           # 逐字稿範本（完整句子、自然節奏）
    ├── production-checklist.md      # 影片、文章、封面製作檢查表
    ├── launch-and-market-reading.md # 上播與市場觀察指南、試錯回顧表
    ├── honest-mention-guide.md      # 如何在內容裡誠實地介紹工具或產品
    ├── organization-playbook.md     # 組織如何反覆執行、驗證並量產內容
    └── run-log-template.csv         # 組織的紀錄表範本
```

## 怎麼安裝

把 `knowledge-creator-incubator/` 資料夾放進你的 agent 的 skills 目錄即可，例如：

- Claude Code：`~/.claude/skills/` 或專案內的 `.claude/skills/`
- Cursor：專案內的 `.cursor/skills/`（或你使用的版本所支援的 skills 位置）
- 其他 agent：依照該 agent 的 SKILL.md 載入方式

（路徑可能隨工具版本不同，請以各工具的最新說明為準。）

## 5 個階段

1. 用 AI 找到自己的定位和選題
2. 用 AI 寫逐字稿，並用 AI 配音
3. 用 AI 做出影片、文章和封面
4. 上播，並用 AI 快速了解市場
5. 在內容中誠實地介紹工具或產品，並提交成品

**6 樣成品：** 定位一頁紙、3 份逐字稿、至少 2 支完成的影片、至少 1 件公開內容、1 段合規的產品介紹段落、內容守則簽署。

## 使用原則

- 使用者提供經驗，agent 不編造。
- 每個案例，不是使用者本人的，都標「虛構示意」。
- 不模仿任何真人的聲音。
- 揭露合作關係，不誇大，不保證。
- 使用他人資料前，先取得同意。

## 授權

尚未選定。選項說明請見 `LICENSE-OPTIONS.md`。

---

## English summary

**Knowledge Creator Incubator** is a generic, reusable agent skill (SKILL.md format) that guides a young person or micro knowledge creator through a **2-week, 5-stage, hands-on sprint**: (1) positioning and topic selection with AI plus their own experience, (2) AI-assisted scripts and voice-over, (3) video, article and cover production, (4) first public launch and AI-assisted market reading, and (5) an honest, disclosed product/tool mention and submission of six finished items. After launch it runs a 1–2 month trial-and-error loop with a four-metric check-in every two weeks. It promises no traffic or income.

**Principles:** AI assists, the creator decides; the creator's own experience is the material; every example not from the user is labeled fictional; no imitation of real people's voices; disclose any partnership; no exaggeration.

**For organizations:** `references/organization-playbook.md` explains how to run the skill repeatedly, collect results (`run-log-template.csv`), see which niches and topics work, and turn winning approaches into courses and templates, with consent and privacy rules.

Primary language: Traditional Chinese (zh-Hant). An English version of the full skill is not included yet.

License: not selected yet; see `LICENSE-OPTIONS.md`.
