# 筆記 24：Databricks Lakebase 新資料庫（2026-12-24 深入彙整）

原文：Databricks introduced a new database that could change everything (?)（Vu Trinh，16 分鐘，2026-09-05）
付費狀態：會員限定，作者提供免費連結（Substack），已讀完整篇。
連結：https://medium.com/@vutrinh274/databricks-introduced-a-new-database-that-could-change-everything-99e24709846f
來源：2026-12-24 每日 digest 入選第 4 篇。

### 一句話結論
Lakebase 不是又一個 compute/storage 分離的 OLTP：它把 WAL 從復原工具翻轉為資料庫本身——歷史完整保留在 object storage 的不可變檔案裡，於是 branch 資料庫只是寫下 timeline ID＋分岔 LSN 的指標操作，像 Git branch 一樣輕。真正的目標客群是 AI agent：同時 branch 20 個資料庫跑實驗，資料庫建立不再是瓶頸。

### 文章在解決什麼問題
Databricks 2025 年 5 月收購 serverless Postgres 公司 Neon，數月後推出 Lakebase。作者原以為只是解耦 compute/storage，讀了 Databricks 部落格後發現野心更大。本文先複習 PostgreSQL 的 page 與 WAL，再講動機、設計決策、架構、讀寫路徑、branching 與 LTAP（OLTP＋OLAP 統一）。

### 前置概念：Page 與 WAL
OLTP 處理小量頻繁讀寫，目標高並發、高寫吞吐，資料以 row 格式存在 page 裡。Page 是資料庫軟體管理的 I/O 單位（不同於磁碟 page）：讀一列要把整頁讀進記憶體，寫也整頁寫回；列的地址是〈Page ID, 頁內位置〉，B+ tree 索引定位頁面。記憶體易失，靠 WAL 保證耐久：append-only 日誌先落盤，修改頁才准寫回；PostgreSQL 預設 WAL 落盤即 ack commit，不等頁面寫回（append 比散寫便宜）。記住 page 與 WAL，是理解 Lakebase 的鑰匙。

### 重點拆解

**一、三個動機**。
1. **耦合不合時宜**：PostgreSQL／MySQL 設計於網路慢、買伺服器時代；加 storage 要加 compute、加 compute 要加 storage，尖峰加的節點因存資料不能關，沒彈性、不合 pay-as-you-go。Aurora／AlloyDB 分離了，但資料存專有格式、只有自家引擎能讀＝廠商鎖定。
2. **資料庫跟不上開發流程**：程式碼 branch 是 metadata 指標操作；資料庫 branch 要開新 instance、搬完整資料，又慢又貴。
3. **Agent 需要大量短命 sandbox**：agent 建應用不是線性路徑，是試 schema、跑 migration、壞了換方法；每次嘗試要自己的隔離資料庫，平行比較更多。開資料庫不便宜不快，迭代一多就成瓶頸。

目標：compute/storage 分離、開放格式、可 branch。

**二、決策一：object storage 做儲存層＋本地快取**。Object storage 耐久可用但延遲不夠 OLTP。無狀態 compute 節點跑 managed PostgreSQL，本地 SSD 快取；通常不碰 object storage，cache miss 時專門元件抓資料、快取、供應，後續請求受益。分離後 compute 獨立擴縮（不用 rebalance 資料）：依即時負載小步調整 CPU／記憶體，閒置縮到零，請求來時靠預熱池一秒內拉起。

**三、決策二：WAL 是一等公民——翻轉**。WAL 記錄不只交易，還記涉及的頁（blkref）與時間序（LSN，單調遞增）；有完整 WAL 就有完整變更時間線。傳統 Postgres：資料檔是本體、就地修改，WAL 只保護、落盤後可丟，無歷史。Lakebase 翻轉：**WAL 就是資料庫，資料檔是 WAL 物化的結果**；變更存不可變檔案（契合 object storage），分兩種：
```
Delta layer：某 key 範圍（頁切片，如 blocks 1,000–2,000）
             在某段 LSN 內的原始 WAL 記錄；沒變的 key 不在裡面
Image layer：完整快照，該 key 範圍每頁凍結在某個 LSN
兩者都不就地修改；compaction 在背景把 delta 重放到舊 image
產生新 image（像 CDC：base 表＋changes 表 merge 出新 base）
```
沒有單一檔案持有「目前狀態」：同一 key 範圍可多個 image 並存於不同 LSN；重建狀態＝每段挑對 image＋重放其上 delta。歷史因此完整保留。

