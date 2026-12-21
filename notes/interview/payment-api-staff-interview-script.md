# 付款 API Staff 面試 — 5 分鐘口述稿

> 把你已完成的四篇深入彙整（分頁、Staff 系統設計、六角形架構、Transactional 靜默失效）串成一條可直接 rehearsal 的答題鏈。這不是新筆記彙整，而是把四篇的結論排成面試現場講得出來的順序。

## 一句話主線（開場先講這句）

「我會先定不變量，再畫交易邊界，最後談失敗怎麼收斂。邊界內用顯式結構避免靜默失效，邊界外用冪等、狀態機與對帳把 partial failure 收斂回權威狀態。」

這句話同時涵蓋：Staff 的 invariants、六角的邊界、Transactional 的失效模式。

## 90 秒精簡版（時間被壓縮時用）

「付款平台先定四個不變量：每筆邏輯付款有穩定身分、timeout 不產生第二筆扣款、已確認的操作反映在權威帳本、不確定結果保持可見直到對帳完成。呼叫供應商前先落 durable operation，重試共用同一把 idempotency key；資料庫交易只做資料庫工作，外部呼叫移出交易，用 PENDING → 交易外呼叫 → 回寫狀態三段式。狀態與事件用 transactional outbox 在同一交易寫入，consumer 以資料庫 unique constraint 冪等處理。架構上核心定義 PaymentPort、交易用 decorator 包在 inbound port 外層，核心不碰 Spring。讀路徑用 keyset/cursor 分頁並避免精確 total count；擴縮時先算下游 connection budget，再加 bounded concurrency 與 backpressure。」

## 5 分鐘完整版（照這個順序講）

### 1. 先定不變量，不要先選技術（Staff 筆記 02）
- 每筆邏輯付款有穩定身分（operation identity），重試不新建身分。
- Timeout 不得產生第二筆扣款。
- 已確認的財務操作必須反映在權威帳本。
- 不確定結果（UNKNOWN）在對帳完成前必須保持可見，不假裝成功或失敗。

### 2. 畫邊界：核心擁有介面，交易在邊界外層（六角筆記 03）
- 核心定義 `PaymentPort`，不是 `StripeClient`——廠商名出現在介面裡就是切錯了。
- 交易是技術細節：用 decorator 包在 inbound port 外層開啟，核心保持純 Java、無 `@Transactional`。
- Persistence model 與 domain model 分開；依賴規則用 ArchUnit 或獨立 module 守住。
- Stage 2（use case/command）與 Stage 3（aggregate）等痛點出現再加；event decoupling 值得先拿。

### 3. 邊界內：交易會怎麼靜默失效（Transactional 筆記 04）
講三個最有代表性的就夠，不要背八個：
- **Self-invocation 繞過 proxy**：同類別 `this.saveOrder()` 讓註解失效。解法是把邊界顯式化（跨 bean 呼叫或 TransactionTemplate），正好呼應第 2 步的 decorator。
- **Checked exception 預設 commit、吞例外照常 commit**：回滾規則要刻意設定（`rollbackFor`），失敗必須離開方法或明確 `setRollbackOnly()`。
- **交易內呼叫外部 API**：本機交易回滾不了支付閘道。改三段式：短交易建 PENDING 並 commit → 交易外呼叫（帶冪等鍵）→ 短交易回寫狀態。
- 補一句併發：原子性 ≠ 併發正確性，搶庫存/餘額要另外選悲觀鎖、原子條件更新或樂觀鎖 `@Version`。

### 4. 邊界外：partial failure 怎麼收斂（Staff 筆記 02）
- **供應商已扣款但回應遺失**：durable operation + 同一把 idempotency key 重試；timeout 進 UNKNOWN，由 reconciliation worker 用原始身分向供應商查詢，不新建扣款。供應商不支援冪等查詢時，誠實承認無法保證 exactly-once。
- **DB commit 成功但事件發布失敗**：transactional outbox——同一交易寫狀態與 outbox 事件，publisher 至少一次遞送，consumer 必須冪等（outbox 不保證 exactly-once）。
- **兩個 worker 處理同一事件**：去重由權威儲存強制，`UNIQUE(payment_id, entry_type)`，不用記憶體檢查或 Redis flag。
- **Replica 升主遺失近期付款**：依 RPO 取捨同步/非同步複寫，沒有 universally correct 的答案。
- **區域分割**：以付款身分做 ownership 路由；owner 不可用時，對金融操作暫時拒絕或延後比允許衝突執行更安全——這是必須明說的業務取捨。

### 4.5 多步流程：Saga 補償收斂（筆記 17 × 筆記 02）

第 4 段處理單一操作的模糊結果；當流程跨多個服務（訂單 → 扣款 → 扣庫存 → 出貨），部分成功是常態，收斂方式從「對帳」擴展成「補償鏈」：

