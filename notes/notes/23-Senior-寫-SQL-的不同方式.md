# 筆記 23：Senior 寫 SQL 的不同方式（2026-12-24 深入彙整）

原文：Why Senior Data Engineers Write SQL Differently（Fazalul Haque，9 分鐘，2026-07-23，Towards Data Engineering）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@vfazal/why-senior-data-engineers-write-sql-differently-9547a76ac3bf
來源：2026-12-24 每日 digest 入選第 1 篇。

### 一句話結論
兩份 SQL 都答對，一份一次 review 通過、一份被問三次「這在做什麼」——差別不在正確性，在別人能不能讀、能不能改。好 SQL 不最小化行數，最小化讀者腦中要同時記住的資訊量。Junior 優化「讓查詢跑起來」，Senior 優化「讓下一次修改容易」。

### 文章在解決什麼問題
用一個貫穿範例（PostgreSQL 電商 schema：`customers`、`orders`、`order_items`、`products`；業務問題：找過去 90 天消費超過 500 美元、排除退款的重複顧客）把「能跑的 SQL」重構為「可維護的 SQL」，並拆解背後的習慣。

### 重點拆解

**一、能跑 vs 可維護**。原版三層巢狀（`IN` 裡包 `HAVING` 裡包相關子查詢）加 `SELECT *`，結果正確，但三件事遲早出錯：`customers` 加欄位，`SELECT *` 靜默多拉資料；90 天／500 美元門檻沒註解，沒人知道為什麼；某顧客莫名缺席，只能在腦中執行整串巢狀查詢除錯。可維護 SQL 假設 schema 會演進、業務規則會變、隊友會輪替、production 會出事。

**二、把 SQL 寫成一連串轉換（CTE 分段）**。Optimizer 能把不同寫法攤平、重排成相近執行計畫；效能相當時，選人好讀的版本。重構後每段 CTE 只答一個問題：
```sql
-- Repeat customer definition: more than one qualifying order
-- in the trailing 90 days, excluding refunds.
WITH recent_orders AS (          -- 哪些訂單合格
    SELECT order_id, customer_id, order_date
    FROM orders
    WHERE order_date >= CURRENT_DATE - INTERVAL '90 days'
      AND status != 'refunded'
),
order_totals AS (                -- 每筆訂單值多少
    SELECT ro.order_id, ro.customer_id,
           SUM(oi.quantity * oi.unit_price) AS order_total
    FROM recent_orders ro
    JOIN order_items oi ON oi.order_id = ro.order_id
    GROUP BY ro.order_id, ro.customer_id
),
customer_summary AS (            -- 每位顧客彙總
    SELECT customer_id, COUNT(*) AS order_count,
           SUM(order_total) AS total_spend
    FROM order_totals
    GROUP BY customer_id
),
high_value_repeat_customers AS ( -- 套業務門檻
    SELECT customer_id, order_count, total_spend
    FROM customer_summary
    WHERE order_count > 1 AND total_spend > 500
)
SELECT c.email, hvrc.order_count, hvrc.total_spend
FROM high_value_repeat_customers hvrc
JOIN customers c ON c.customer_id = hvrc.customer_id
ORDER BY hvrc.total_spend DESC;
```
三個關鍵：CTE 名稱描述產出而非技術形狀（`recent_orders` vs `cte1`／`temp_data`）；階段順序鏡像人腦推理與除錯順序（先篩訂單→算金額→彙總→套門檻）；每段是可獨立檢查的 checkpoint——顧客缺席時逐段 `SELECT * FROM recent_orders WHERE customer_id = 1042` 查下去，不用腦中執行全查詢。

**三、只選需要的欄位**。`SELECT *` 的合約不明確：來源表加了 `marketing_preferences` 或 `gdpr_deletion_requested` 欄位，下游 dashboard 與匯出就靜默外洩，沒人決定過這件事。明確欄位清單多三行，換來：合約寫在查詢裡（reviewer 不必查表定義）、未來加欄位不影響、columnar 倉儲（Snowflake／BigQuery／Redshift／Databricks）只讀需要的欄位，省 I/O 與成本。