**四、架構與讀寫路徑**。
```
Compute 節點（跑 PostgreSQL：解析、規劃、執行、索引；RAM/SSD 只做快取）
   │ 寫 WAL                    ▲ GetPage@LSN
   ▼                           │
Safekeepers（SK）：吸收 WAL、彼此複寫，quorum 落盤才 ack；
   之後非同步上傳 object storage（不擋使用者延遲）
Pageserver（PS）：串流 WAL 物化成頁，LSM 式結構
   （記憶體 buffer→flush 成 delta layer→compaction 成 image layer）
Object storage：所有 WAL 與不可變檔案，single source of truth
```
寫路徑：記憶體套用變更→WAL 送 SK（不落本地盤）→quorum 落盤即 commit ack→某個 SK 上傳 object storage→PS 非同步物化頁面上傳，使用者不等物化。讀路徑：先查 compute 本地快取（shared buffers→NVMe，多數讀不出節點）→miss 發 `GetPage@LSN`→PS 以專用索引在百萬 layer 檔中定位→取該 LSN 前最近 image＋重放 delta 重建頁→回傳並快取。

**五、Branching＝指標操作**。Branch 不是複製資料，是參照：寫下新 timeline ID＋從父歷史哪個 LSN 分岔。Timeline 是 branch 的 layer 檔鏈；根資料庫是初始 timeline（如 Git main），branch 初始只是指向父 timeline＋分岔 LSN 的指標，不搬任何頁；之後寫入形成自己的 delta/image 歷史。Branch、rollback、recovery 都是秒級指標操作：程式碼 branch 1 秒，資料庫 branch 再加約 5 秒。Agent 可同時 branch 20 個跑實驗，不用的自動縮 compute 省成本。

**六、開放格式與 LTAP**。資料已在 object storage，OLTP→OLAP 不必匯出：wal2delta 邏輯解碼擴充把 WAL 串流直接寫成 Delta Lake 表（SCD Type 2），Lakehouse 直接消費或壓成快照。反向：Spark streaming DataFrame 讀 Delta 變更餵回 PostgreSQL（個人化推薦、reverse ETL）。這是 Databricks LTAP 的地基：OLAP 與 OLTP 共用一份資料。

### 取捨與地雷
- 延遲靠快取撐：object storage 本身不滿足 OLTP 延遲，熱資料在 compute 本地 SSD；冷讀、cache miss、branch 剛拉起的第一批請求要付 GetPage@LSN＋重放成本。工作負載若隨機讀大資料集，快取命中率決定成敗。
- 寫 ack 的耐久邊界在 SK quorum：ack 後 object storage 上傳是非同步的；SK quorum 同時全滅的窗口是設計要回答的問題（文章未展開）。
- 歷史保留不是免費：delta/image layer 累積、compaction 背景成本、百萬 layer 檔的索引——儲存便宜但治理（保留多久、branch 清理）變成新問題。
- 開放格式對抗鎖定，但 compute 仍是 Databricks managed：資料可攜帶、引擎可換，營運面仍綁平台。評估時分清資料鎖定與營運鎖定。
- 作者聲明非贊助、基於個人研究；效能數字（縮到零、一秒拉起、branch 五秒）是廠商宣稱，未經獨立驗證。

### 面試或實務角度
這篇是系統設計的現代範例：把「日誌即真相、狀態是物化」推到資料庫層——與筆記 02 的 outbox／事件合約、筆記 17 的 Outbox 模式同構（先寫日誌、再物化）。Branching 是 copy-on-write 的極致：共享不可變歷史、只寫差異。面試談「如何讓 agent 安全試 migration」或「OLTP/OLAP 統一」時，Lakebase 是具體答案：sandbox 用 branch、同步用 WAL 解碼而非 ETL 匯出。與筆記 20／21 接：agent 時代基礎設施的形狀，是為大量短命實驗設計的。

### 面試答題句型
「傳統資料庫資料檔是本體、WAL 只是保險，歷史落盤就丟；Lakebase 翻轉它——WAL 是資料庫，頁面是物化結果，變更存 object storage 的不可變 delta/image layer。於是 branch 只是 timeline 指標加分岔 LSN，秒級完成，agent 能平行開二十個 sandbox 試 migration。讀靠 compute 本地快取撐延遲，寫靠 Safekeeper quorum 落盤 ack、非同步物化。代價是冷讀成本與 layer 治理，換來的是開放格式與 OLTP/OLAP 共用一份資料。」

### 付費狀態與可讀範圍
會員限定，作者提供免費連結（Substack 全文），已讀完整篇。架構圖以文字重繪收錄如上。
