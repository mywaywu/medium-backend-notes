# 筆記 30：一億列比 PostgreSQL、DuckDB、ClickHouse（2026-12-26 深入彙整）

原文：PostgreSQL vs DuckDB vs ClickHouse on the Same 100 Million Rows（Isaac Tonyloi，9 分鐘，2026-12-05）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@isaactonyloi-it/postgresql-vs-duckdb-vs-clickhouse-on-the-same-100-million-rows-da6ddc1be6c8
來源：2026-12-26 每日 digest 入選第 2 篇。腳本與原始量測：github.com/isaactony/postgres-duckdb-clickhouse-benchmark

### 一句話結論
要不要加分析資料庫，答案取決於表格大小相對記憶體、以及人期待多快拿到答案。約 1,000 萬列以下，PostgreSQL 調校後查詢 1–2.6 秒，多養一套系統只換來快一秒；表格大到塞不進記憶體後，欄式引擎不是最佳化，而是讓資料能互動查詢的前提。但不要取代 PostgreSQL：它當 system of record，報表表複製到 DuckDB／ClickHouse。

### 文章在解決什麼問題
多數問「要不要獨立分析資料庫」的團隊已經在跑 PostgreSQL，而答案取決於沒人在自己硬體上量過的數字。作者在同一台 4 核心、8 GB 記憶體伺服器上，把同一份 NYC 計程車資料以 100 萬、1,000 萬、1 億列載入 PostgreSQL 17、DuckDB 2.0、ClickHouse 26.11，跑同十個報表型查詢，腳本逐次比對答案一致性。方法：同 Parquet 來源、金額用 double 保證可比、每查詢前停引擎清 page cache 跑一次 cold、五次 warm 取中位數、一次只跑一個引擎、記憶體上限 4 GB。PostgreSQL 跑兩輪：預設（2 parallel workers、work_mem 16 MB、shared buffers 2 GB）與 tuned（4 workers、256 MB、加 expression statistics）。

### 重點拆解

**一、載入與儲存**。一億列載入：DuckDB 30 秒、ClickHouse 92 秒、PostgreSQL 近 11 分鐘（無 Parquet reader，DuckDB 串流轉 CSV 給 COPY 花 471 秒，建 PK＋BRIN＋VACUUM ANALYZE 再 3 分鐘；跳過索引可快，但需要查列或更新時就要 PK）。儲存 PostgreSQL 是欄式引擎的 7–9 倍（18 GB 中表 15.7 GB、索引 2.2 GB）：列式每列帶 header、金額未壓縮；欄式分欄壓縮長串相似值。在 8 GB 機器上這決定一切：一億列時 PostgreSQL 表塞不進記憶體，DuckDB／ClickHouse 舒服塞得下。

**二、十個分析查詢**（count、月營收、依付款方式、乘客數×年、月趨勢、最忙上車區×小時、exact median/p95、distinct 路線數、雙 join 行政區、7 日移動平均）。Tuned PostgreSQL 多數 20–31 秒；欄式引擎能完成的都在 4 秒內、多數 1 秒內；扣除近乎免讀資料的 count，較快者快 20–230 倍。PostgreSQL 唯一接近的是單月營收 1.2 秒——BRIN 索引跳過 2019 年 6 月外的所有 block。DuckDB 與 ClickHouse 單機接近，DuckDB 在 join 與付款方式查詢明顯領先，ClickHouse 領先處只差百分之幾秒。

**三、規模斜率才是故事**。100 萬列 tuned PostgreSQL 全查詢 1 秒內；1,000 萬列多數 1–2.6 秒（percentile 與 distinct 路線約 9.5 秒），內部 dashboard 可用。100 萬→1,000 萬：PostgreSQL 慢 6–8 倍、欄式慢 3.5–6.5 倍。1,000 萬→1 億：PostgreSQL 慢 13–20 倍、欄式慢 5–12 倍——第二步正是 PostgreSQL 表長到約兩倍記憶體、每次都要讀磁碟，warm 幾乎不比 cold 快。

