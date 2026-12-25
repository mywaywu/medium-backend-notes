# 筆記 25：用 Ontology 讓 agent 更聰明（2026-12-25 深入彙整）

原文：How to make your agents smarter— A fun introduction to Ontology（Abhirupa Mitra，5 分鐘）
付費狀態：會員限定，作者提供免費連結（個人網站全文），已讀完整篇。
連結：https://medium.com/@mitra.abhirupa/how-to-make-your-agents-smarter-a-fun-introduction-to-ontology-90d411d73253
來源：2026-12-25 每日 digest 入選第 7 篇。

### 一句話結論
Ontology 是給 agent 的語意模型：定義概念、關係與規則，讓「咖啡」沿關係解析成你的固定訂單，而不是猜一個品項。事實住在知識圖譜裡，詞彙與規則住在 ontology 裡；推論出的事實要和明說的事實分開，匹配弱時先問、不要猜。減少幻覺與脈絡漂移是主張，但作者明說要量測、不要假設。

### 文章在解決什麼問題
開場範例：你每天 9 點點 cold brew 加香草蛋白奶泡，某天只說「給我一杯咖啡」，agent 給了 cappuccino——它懂字面、不懂你。Ontology 給 agent 個人或團隊專屬的脈絡：概念、關係、規則的共享理解。延伸問題：幫工程團隊做第二大腦（agentic memory）時，ontology 如何當語意層。靈感來自 Neo4j Emil Eifrem 的演講「Thinner Agents on a Smarter Substrate」。

### 重點拆解

**一、四個原則**。Discovery（沿概念關係發現相關資訊）、Trust（結構化理解資訊來源與知識間關係）、DRY（資訊與關係跨 workflow 重用）、Self-learning（從執行軌跡學習、改善後續運行）。

**二、三層架構**（原文圖重繪）：
```
1. Business ontology   人用的語言：術語、概念、關係
                       （工程師說 checkout，不說 pay-gateway）
        │ MAPS_TO
2. Technical ontology  系統如何表示：schemas、IDs、repos、tables
3. Execution traces    每次 agent 運行的紀錄＝自我學習的訊號
實作：Neo4j property graph（關係）＋ LangGraph（workflow 用結構化脈絡執行）
```

**三、怎麼建**。Property graph 三類節點：business（`Concept`、`Alias`）、technical（`Service`、`Repo`、`Table`）、traces（`Run`）；每條邊帶 `source`、`createdBy`、`confidence`、`validFrom`。五步驟：
1. 從真問題開始：收集 10–20 個大家真的會問的問題，抽關鍵術語與關係；LLM 提議、人核准。
2. 拉技術事實：從 service catalog、`CODEOWNERS`、deploy events 等 systems of record 載入；以穩定 ID 做 idempotent `MERGE`，重跑不產生重複。
3. 連接兩層：加 `MAPS_TO` 邊，先從明顯的 alias 開始。
4. Agent 接入 LangGraph：先 alias lookup、embedding 相似度當 fallback；走訪 2–3 跳、抓資料、回答時引用每條邊的 source；寫回一個 `Run`。Fallback 弱匹配＝低信心，先問不要猜。
5. 凍結問題集當 baseline，比較有圖／沒圖的答案差異。

**四、怎麼維護**。當程式碼加資料管線經營：技術層以 webhooks＋夜間 reconcile 從來源系統重同步（作者警告：這會很貴）；業務層在 git 版控（YAML 或 Cypher migrations），domain owner 當 reviewer，術語變更就是一個 PR。排程查詢偵測 drift：orphan nodes、沒有 `MAPS_TO` 的技術實體、`lastVerified` 超過 N 天的邊、零命中的 alias；agent 解析不了的術語從 traces 進 review backlog。凍結評估集在 CI 跑，每次 ontology 變更都驗證，壞編輯在到達 agent 前就失敗。

### 取捨與地雷
- 推論是雙面刃：沿關係推論正是 agent 出錯的地方。明說事實 vs 推論事實必須分開標記（邊上的 `confidence`／`source` 就是為此），低信心先問——「你的老樣子 cold brew？」勝過猜。
- 維護成本真實存在：webhooks＋夜間 reconcile「會很貴」；ontology 不是建完就好，是持續的資料管線＋術語治理。沒有 owner 的 ontology 會 drift 成另一份過期文件。
- 先量測再宣稱：減少幻覺是假設，凍結問題集＋有圖沒圖對照才是證據。沒有 baseline 的語意層是信仰。
- Alias 先行、embedding 兜底：確定性解析優先，機率匹配只當 fallback 且標低信心——與筆記 19「預設站在安全那邊」同構。

### 面試或實務角度
這篇與筆記 21（第二大腦：markdown＋Git）是同一問題的兩種答案：筆記 21 用檔案與 skills，筆記 25 用圖譜與語意層。差別在查詢形狀：檔案擅長人讀與版控，圖擅長沿關係走訪與出處追蹤。面試談 agent memory 時，講得出三層（業務語言／技術表示／執行軌跡）、邊帶 provenance、凍結評估集驗證，是 Staff 等級的完整度。與筆記 12「真相住在哪」接：ontology 的邊就是把權威與出處寫明。

### 面試答題句型
「Agent 缺的不是記憶量，是語意：ontology 定義概念、關係與規則，事實住知識圖譜，每條邊帶 source、confidence、validFrom。架構分三層——業務語言、技術表示、執行軌跡——用 MAPS_TO 連接；解析先 alias 後 embedding，弱匹配先問不猜。維護當程式碼加資料管線：技術層夜間 reconcile、業務層 git 版控、drift 偵測、凍結評估集在 CI 把關。減少幻覺要量測，不假設。」

### 付費狀態與可讀範圍
會員限定，作者提供免費連結，已讀完整篇。三層架構圖以文字重繪收錄如上。
