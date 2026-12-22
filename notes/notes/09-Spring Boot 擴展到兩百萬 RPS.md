# 筆記 09：Spring Boot 擴展到兩百萬 RPS（2026-12-20 深入彙整）

原文：How to Scale Spring Boot to 2 Million Requests Per Second（Gaddam.Naveen，31 分鐘）
付費狀態：會員限定，作者提供免費連結；已用免費連結讀完整篇（17 節＋結尾；部分計算在圖片表格中，關鍵數字皆有正文對應）。
連結：https://medium.com/@gaddamnaveen192/how-to-scale-spring-boot-to-2-million-requests-per-second-52ac23409859
免費連結：（作者曾公開分享閱讀連結，連結未收錄於公開版）

### 一句話結論
吞吐量不取決於實例數量，而取決於每個請求在整條鏈路上製造了多少工作。擴展的關鍵是避免不必要的工作——先反問「這 200 萬個請求到底在做什麼」，用快取漏斗與延遲數學把工作量算小，再談實例數；一切正常時扛住 2M RPS 只是 benchmark，元件故障時仍能扛住才是 engineering achievement。

### 文章在解決什麼問題
面試官問如何設計 2M RPS 的 Spring Boot 應用，應試者答水平擴展、負載平衡、Redis、Kafka、K8s，面試官追問：「給你 500 個實例、無限記憶體、強大資料庫，你能保證嗎？」答案是不能：每請求 5 次查詢就是 10M queries/sec；每請求再呼叫 3 個下游、DB 回應 500ms、百萬人搶同一商品——加實例只把更多並發推向共享瓶頸。作者以 Shopify 尖峰數字（edge 13.1M RPS、MySQL 71.2M queries/sec、Memcached 315M commands/sec）為引子：值得問的不是用了什麼框架，而是基礎設施為每個請求避免了多少工作。

### 重點拆解（17 節）

