# 筆記 02：Staff 系統設計面試（2026-12-16 深入彙整）

原文：Staff Engineer System Design Interview Prep: The Questions That Cost Candidates Offers（ProdRescue，12 分鐘）
付費狀態：免費，已讀完整篇（後半段多為作者的付費教材目錄，核心內容在前半段）。
連結：https://medium.com/@prodrescue_saas/staff-engineer-system-design-interview-prep-the-questions-that-cost-candidates-offers-8e05a52501a4

### 一句話結論
Staff 面試考的不是架構圖，而是 partial failure：兩個系統對「操作是否成功」意見不一致時，你能不能逐步講清 commit、網路呼叫與重試的順序，並用冪等、對帳與權威狀態把系統收斂回正確。

### 題目與先行原則
題目：每秒 5 萬筆、多區域、多家付款供應商、維護權威財務帳本的付款平台。選基礎設施前先定 business invariants：每筆邏輯付款有穩定身分、timeout 不得產生第二筆扣款、已確認的財務操作必須反映在權威帳本、不確定結果在對帳完成前必須保持可見。

### 六個失敗情境與解法
1. **供應商已扣款但回應遺失**：先建立 durable payment operation 再呼叫供應商，重試共用同一把 idempotency key；timeout 進入 UNKNOWN 狀態，由 reconciliation worker 用原始 operation identity 向供應商查詢確認，不新建扣款。若供應商不支援冪等鍵或查詢，誠實承認無法保證 exactly-once，改以限制不安全重試、保存證據與人工對帳流程處理——這比宣稱 Kafka 或 Redis 能消除重複更顯成熟。
2. **資料庫 commit 成功但 Kafka 發布失敗**：資料庫交易與訊息發布不是原子操作；用 transactional outbox 在同一交易寫入付款狀態與 outbox 事件，再由 publisher 遞送。Publisher 可能重複發布，所以 consumer 必須冪等——outbox 不保證 exactly-once 遞送。
3. **兩個 worker 處理同一事件**：先檢查再寫入在併發下會雙雙通過；去重必須由權威狀態儲存強制，用資料庫 unique constraint（如 UNIQUE(payment_id, entry_type)），記憶體檢查或 Redis flag 都不夠。
4. **Replica 升主後近期付款消失**：非同步複寫不保證已回覆的 commit 已抵達 standby；要區分本地耐久與複寫耐久，依業務 RPO 決定是否用同步複寫，並說明同步 standby 失效時的可用性取捨與不確定付款的對帳程序。沒有 universally correct 的複寫模式。
5. **區域分割造成衝突狀態**：兩個區域同時處理同一筆付款可能重複扣款；設計權威 ownership（依付款身分路由到單一區域或用協調機制阻止獨立執行），並講清 owner 區域不可用時怎麼辦——對某些金融操作，暫時拒絕或延後比允許衝突執行更安全，這是必須明說的業務取捨。
6. **水平擴縮壓垮資料庫**：每個 replica 開 30 條連線、擴到 20 個就是 600 條，連線過多放大鎖競爭與排程負擔。要算下游 connection budget、用 bounded concurrency、讓擴縮訊號反映下游飽和度，並談 admission control 與 backpressure。

### Staff 與 Senior 的差別
Senior 能設計服務、講清交易邊界與失敗情境；Staff 要跨服務與組織邊界負責：定義權威財務狀態、協調團隊間的事件合約、建立營運復原程序、規劃無停機遷移（分階段 schema 變更、新舊 consumer 相容、切換期對帳、明確 rollback 條件），並用 failure injection、負載測試與營運指標驗證設計。作者的總結：差別在於「畫出一個系統」與「為它的行為負責」。

### 面試答題要點
- 不要用模糊的 eventual consistency 或 exactly-once 承諾帶過；逐步走 commit、呼叫與重試的順序。
- 每個解法都要講清它「不保證」什麼：outbox 不保證 exactly-once、非同步複寫不保證零遺失、供應商無冪等支援時無法保證不重複扣款。
- 準備清單（作者 FAQ）：一致性模型、交易隔離、冪等、訊息保證、資料庫複寫、容量規劃、技術領導。
- 經驗豐富者落選的常見原因：面試官引入 partial failure 或衝突需求時，無法在時間壓力下清楚說明架構決策。

### 面試答題句型
「我會先定不變量：每筆付款有穩定身分、timeout 不產生第二筆扣款、不確定結果保持可見直到對帳完成。呼叫供應商前先落 durable operation 並用同一把 idempotency key 重試；狀態與事件用 outbox 在同一交易寫入，consumer 以資料庫 unique constraint 冪等處理；複寫模式依 RPO 取捨，區域層級以 ownership 避免雙寫衝突，擴縮時先算下游連線預算並加 backpressure。」