**四、交付前驗證結果**。跑得過 ≠ 正確。檢查清單：
- 列數合理嗎？（顧客總數 40,000，查出 38,000 位「高價值重複顧客」，門檻邏輯幾乎肯定錯了）
- JOIN 有沒有意外乘列（fan-out 重複計）？
- 下游依賴欄位（如 `email`）有沒有意外 NULL？
- 彙總與可信來源對得上嗎？（財務說 90 天營收約 120 萬，`total_spend` 加總 400 萬＝某處 join 重複計）
- 明顯 edge cases 測過嗎？

**五、讓意圖明顯**。格式一致（關鍵字大小寫、join 與條件縮排、CTE 視覺分段）不讓 SQL 跑更快，讓人理解更快——那是每次 review 真正在付的成本。註解只寫「為什麼」：解釋 `GROUP BY` 在做什麼是噪音（SQL 已說了），解釋為什麼篩 90 天、為什麼排除退款是訊號（業務決策，程式碼表達不了）。CTE 命名已免費做掉大半解釋，註解補命名載不動的部分。

**六、把假設寫明**。每個業務查詢都藏著結果集看不見的決策：為什麼 90 天不是 60、為什麼退款不計消費、為什麼「重複」是 >1 筆。Senior 把假設編碼進查詢（開頭註解區塊、CTE 名稱本身），沉默則逼下一個人猜或去找原作者。查詢被複製到新 dashboard 時，假設會跟著被複製——寫明是確保複製正確的唯一方法。

**結尾**：這些技巧都不進階。SQL 被讀的次數遠多於被寫的次數，先優化讀者，可維護性自然跟上。

### 取捨與地雷
- CTE 分段的效能前提是 optimizer 能攤平：多數現代 DB 可以，但舊版 PostgreSQL（12 以前）CTE 是 optimization fence、會 materialize；熱路徑查詢重構後要看執行計畫，不要假設等價。
- 明確欄位清單是合約：下游依賴的形狀寫死在查詢裡，schema 演進時改查詢而非被靜默改變——與筆記 14 的 API 合約、筆記 19 的 allowlist 同構（預設站在明確那邊）。
- 驗證清單的本質是對帳：列數、NULL、彙總對可信來源——與筆記 02 的 reconciliation、筆記 06 的 NOT EXISTS 孤兒列檢查同族。查詢正確性不能靠「沒報錯」。
- 註解寫為什麼不寫做什麼：與筆記 20 的 ADR 同理——決策理由沒寫下來，後人（或 agent）會用局部最佳推翻它。

### 面試或實務角度
這篇是筆記 06（7 種 SQL 模式＝形狀辨識）的維護層對照：筆記 06 講怎麼解，筆記 23 講怎麼寫到別人能改。面試寫 SQL 時，邊寫邊命名 CTE、寫明假設、交付前口頭驗證列數與彙總，是 Senior 訊號（接筆記 12／13 的第二層：變更時才量測品質）。實務上直接套用到報表與資料管線的 code review 清單。

### 面試答題句型
「我寫 SQL 先假設它會被改：用命名清楚的 CTE 把查詢拆成一連串轉換，每段只答一個問題、能單獨檢查；只選需要的欄位，讓合約寫在查詢裡，schema 加欄位不會靜默外洩；業務假設——為什麼 90 天、為什麼排除退款——寫在開頭註解；交付前驗證列數、NULL 與彙總是否對得上可信來源。好 SQL 不最小化行數，最小化讀者腦中要記的資訊。」

### 付費狀態與可讀範圍
免費全文，已讀完整篇。程式碼範例為原文貫穿範例的重構版加中文註解。