1. **簡單 API 背後的工作**：GET /products/{id} 背後是連線、認證過濾器、執行緒、HikariCP 取連線、SQL、物件轉換、JSON 序列化、網路傳輸。2M RPS × 每請求 1 查詢 ＝ 2M queries/sec；5 查詢就是 10M，還沒算下單與付款。
2. **Little's Law**：100,000 RPS × 0.1s ＝ 10,000 在途請求。查詢從 10ms 惡化到 500ms，連線被占用更久、執行緒累積、重試再注入流量。把查詢從 100ms 降到 10ms 的價值遠大於省下的 90ms——每一毫秒都被乘上巨大倍數。
3. **第一原則：避免不必要工作，先做 CDN**：閃購商品頁大多不常變。Cache-Control public ＋ CDN 命中 95%：2M → 只剩 100,000 RPS 進後端，沒加 DB 容量就消除 190 萬請求。陷阱：公開回應加入個人化欄位（isWishlisted）整個回應就不能公開快取——拆成公開端點與個人化端點，一個 boolean 就改變整個 API 的擴展特性。
4. **實例數靠量測**：負載測試找單實例飽和點（如 5,000 RPS 後延遲急升），留 30% 餘裕 → 3,500 RPS/實例；100,000 RPS 需 29 個、500,000 需 143 個。AZ 故障規劃：45 個分 3 AZ，失去一 AZ 剩 30 個 × 3,500 ＝ 105,000 RPS 仍夠。流程：量測、找極限、算容量、計入故障。
5. **多層快取漏斗**：CDN → Caffeine L1（maximumSize 50,000、TTL 15s）→ Redis L2 → PostgreSQL。漏斗：2M → 100,000 → 10,000 → 約 500 次 DB 讀取/秒（4,000 倍削減）。副作用：stampede（原子 get、分散式鎖、TTL 隨機化、背景刷新、預熱、serve stale）；失效一致性（更新事件失效各層，但結帳必須以權威價格與庫存重新驗證——看到舊描述幾秒與收錯錢是不同等級）。
6. **連線池乘算**：pool 100 × 100 實例 ＝ 10,000 條；擴到 500 實例 ＝ 50,000 條，DB 沒變大。池吞吐公式：50 條 ÷ 10ms ＝ 5,000 ops/s；占用漲到 100ms → 500 ops/s，掉 90%。隱藏成本：@Transactional 內 saveAndFlush 10ms＋付款 800ms＋寄信 300ms ＝ 連線被占 1,110ms；且付款成功後寄信例外 rollback，DB 回滾逆轉不了外部付款。
7. **DB 的多餘工作**：複合索引 (customer_id, status, created_at DESC) ＋ EXPLAIN (ANALYZE, BUFFERS)；N+1 範例：1,000 筆訂單逐筆 lazy loading ＝ 1,001 次查詢，該端點 1,000 RPS 就是每秒逾百萬次查詢。物理上限後才談 read replicas（read-after-write 不一致會造成重複下單）、partitioning、sharding——每種都新增工程責任。
8. **Virtual Threads**：Tomcat 200 threads × 200ms ＝ 1,000 RPS 理想吞吐。Java 21 virtual threads 讓等待變便宜，但 100,000 個 virtual threads 配 50 條連線，能同時用連線的還是 50 個；無限制並發更快壓垮下游，仍需並發上限、timeout、backpressure。
9. **Kafka 非同步**：下單全同步總計 1,840ms，Email 供應商故障不該讓客戶無法購物；改發 ORDER_CONFIRMED。dual-write 用 Transactional Outbox，consumer 冪等。Kafka 容量：生產 50,000/s、消費 30,000/s，一小時積壓 7,200 萬事件——HTTP 還 100ms、儀表板看似健康，consumer lag 必須監控。
10. **熱點列**：check-then-act 有競態，@Transactional 不必然防範；原子扣減：UPDATE ... SET qty = qty - 1 WHERE id = ? AND qty > 0，更新 1 列成功、0 列無庫存。但 100 萬人更新同一列仍是 hot row——虛擬等候室、受控准入、保留 token、庫存分區、非同步購買佇列。只有 100 件商品時，讓 100 萬人同時進購買流程本身就不合理。
11. **級聯故障與韌性**：庫存服務從 50ms 變 10 秒，10,000 RPS × 10s ＝ 100,000 in-flight，訂單服務耗盡、gateway timeout、重試擴散。對策：timeouts、circuit breaker、bulkheads、rate limiting（瀏覽 100/s、建單 5/s、付款 2/s）、重試節制——2M RPS 每請求重試 2 次變 6M 嘗試，3 層各 3 次 ＝ 27 次下游呼叫（retry amplification）；金錢操作必須冪等（Stripe idempotency key）。
12. **Autoscaling 的局限**：CPU 25%、記憶體 45%，但連線全占用、P99 15 秒——CPU 型 HPA 救不了。改看 RPS/pod、active requests、queue depth、Kafka lag；可預期尖峰事先 pre-scale、預熱、驗證 failover，autoscaling 只吸收計畫外的波動。
13. **三個隱藏成本**：JVM 分配（每請求 10 KB × 2M ＝ 20 GB/s 分配量，JFR 找熱點而非亂調 GC）；網路頻寬（回應 10 KB × 2M ＝ 160 Gbps，降到 2 KB 是 32 Gbps——精簡 DTO 與分頁有量測價值）；logging（一條 500 bytes × 2M ＝ 86.4 TB/天，日誌基礎設施可能最貴）。
14. **證明容量**：/hello 測出的吞吐不代表生產 API。load／stress／spike／soak／scalability／failover／recovery 測試＋冷快取情境＋分散式產生器。看 P99.9 而非平均：平均 40ms、P50 15ms，P99 500ms、P99.9 3 秒；2M RPS 下 0.1% 失敗 ＝ 每秒 2,000 次、一小時 720 萬次。
15. **最終架構**：Cloudflare/CloudFront → ALB/NGINX/Envoy → Spring Cloud Gateway → OAuth2/JWT → Spring Boot（virtual threads 或 WebFlux）→ Caffeine＋Redis Cluster → PG/MySQL＋replicas → Kafka＋Outbox → Resilience4j → K8s → Prometheus/Grafana/OpenTelemetry → k6/JFR。不必第一天上齊，每個元件解決實際問題。
16. **Redis 故障的連鎖反應**：Redis 掛掉 fallback 到 DB，流量 500 → 10,000（20 倍）；Caffeine 到期後 100,000 RPS 全打 DB（200 倍）；K8s 新增的 pod 本地快取全空，更多請求打向掙扎中的 DB。對策：fallback 並發上限、serve stale、Redis circuit breaker、漸進預熱、load shedding、結帳保留獨立容量、優雅降級（推薦掛了先隱藏推薦，庫存無法驗證時阻止錯誤訂單）。
17. **全寫入情境**：每事件 1 KB × 2M ＝ 每天 172.8 TB，3 副本約 518.4 TB；快取失效，改用分區 Kafka、批次寫入、串流處理、backpressure。先定義成功語意：202 代表事件已耐久進 Kafka？201 代表交易已 commit？付款成功代表錢已轉移？「200 萬商品頁請求」與「200 萬金融交易」是完全不同的問題。

