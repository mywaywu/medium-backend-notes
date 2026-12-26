# 筆記 28：別再預設 Medallion 架構（2026-12-26 深入彙整）

原文：Why you should STOP defaulting to the Medallion Architecture（Garret Gallo，9 分鐘，2026-12-16）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@garretgallo17/why-you-should-stop-defaulting-to-the-medallion-architecture-0f3fcd71b546
來源：2026-12-26 每日 digest 入選第 3 篇。

### 一句話結論
Bronze／Silver／Gold 是依精煉程度分層的 design pattern，不是完整架構。它比沒有組織好得多，但不該當預設答案把所有資料塞進三個餅乾模桶子。真正的架構問題——重跑是否 idempotent、semantic model 用 import 還是 direct lake、中間步驟要不要 materialize——Medallion 一個都沒回答。

### 文章在解決什麼問題
Medallion 被過度使用：LinkedIn、個人專案、職場環境都把它當資料架構的預設解，不管專案複雜度與需求。作者提出三個問題：命名錯誤（三層之外還有層）、以及 Gold 層可以被消費者取代。

### 重點拆解

**一、它是 design pattern，不是 architecture**。Medallion 描述資料在管線中處於哪個精煉階段；架構是資料如何收集、儲存、治理的藍圖，定義資料如何流動、元件如何連接。把 pattern 當架構，會讓團隊以為分好三層就設計完了，其實關鍵決策都還沒做。

**二、三層之外的層**（原文圖重繪）：
```
Ingestion → Bronze → Intermediate → Silver → Gold → Data Marts
原始檔落地   原始表    共用重運算     清洗後    商業就緒  部門專屬
（可重跑）             （可 ephemeral）                  客製視圖
```
- **Ingestion layer**：檔案先落專屬資料夾再處理（作者用 Databricks Auto Loader 處理每日 JSON）。分離 extraction 與 processing：測試、除錯、schema 變更、重建 Bronze 都不必再打 API；也不再受 API 限流、歷史資料不可得、來源 downtime 影響。資料量大、重跑貴時尤其重要。
- **Intermediate**：重 join／重轉換多處需要時算一次共用，省運算成本＋DRY（改一處）＋程式碼乾淨。dbt ephemeral materialization 是進階版：不建表、把 CTE 注入下游模型——邏輯定義一次、多處重用，lakehouse 不會膨脹到上百張只為支援另一個轉換的表。
- **Data marts**：部門要 Gold 表的客製視圖（加達標旗標、換指標口徑）時，從 Gold 衍生 mart，而不是一直改那張共用 Gold 表——避免混雜業務邏輯、污染服務多個消費者的資料集，Gold 保持 single source of truth。
- 但不要為加層而加層：定義不清的層比三層更糟。

**三、消費者可以取代一層**。Silver→Gold 的界線常很模糊。例一：銷售經理要自動 CSV 報表，Spark notebook 算完匯出——那個 CSV 是 Gold 嗎？例二：BI 分析師把 Silver 接進 semantic model，用 Power Query／DAX 聚合做 dashboard——semantic model 是 Gold 嗎？兩者都不住在 Gold schema 的實體表裡，卻做了 Gold 的事。有時實體表仍必要（減重複、可維護性、安全性），但要考慮團隊技能分布：分析師在 semantic model 裡最高效，就讓他在那裡做。

**四、結論四問**。成功長什麼樣？我們在解問題，還是把問題塞進預定解法？效率、可擴展、可維護、資料品質、治理的 best practice 有沒有跟上？架構是否對齊業務需求、技術限制與團隊能力？批判思考與取捨評估是工程師最重要的技能，不只資料領域。

### 取捨與地雷
- 分層的價值是邊界與 ownership，不是層數；層定義不清時，加層是加混亂。
- Ingestion 落地是便宜的保險：原始資料一旦進來，來源的限流與 downtime 就不再綁架你的除錯與重建——與筆記 04 的 outbox、筆記 02 的「先落地再處理」同構。
- Ephemeral vs materialize 是筆記 16 快取問題的資料版：算一次存起來（materialize）換讀取便宜，注入 CTE（ephemeral）換維護便宜；重用次數與運算成本決定。
- Gold 不必是表，但「不必」有條件：多消費者重複算同一邏輯、需要安全邊界、需要稽核時，實體表仍是對的。

### 面試或實務角度
這篇與筆記 07（先問問題不是先選工具）、筆記 12（假設先於抽象、未賺得的複雜度）完全同構，只是場景換成資料管線。面試被問 lakehouse 設計時，先講 idempotency、materialization 決策、消費者形狀，再講分層——順序本身就是 Senior 訊號。與筆記 27 接：ELT 讓原始資料先落地，ingestion layer 是這個哲學的工程化；dbt ephemeral 是 ELT 時代的 CTE（筆記 23）。

### 面試答題句型
「Medallion 是依精煉程度分層的 design pattern，不是架構；架構要回答的是重跑 idempotent 嗎、中間步驟 materialize 嗎、消費者在哪裡算。實務上常需要三層之外：ingestion 落地讓重建不必再打來源 API，intermediate 共用重運算、dbt ephemeral 避免表膨脹，data mart 承接部門客製而不污染共用 Gold。Gold 甚至不必是實體表，semantic model 或報表就能扮演——除非重複、安全或稽核要求它落地。先想問題，再選 pattern。」

### 付費狀態與可讀範圍
免費，已讀完整篇。分層圖以文字重繪收錄如上。
