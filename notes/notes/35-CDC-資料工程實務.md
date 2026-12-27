# 筆記 35：CDC 資料工程實務（2026-12-27 深入彙整）

原文：Change Data Capture (CDC) for Data Engineers（Vu Trinh，10 分鐘，2026-10-01）
付費狀態：會員限定，作者提供免費連結（Substack 全文），已讀完整篇。
連結：https://medium.com/@vutrinh274/change-data-capture-cdc-for-data-engineers-973c91d6df4b
來源：2026-12-27 每日 digest 入選第 2 篇。文中有贊助內容（Coupler.io），彙整未收錄。

### 一句話結論
CDC 本質是「某處變了，另一處要知道」——資料庫 replica 讀 WAL／binlog 其實就是同一件事，只是沒叫這個名字。三種擷取方式中 log-based 影響最小、延遲最低、是目前主流；代價是 offset 管理、bootstrap、schema 演進、權限與 lakehouse 小檔案這些營運難題。

### 文章在解決什麼問題
分析需求從 snapshot dump 演進：資料量大 dump 越慢、dump 與主業務搶資源、使用者要更低延遲。CDC 把資料庫複寫的機制搬到 OLTP→OLAP：不是 PostgreSQL-to-PostgreSQL，而是 PostgreSQL-to-你選的分析系統。作者先講動機、再比較三種實作、最後講 log-based 的挑戰。

### 重點拆解

**三種擷取方式**
1. **Query-based**：定期查 `updated_timestamp > checkpoint`。最容易實作，但抓不到刪除（刪掉的列不會出現在結果）、頻繁掃描壓來源、延遲取決於輪詢間隔。
2. **Trigger-based**：INSERT／UPDATE／DELETE trigger 把變更寫進 shadow table，CDC 程序定期讀。刪除抓得到，但每筆交易多一次寫入、延遲仍在、trigger 多了難管理。
3. **Log-based**：直接讀 transaction log（MySQL binlog／PostgreSQL WAL）——資料庫本來就先寫 log 再套用到資料檔，log 是所有修改的 ultimate source of truth。優勢：影響最小（讀 log 不跑 query）、完整、低延遲串流。代價：要開 logical replication、給權限、備吸收串流的基礎設施（Kafka／Flink）。

**典型 log-based 管線**
來源交易 commit → 寫 transaction log → log reader 監控 → publisher 發布到訊息系統（實務用 Debezium 類 connector，很少自己寫）→ Kafka 吸收串流（解耦發布與消費速率，消費者可只取最近一小時）→ 下游消費者依需求處理。

**挑戰（營運面）**
- **元件多**：log reader／publisher、訊息系統、串流處理（可選）、消費者——每個都要設定、擴展、監控，遠比定期 export 複雜。
- **權限**：log reader 需要讀 change log 的權限，缺權限是常見的入門頭痛。
- **Offset 管理**：管線失敗後從 log 哪個位置重啟？connector 會處理，但你必須懂——offset 有缺口會漏資料、重消費已處理 offset 會重複。
- **Bootstrap**：變更要套用到 base state 才有意義。目的地必須與 CDC 開始時來源狀態一致：要嘛從頭串流，要嘛先 dump 一次 snapshot 載入再接 CDC（常見做法）。
- **Schema 演進**：加欄位、改名、改型別，管線抓得到事件，但怎麼套用到目的地 100% 是你的決定——ETL 與 CDC 共同的經典問題。
- **Merge 頻率**：變更併入 base state 的間隔決定延遲與運算成本的取捨，理論上永遠重複。
- **Lakehouse 串流寫入**：Iceberg／Delta 原為 batch 設計，每次寫入要建 metadata（Delta 一份 transaction log、Iceberg 三件 metadata）再 commit，每件都是 object storage 請求；小量頻繁寫入讓 overhead 累積，還產生大量小檔案拖慢讀取。解法是寫入前 batching（加延遲）或背景 compaction（吃資源、要監控、與讀寫競爭）。用 BigQuery／Snowflake 則廠商代管，不必煩惱這些。

**結論**：log-based CDC 與傳統 ETL 是不同範式——處理的是串流不是批次，而串流一向很難。

```
三種擷取方式（原文結構重繪）
query-based    查 updated_timestamp   抓不到刪除、壓來源
trigger-based  trigger 寫 shadow 表   多一次寫入、延遲仍在
log-based      讀 WAL／binlog         影響最小、低延遲、營運最複雜
管線：來源 → log → connector → Kafka → 消費者
難題：offset／bootstrap／schema／merge 頻率／小檔案
```

### 取捨與地雷
- Vu Trinh 第三篇（筆記 24 Lakebase、27 資料工程 9 技術之後）：24 講 WAL 翻轉為資料庫本身，本篇講 WAL 作為變更來源——同一條 log，兩個用途。
- Offset 缺口漏資料、重消費重複——與筆記 31 Lambda 的去重、筆記 33 outbox 的 at-least-once 同構：串流系統的正確性永遠落在 offset 與冪等。
- Bootstrap 的 snapshot＋接續串流，就是筆記 31 Kappa 重播與筆記 28 ingestion 落地的同類問題：base state 與 delta 的接縫最容易出錯。
- Lakehouse 小檔案與 compaction 成本，是筆記 27「成本搬家不消失」與筆記 32「Lakehouse 消除取捨要打折」的具體證據。

### 面試或實務角度
面試被問即時資料整合，先講三種擷取的取捨（刪除、來源負載、延遲），再講 log-based 的營運難題——offset、bootstrap、schema 演進、merge 頻率。只講 Debezium＋Kafka 架構圖不講這些，是背名詞；講得出接縫在哪，才是做過。

### 面試答題句型
「CDC 是把資料庫複寫機制搬到分析系統：某處變了，另一處要知道。擷取方式三種——query-based 抓不到刪除又壓來源、trigger-based 每筆多一次寫入、log-based 讀 WAL 影響最小延遲最低，是主流。管線是 connector 讀 log、Kafka 解耦、下游消費。難的不是架構圖，是營運：offset 缺口漏資料、重消費要冪等、bootstrap 的 snapshot 與串流接縫、schema 演進怎麼套用到目的地、merge 頻率的延遲成本取捨，進 lakehouse 還要處理小檔案與 compaction。串流一向比批次難，這些就是難的地方。」

### 付費狀態與可讀範圍
會員限定，作者提供免費連結（Substack 全文），已讀完整篇。結構表以文字重繪收錄如上。
