# 筆記 21：Markdown 加 Git 加 Agent 第二大腦（2026-12-24 深入彙整）

原文：Build a Second Brain in 15 Minutes: Just Markdown, Git, and an AI Agent（Roan Brasil Monteiro，7 分鐘，2026-07-19）
付費狀態：會員限定，2026-12-24 當日免費開放，已讀完整篇（含四張手繪圖，本文以文字重繪其結構）。
連結：https://medium.com/@roanmonteiro/build-a-second-brain-in-15-minutes-just-markdown-git-and-an-ai-agent-c9d74ba992bb
來源：2026-12-23 每日 digest 入選第 9 篇；使用者於 2026-12-24 指出當日免費並要求彙整。

### 一句話結論
第二大腦不需要資料庫、伺服器或訂閱：整個狀態就是 Git repo 裡的一組 `.md` 檔，agent 負責捕捉、分類、簡報與回顧。魔法不在「第二大腦」概念，而在純文字——可 grep、可 diff、可攜帶、任何 agent 都能讀。這正是你現在的 Medium 筆記庫＋GitHub 同步的個人知識版：同一哲學，差別只在 COG 把 skills 與 worker 分工也寫成文字檔。

### 文章在解決什麼問題
COG（Cognition＋Obsidian＋Git，開源專案 `huytieu/COG-second-brain`，MIT）的逐步教學：15 分鐘從 `git clone` 到第一份每日簡報，並講清每一步底層在做什麼——作者認為理解機制才是信任來源，照抄指令只會得到又一個被棄置的筆記系統。

### 系統架構（原文圖 1 重繪）
```
你（自然語言）
   │
   ▼
AI Agent（Claude Code / Cursor / Kiro / Gemini）
   │ 執行
   ▼
Skills（.claude/skills/，25 個）──委派──▶ 6 個 Worker Agents（Sonnet）
   │ 同步：GitHub / Linear / Slack / PostHog        │
   │ 讀寫                                          │ 讀寫
   ▼                                               ▼
.md 檔案（你的 vault）◀────────────────────────────┘
   ├── Git（歷史、回滾）
   └── iCloud（跨裝置同步）
```
核心一句話：自然語言進、Markdown 出。所謂智慧全是 skills——agent 在 vault 上執行的 Markdown 指令。

### 資料夾結構（原文圖 2 重繪）
```
COG-second-brain/
├── 00-inbox/          快速捕捉、braindump（先丟進來）
├── 01-personal/       健康、關係、財務
├── 02-side-projects/  副專案
├── 03-professional/   工作、職涯
├── 04-learning/       課程、閱讀
├── 05-knowledge/      框架、研究
├── 06-templates/      可重用範本
├── .claude/skills/    25 個 skills（braindump、daily-brief…）
├── .claude/agents/    6 個 worker agents（Sonnet）
├── AGENTS.md          通用 agent 指令
├── CLAUDE.md          Claude Code 指令
└── SETUP.md           同步、Obsidian、MCP 設定
```
編號資料夾放內容，隱藏資料夾放 agent 介面，全為純文字、無鎖定，任何編輯器可開；Obsidian 只是舒適的瀏覽方式（可選）。

### 重點拆解（七個步驟）

**Step 1 Clone**。範例：
```bash
git clone https://github.com/huytieu/COG-second-brain.git
cd COG-second-brain
# 有 Node 的捷徑：npx skills add huytieu/COG-second-brain
```
此時還沒有「大腦」，只有 skill 介面與目錄骨架。

**Step 2 Onboarding**。依 agent 不同：Claude Code 輸入 `/onboarding`、Cursor 用 `@onboarding`、Kiro 在 powers 面板啟用、通用 agent 說「Run the onboarding skill」。它問角色（工程師／PM／創辦人／設計師）據此排序 skills，問興趣與目標供每日簡報用。關鍵：答案寫成 agent 日後每次工作前都會讀的 profile 檔，不是行銷式個人化。

**Step 3 Braindump（每日動作）**。先說「I need to braindump」，把雜亂內容全倒出。原文範例：一句專案點子（把 Slack thread 變決策紀錄的工具）、對會議的不滿（roadmap 繞圈、沒人負責 migration）、三件待辦（週五前寄 Q3 數字給 Ana、預約牙醫、續訂 domain）。COG 分類歸檔：點子進 `00-inbox/` 並連結 `02-side-projects/`；會議筆記進 `03-professional/` 並標記涉及的人；待辦拆到 `01-personal/tasks.md` 與 `03-professional/tasks.md`，加上 Obsidian Tasks 相容的到期日格式 `📅 YYYY-MM-DD`。使用者不用整理任何東西；用一週後 vault 已有結構，而你未曾親手建過資料夾。

**Step 4 每日簡報**。輸入「Give me my daily brief」。依 onboarding 興趣抓新聞組裝：範例含三則相關新聞（每則附「為何重要」與來源連結）、一則 side project 生態系更新、一句提醒昨天的未結事項。簡報存為 Markdown（如 `00-inbox/briefs/2026-07-19-brief.md`），可搜尋、可連結、附引用——這使它不同於一般聊天回覆。十五分鐘閱讀壓縮成五分鐘，且只挑與你實際在做之事相關者。

