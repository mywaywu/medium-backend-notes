# 筆記 08：Spring Boot 擴展到百萬 RPS（2026-12-20 深入彙整）

原文：How to Scale Spring Boot to 1 Million Requests Per Second（Gaddam Nisha，18 分鐘）
付費狀態：會員限定，作者提供免費連結；已用免費連結讀完整篇（含 3 張內文圖表）。
連結：https://medium.com/@gaddamnisha52/how-to-scale-spring-boot-to-1-million-requests-per-second-c8daab37f47e
免費連結：（作者曾公開分享閱讀連結，連結未收錄於公開版）

### 一句話結論
Spring Boot 本身通常不是先撐不住的那一層——先耗盡的是 DB 連線、執行緒、記憶體與下游容量。擴展是架構決策的累積：先算流量與連線預算、減少不必要的 DB 與網路工作、水平擴展、保護系統不被慢依賴拖垮，最後用監控與負載測試證明容量；「能跑多少 RPS」沒有通用答案，必須量測自己的應用。

### 文章在解決什麼問題
低流量時 Controller → Service → Database 一切正常，流量一上來就連線佔滿、回應變慢、執行緒乾等、GC 壓力。作者以電商應用貫穿 16 節，從流量估算一路到最終架構圖，結尾強調：討論擴展時人們過度聚焦框架與工具（換 WebFlux？上微服務？），真正的問題常是一條低效 SQL、一次不必要的網路呼叫或一個設定不良的連線池。

### 擴展步驟（16 節重點）

1. **先算清流量**：100 萬日活 × 每人 20 次請求 ＝ 平均約 231 RPS；但閃購時 100 萬人每 10 秒 1 次 ＝ 100,000 RPS。Little's Law 估併發：100,000 × 0.15s ＝ 15,000 個在途請求。先分清 throughput、concurrency、latency、peak，避免過度或不足設計。
2. **水平擴展**：單機升級有上限且單點故障；改多實例＋負載平衡。單實例持續 2,000 RPS 以 1,500 規劃，100,000 ÷ 1,500 ＝ 67 台，先佈 70 台再依測試調整。
3. **無狀態**：session 存單機記憶體讓其他實例不認得使用者；用 STATELESS ＋ JWT／OAuth2，或 Spring Session ＋ Redis，讓實例可隨意增減重啟。
4. **DB 通常比 Java 先成瓶頸，先優化查詢**：複合索引（如 (customer_id, created_at DESC)）＋ EXPLAIN ANALYZE；點名 N+1、不必要 join、無分頁抓大量資料、抓多餘欄位、長交易、鎖競爭、昂貴 count query。優化一條熱查詢勝過多加一台 server。
5. **Redis 快取減少 DB 流量**：@Cacheable ＋ TTL 10 分鐘。計算：100,000 RPS 中 90,000 可快取、95% hit 後只有 14,500 條路徑打 DB。警告失效、stampede、jitter、hot key；庫存不可盲信過期快取。
6. **HikariCP 不要盲目放大**：範例 pool 10、min-idle 5、timeout 2000ms。乘算：70 台 × 10 ＝ 700 條，改 50 變 3,500 條。估算 DB 吞吐 ≈ 連線數 ÷ 平均持有時間（10 條 × 20ms ＝ 500 ops/sec）。等連線時先查等待原因，pool 大小依 DB 容量、交易時間、副本數與負載測試決定。
7. **執行緒模型與 Virtual Threads**：Java 21 ＋ Boot 3.2+ 啟用 virtual threads 降低 I/O 等待的併發成本，但不會讓 DB 變快——10 條連線開 100,000 個 virtual threads 也沒有 100,000 份 DB 容量。CPU-bound 仍受核心數限制；WebFlux 需端到端 non-blocking 才有意義。
8. **Kafka 非同步化非關鍵工作**：下單同步做付款、email、SMS、analytics，任一步慢就拖住 API；改發 OrderCreatedEvent 由 consumer 獨立處理。雙寫問題用 Transactional Outbox（同一交易存訂單＋outbox event，publisher／CDC 送 Kafka），consumer 須冪等。非同步只是改變工作發生的時間與地點，不會消除工作。
9. **Rate Limiting、Circuit Breaker、Bulkhead**：適時拒絕才能保可用性。Resilience4j 範例：window 100、min calls 50、failure 50%、open 10s、half-open 5 次；限流範例每使用者每分鐘 100 次、登入 10 次，超限回 429；Bulkhead 隔離付款與報表資源。重試要節制，金融操作重試須考慮冪等。
10. **獨立擴展 DB 層**：read replicas 分散讀取（注意 replication lag 與 read-after-write）；sharding 由已證明的容量問題驅動，不要只因註冊使用者多就上。儲存依存取方式分工（PG／MySQL 交易、Redis 熱資料、ES 搜尋、object storage 檔案）。
11. **Kubernetes HPA**：範例 min 5、max 100、CPU 65%。警告：執行緒等 DB 時 CPU 不高、延遲卻很高——可依 RPS、併發、queue depth、Kafka lag 擴縮；可預期尖峰應 pre-scale 並連同依賴一起準備，跨 AZ、readiness probes、預留容量。
12. **CDN**：靜態資源與可快取的公開 API 回應由 edge 供應，是最便宜的擴展之一；私有／個人化回應不可誤快取。
13. **監控一切**：Actuator＋Micrometer＋Prometheus＋Grafana＋OpenTelemetry；關鍵指標含 throughput、p50／p95／p99、錯誤率、HikariCP waiting threads、DB query latency、Redis hit ratio、Kafka lag、GC pauses。平均延遲會騙人：100,000 RPS 下 1% 慢請求就是每秒 1,000 個，tail latency 才是真相。
14. **JVM／GC 先量測再調**：JFR、async-profiler、GC logs 找不必要物件與過大 object graph；容器要留 non-heap 空間，全給 heap 會 OOM。Measure first, tune second。
15. **負載測試證明容量**：k6 範例 1,000 RPS × 5 分鐘、p95 < 200ms、失敗率 < 0.1%；分階段拉到 100,000 RPS；混入真實參數與寫入（只打同一商品只測到 hot-cache）；另做 spike／stress／endurance／failure tests（Redis 掛、Kafka 停、DB 慢、實例被終止）。
16. **最終架構與克制**：Clients → Edge/CDN → LB → Gateway → Auth → Spring Boot 微服務；資料層 Redis＋Kafka＋Outbox＋PG＋Replicas；K8s＋HPA、Resilience4j、全套 observability。但不要第一天全上——優化過的 modular monolith 加水平擴展、正確索引與快取就能處理相當大流量；每個基礎設施元件都是一個新故障點。