**四、最有價值的調校：expression statistics**。月查詢在 1,000 萬列時 planner 估計 `date_trunc('month', pickup_at)` 有近 700 萬組（實際 15 個月），於是單程序 sort 全表、無 parallel workers，膨脹成本還觸發 JIT 昂貴最佳化。PostgreSQL 只對欄位存統計、不對 expression 存，除非你要求。四句修好（原文收錄）：
```sql
CREATE STATISTICS trips_month ON (date_trunc('month', pickup_at)::date) FROM trips;
CREATE STATISTICS trips_day   ON (pickup_at::date) FROM trips;
CREATE STATISTICS trips_hour  ON (extract(hour FROM pickup_at)::int) FROM trips;
CREATE STATISTICS trips_year  ON (extract(year FROM pickup_at)::int) FROM trips;
ANALYZE trips;
```
修好後 planner 估 15 組、選 parallel hash aggregate；ANALYZE 一億列也只要 2 秒。作者建議：在 PostgreSQL 跑依時間戳 expression 分組的報表查詢，先試 expression statistics，再碰伺服器設定。注意 tuned 的 workers 與記憶體不是免費的：distinct 路線一億列幾乎沒動、1,000 萬列反而從 6.4 變 9.3 秒。

**五、爆記憶體的那題**。依付款方式的 exact median/p95：最大組 7,200 萬列，exact percentile 需要組內每個值。ClickHouse 需要 4.16 GB 超過 4 GB 上限拒絕；DuckDB 已用 3.4 GB 再要 1 GB 失敗。PostgreSQL tuned 兩分鐘出頭完成，因為它能 sort to disk。近似函數通常夠用，但 ClickHouse `quantile` 每組固定抽樣 8,192 值，誤差不隨資料變大而縮小（1,000 萬列時差到 8.7%）；DuckDB 最慘是付款方式 5（1 億列中僅 34 列）p95 估 12.24、exact 是 5.35。近似通常夠近，代價是你只有算 exact 才知道哪組錯。

**六、PostgreSQL 贏的地方**。單列操作全勝。DuckDB 更新接近、insert 慢約 3 倍、lookup 33 ms（trip id 無索引）。ClickHouse 更新 3.6 秒——無交易式 UPDATE，改列是 `ALTER TABLE ... UPDATE` mutation 重寫受影響資料；lookup 慢因為表依上車時間排序、id 無索引，每次讀完整個 id 欄。ClickHouse 預期資料大批到達、很少變更，與應用資料庫整天做的事相反。記憶體：DuckDB 完成查詢全程 <720 MB，ClickHouse 200–320 MB；PostgreSQL 數字含自身 cache（index scan 填 shared buffers 約 2 GB，seq scan 走 ring buffer 約 300 MB）。

### 取捨與地雷
- 測試邊界作者明說：單機單 client、未測並發/持續 ingestion/多節點（ClickHouse 的強項）、4 GB 上限是自選、DuckDB OOM 建議（少 threads、關 insertion-order preservation）未試、pg_duckdb／Citus columnar 未測、全套只跑一次。
- 決策變數是「表 vs 記憶體」不是列數本身；換硬體數字就換，方法可重跑（repo 附腳本）。
- 近似 percentile 的誤差在小組最危險，且不可見——報表用近似前先知道哪組小。
- 調校有反效果案例（distinct 路線變慢）：量測再宣稱，與筆記 25 同一紀律。

### 面試或實務角度
這篇是筆記 27（DuckDB 規模判斷、欄式格式）與筆記 24（compute/storage 分離）的實測版：欄式贏在只讀需要的欄＋壓縮塞進記憶體，PostgreSQL 贏在交易與 sort-to-disk 的韌性。面試談「要不要加分析資料庫」時，講得出門檻（表塞不進記憶體）、架構（PostgreSQL 當 record、報表表複製出去）、以及 expression statistics 這個便宜的第一招，是完整答案。與筆記 11 接：PostgreSQL 不是不能做分析，是連線與記憶體預算先爆。

### 面試答題句型
「要不要加分析資料庫看兩個數字：表相對記憶體多大、人期待多快。實測一億列：欄式引擎分析查詢快 20–230 倍、儲存約七分之一，因為只讀需要的欄且壓縮後塞得進記憶體；但 PostgreSQL 單列操作全勝，也是唯一能在記憶體上限內算完 exact percentile 的，靠 sort to disk。約一千萬列以下不必多養一套，調校加 expression statistics 就夠；超過記憶體後把報表表複製到 DuckDB 或 ClickHouse，PostgreSQL 繼續當 system of record。」

### 付費狀態與可讀範圍
免費，已讀完整篇。Expression statistics 範例收錄如上；圖表數字以內文敘述為準。