**Step 5 每週回顧與「演化」**。輸入「Weekly review」，交叉比對該週所有傾倒找跨領域模式。範例發現：同一個瓶頸（onboarding 摩擦）在會議筆記、side-project 點子、抱怨中出現三次，回顧串起三者並建議一個實驗。每月「Consolidate my knowledge」把零散筆記轉成可重用框架。

自我演化迴路（原文圖 3 重繪）：
```
每日捕捉（braindump、briefs）→ 每週分析（模式、連結）
        ▲                              │
        │                              ▼
更好的捕捉（更敏銳的問題）← 每月整合（框架）
（沒有訓練、沒有權重——只是檔案隨時間互相引用、複利累積）
```
作者坦承「self-evolving」不是訓練權重，誠實說法是「複利式筆記」，而這已足夠有用。

**Step 6 Git＋iCloud 同步**。Git：commit vault 後可對「上週的想法」做 `git diff`、重組出錯時回滾，remote 用私有 repo 即可。iCloud：vault 放 iCloud Drive，Obsidian 行動版在手機讀寫同一批檔案。作者建議即使日常不用 Git 也在此處用：對自己想法的版本控制是他實際會用的功能。

**Step 7 團隊 skills 與 worker agents（進階）**。輸入「Team brief」把 GitHub、Linear、Slack、PostHog 匯入一份簡報；需要 `gh` CLI 與各 MCP 整合，缺整合時優雅降級，先從 GitHub 開始。

模型路由（原文圖 4 重繪）：
```
主 session — Opus（推理、綜合、決策）
6 個 Worker Agents — Sonnet（擷取、研究、檔案、API）
流程：1) worker 把結果寫到 /tmp/
      2) 只回傳狀態＋檔案路徑
      3) 主 session 綜合時才讀該檔
原則：大量資料以檔案參照移動，不以 token 在昂貴 session 中生成
```
價值：不必付昂貴模型逐 token 吐大量擷取內容，只付它閱讀與思考的費用——「第二大腦」產品常被忽略的成本工程。

**自寫 skill 與更新**。Skill 就是一個 `SKILL.md`（Kiro 為 `POWER.md`），結構是 description、trigger、steps；複製現成的改。擁有權測試：能否只編輯文字檔就新增能力、不碰程式碼。更新框架不動內容：
```bash
./cog-update.sh            # 互動式
./cog-update.sh --check    # 查看將變更什麼
./cog-update.sh --dry-run  # 模擬不套用
cat COG-VERSION            # 查看版本
```
客製過的 skill 更新時逐檔詢問保留／採用上游／合併。

**結論**。值得，但要為了正確理由：純文字可 grep、可 diff、可攜帶。下一步：clone、onboarding、先 braindump 三天再判斷。作者下一個問題：建在 `.md`＋Git 上的大腦，換成本地模型後能否零遷移存活。

### 取捨與地雷
- 「演化」是複利筆記不是學習：檔案互引、模式浮現，沒有權重更新。期待它「自己變聰明」會失望；期待它讓你看見跨領域模式則成立。
- 成本工程是真設計：worker 寫檔、主 session 讀檔，避免昂貴模型生成大量擷取 token。這與筆記 09 的「避免不必要的工作」同構——省的不是儲存，是生成。
- 框架／內容分離是更新安全的前提：skills 與筆記同 repo 但分區，更新只動框架。自己客製 skill 前先想清楚上游更新時如何合併。
- 優雅降級：團隊整合缺一塊不全壞，先 GitHub 再逐步加——與筆記 03 六角形架構「先 ports & adapters、需要再加」同一個漸進哲學。
- 鎖定風險低但習慣鎖定存在：資料是純文字可攜帶，但 braindump 分類與簡報格式是 COG 的約定，換系統要重建約定而非搬資料。

### 面試或實務角度
這篇是「AI 協作系統設計」的實例：狀態全在檔案、指令全是文字、昂貴模型只做推理、便宜 worker 做擷取——本質是把筆記 10 的「把驗證建進系統」與筆記 20 的「設計生產軟體的系統」落到個人工具。面試談 agent 系統設計時可引用：狀態放哪（檔案 vs 資料庫）、成本怎麼控（模型路由＋檔案參照）、如何避免鎖定（純文字＋Git）。對照你的工作流：Medium 筆記庫已是同哲學（markdown＋GitHub＋每日簡報），差別在 COG 把 skills 本身也版本化。

### 面試答題句型
「我設計 agent 系統時先決定狀態放哪：能放純文字檔就不用資料庫——可 grep、可 diff、可攜帶，Git 給歷史與回滾。成本上做模型路由：昂貴模型只推理與綜合，便宜 worker 做擷取與檔案操作，結果寫檔、只回傳路徑，避免大量資料以 token 穿過昂貴 session。所謂自我演化其實是複利筆記：每日捕捉、每週找模式、每月整合框架，檔案互引讓模式浮現，不需要訓練。」

### 付費狀態與可讀範圍
會員限定，2026-12-24 當日免費開放，已讀完整篇。四張手繪圖（架構、資料夾樹、回饋迴路、模型路由）以文字重繪收錄如上。