### 什麼先壞、如何診斷
先壞的不是框架，是連線佔滿、執行緒等 blocking I/O、GC 壓力與慢下游的連鎖反應。診斷靠指標交叉比對找出哪一層飽和再對症處理。常見錯誤：只加實例擠同一過載 DB；等連線就調大 pool；以為 virtual threads 提升 DB 容量；只因使用者多就上 sharding／微服務；重試放大故障；私有回應誤放 CDN；只看平均延遲；裝了元件就宣稱可擴展卻沒做負載與故障測試。

### 面試或實務角度
- 擴展題的正確開場是筆記 07 的「先要數字」：先把使用者數換算成 RPS 與在途請求（Little's Law），再算連線預算（replica × pool 反推 pod 上限），最後才談元件——這正是今天連線預算工作紙的兩條公式。
- 「給你 500 個實例能保證嗎」的追問（今天第 8 篇兩百萬 RPS）考的就是第 4、6 節：每個請求打幾次 DB、連線持有多久、瓶頸層在哪。答法：先定位瓶頸層（監控指標），熱查詢與快取先行，加實例前先確認 DB 預算。
- 數字錨點可直接引用：1,500 RPS／實例規劃值、pool 10 的乘算、95% hit 後 DB 路徑 14,500／100,000、1,000,000 RPS 約需 667 台（僅 app 層初估）——引用時要講清這些是假設值，實務以負載測試為準，這正是作者的結論。
- 地雷：把「100 萬使用者」當「100 萬 RPS」；用 CPU 做 HPA 唯一訊號（等 DB 時 CPU 低、延遲高）；read replica 讀到舊值（read-after-write 場景）；只測 hot-cache 情境就宣稱容量。

### 面試答題句型
「我先不談框架，先算數字：把使用者數換算成平均與尖峰 RPS，用 Little's Law 估在途請求；再算連線預算——每台實例的 pool 乘上 replica 數不能超過 DB 能承受的並發，必要時反推 pod 上限。然後依瓶頸層下手：熱查詢先加索引與 EXPLAIN、常讀資料進 Redis 並算 hit ratio 後還剩多少打 DB、非關鍵工作用 Kafka＋Outbox 非同步、慢下游用 circuit breaker 與 bulkhead 隔離、HPA 用 RPS 或佇列深度而非只看 CPU。最後用負載測試分階段證明容量，並做故障測試確認 Redis 或 DB 變慢時系統是降級而不是崩潰。Spring Boot 本身很少是瓶頸，瓶頸通常在連線、交易與下游。」