### 什麼先壞、如何診斷
先壞的是共享瓶頸的連鎖反應：查詢 10ms → 500ms（池吞吐掉 90%）、連線占滿、P99 飆到 15 秒、重試放大、崩潰。其他先壞點：stampede、Redis 故障 fallback、hot row、下游變慢的級聯、Kafka 無聲積壓、CPU 25% 的假性健康。診斷順序：先量測再擴展——真實負載測試找飽和點；監控看 P95/P99/P99.9、HikariCP pending、DB 鎖競爭、Redis hit/eviction、Kafka lag、GC、CPU throttling、下游延遲，OpenTelemetry 定位慢請求。調大 pool 或加實例前，先回答「現有連線為何被占用這麼久」。

### 面試或實務角度
- 面試官考的不是技術清單，而是能否追問與量化工作負載。第一反應是反問：「這 200 萬個請求到底在做什麼？」——讀同一份商品資訊、個人化資料、分析事件、轉帳、搶最後一支手機，答案決定後續所有設計。這與筆記 07 的「先把問題寫具體」是同一個習慣。
- 答題骨架（作者的優先順序）：理解工作負載 → 量測現有容量 → 消除不必要請求與重複計算 → 優化查詢與交易邊界 → 適當層級加快取 → 水平擴展 → 非同步化 → 並發上限與 timeout 保護下游 → 為部分故障設計 → 負載測試持續驗證。
- 可引用的數字錨點：快取漏斗（2M → 500 次 DB 讀取）、池吞吐公式（50 ÷ 占用時間）、實例規劃（飽和點 × 0.7）、retry amplification（3 層 × 3 次 ＝ 27）、0.1% 失敗 ＝ 每秒 2,000 次。引用時講清是示意計算、實務以基準測試為準。
- 地雷：把公開回應塞個人化欄位毀掉 CDN 快取；read replica 的 read-after-write；只測暖快取；看平均延遲；以為 virtual threads 增加 DB 容量；Redis 故障時無上限 fallback。

### 面試答題句型
「我先反問：這 200 萬個請求到底在做什麼？假設是讀取為主的商品瀏覽，我先算工作量：每請求幾次查詢、幾次下游呼叫，用 Little's Law 把延遲換算成在途請求。然後避免工作：公開回應走 CDN（95% 命中後只剩 10 萬進後端，個人化欄位拆到另一個端點）、JVM 內 Caffeine、Redis、最後才 DB，漏斗算下來 DB 只剩約 500 次讀取/秒。實例數靠負載測試找飽和點再留三成餘裕，並計入 AZ 故障。連線池用吞吐公式算——連線數除以占用時間——占用漲十倍吞吐掉九成，所以先修慢查詢與交易邊界，不要先調大 pool。寫入路徑用原子扣減防超賣、熱點列用准入控制；非關鍵工作用 Kafka 加 Outbox，consumer 冪等；下游用 timeout、circuit breaker、bulkhead 與有界重試保護。最後用負載與故障測試證明：Redis 掛掉時 fallback 有上限、能降級而不是連鎖崩潰。一切正常時扛住 2M RPS 只是 benchmark，元件故障時仍能扛住才是工程。」