- **每一步是本地交易＋一個補償動作**：扣款的補償是退款，扣庫存的補償是釋放庫存。任一步失敗，依反向順序執行已完成步驟的補償，把流程收斂回一致狀態——不用分散式交易把可用性綁死在最慢的參與者上。
- **補償不是回滾**：已寄出的信收不回來、已出貨的包裹不能「取消出貨」，只能走退貨流程。設計時要先標出 pivot point（不可逆點）：pivot 之前失敗走補償取消，pivot 之後失敗走後續的業務流程（退貨、退款審核），兩條路都要明說。
- **補償本身要冪等、也會失敗**：退款重試不能退兩次（同一把冪等鍵、同一套唯一約束）；補償失敗進重試佇列，仍失敗就進對帳與人工佇列——終點和第 4 段一樣：不確定結果保持可見，不假裝已收斂。
- **中間狀態要對使用者可見**：補償進行中的訂單顯示「退款處理中」，不是直接消失或假裝從未發生。這是第 1 段不變量（UNKNOWN 保持可見）在多步流程的版本。

一句話收束：「單步靠冪等＋outbox＋對帳，多步靠 Saga 補償＋對帳——收斂的終點都是權威狀態與可見的不確定性。」

### 5. 讀路徑與擴縮（分頁筆記 01 + Staff）
- 列表 API：先問 Access（要不要跳頁）與 Stability（資料會不會變），再選方法。即時變動的資訊流用 keyset 加主鍵 tiebreaker，對外包成不透明 cursor；避免精確 total count，改 hasNextPage 或近似計數；確認有與排序一致的複合索引。
- 擴縮保護：先算 connection budget（20 replicas × 30 = 600 條連線），用 bounded concurrency、admission control 與 backpressure，讓擴縮訊號反映下游飽和度。

## 面試官追問地雷（先準備好「不保證什麼」）

| 追問 | 不要這樣答 | 這樣答 |
|---|---|---|
| Outbox 保證 exactly-once 嗎？ | 「保證不重複」 | 「不保證。Outbox 保證狀態與事件同生共死，遞送是至少一次，所以 consumer 必須冪等。」 |
| 供應商不支援冪等鍵怎麼辦？ | 「用 Kafka/Redis 去重」 | 「無法保證不重複扣款。我會限制不安全重試、保存證據、走人工對帳，並把這點寫進供應商選型條件。」 |
| 為什麼不用分散式交易（XA）？ | 「效能不好」 | 「外部系統多半不支援，且會把可用性綁死在最慢的參與者上；用狀態機 + 補償換取可用性與可觀測性（補償細節見 4.5 段）。」 |
| `@Transactional` 加了為什麼還會出事？ | 背八個錯誤 | 「它只保護本機交易邊界。最常見是 self-invocation 繞過 proxy、checked exception 不回滾、交易內呼叫外部 API——我會把邊界顯式化並用整合測試驗證回滾真的發生。」 |
| Cache 怎麼加？（筆記 16） | 直接講 pattern 名 | 「先講一致性需求與失效策略，再選 pattern：Cache Aside 先寫 DB 後刪 cache、Request Coalescing 防擊穿、TTL jitter 防雪崩；計數類優先近似或封頂——這正是分頁 total count 的延伸。」 |
| Saga 是分散式交易的等價物嗎？ | 「是，只是比較慢」 | 「不是。分散式交易保證原子性，Saga 只保證最終收斂到一致狀態，中間狀態對外可見、補償不是回滾。換到的是可用性與解耦，付出的是中間狀態管理。」 |
| 補償動作失敗怎麼辦？ | 「再試一次就好」 | 「補償本身冪等、進重試佇列；仍失敗就進對帳與人工佇列，狀態保持可見。補償不是保證，是趨向一致的手段，終點是對帳。」 |
| 貨已經出去了才發現扣款失敗？ | 「取消出貨」 | 「出貨是 pivot point，過了就不能取消，只能走退貨＋退款的新流程。所以設計時先標 pivot，pivot 前的步驟要把失敗機率壓到最低。」 |
| Choreography 還是 orchestration？ | 直接選一個 | 「看步驟數與稽核需求：金流與要稽核的流程用 orchestration，補償順序要有一個地方說了算；短而無分支的用 choreography，避免多養一個協調者。」 |

## 今晚 10 分鐘 rehearsal 流程

1. 計時講一次 90 秒版，錄下來聽有沒有卡在名詞。
2. 計時講一次 5 分鐘版，每段只講一句結論 + 一個例子。
3. 隨機抽上表兩題追問，練習「先講不保證什麼，再講怎麼做」。
4. 卡住的地方標記下來——那就是下一篇深入彙整要補的洞。

## 對應筆記

- 筆記 01 分頁方法選擇、筆記 02 Staff 系統設計面試、筆記 03 六角形架構三階段、筆記 04 Transactional 靜默失效、筆記 16 7 種快取模式（預覽＋延伸版）、筆記 17 10 個後端設計模式（預覽＋延伸版，Saga 在此），皆在 Medium 深入彙整筆記庫。讀路徑（分頁 → 快取）與多步收斂（Saga）已補齊（2026-12-21）。
