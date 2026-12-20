# 筆記 11：K8s 擴容壓垮 PostgreSQL（2026-12-20 深入彙整）

原文：Kubernetes Scaled Our Spring Boot API to 120 Pods. PostgreSQL Collapsed 4 Minutes Later（ProdRescue By Devrim，17 分鐘，Javarevisited）
付費狀態：免費全文（已讀完整篇 559 行）。
連結：https://medium.com/@prodrescue_saas/kubernetes-scaled-our-spring-boot-api-to-120-pods-postgresql-collapsed-4-minutes-later-685c3c014557
可信度註記：作者明說情境為 hypothetical（假設情境）、非真實事故 postmortem；文中穿插多個 Gumroad 工具包連結（與筆記 02 同作者群，後半銷售成分明顯，含面試產品目錄）。數字為示範用，推算與診斷方法本身站得住。本筆記的精簡可計算版即上方串連的連線預算工作紙。

### 一句話結論
自動擴容沒壞，壞的是容量模型：HPA 照設定把 replica 從 24 擴到 120，app 容量 +400%，完成交易量反而腰斬——因為每個元件都照設定運作，沒人把「replica × pool」對共享 DB 的總帳算過。分散式系統的容量由請求必須共享的資源決定，理解約束比增加健康 pod 數重要。

### 文章在解決什麼問題
10:42 checkout p99 破 1.8 秒：24 replica、PostgreSQL CPU 約 46%、HPA 目標 CPU 65%。流量進來後 app 花更多時間等下游，CPU 訊號觸發擴容：10:44 變 48、10:46 變 84、10:48 變 120 pods，DB 開始拒絕連線、查詢排隊等鎖，完成交易量腰斬。平台團隊一度慶祝擴容成功，直到有人看 checkout 儀表板。沒有任何單一元件壞掉——K8s 照策略擴、HikariCP 守住每 pod 上限、PostgreSQL 執行連線與交易約束——架構壞在三者從未被一起評估。

### 重點拆解（14 節）

1. **隱藏的乘法問題**：每 pod pool 30，24 pod 潛在連線 720，120 pod 變 3,600，還不含其他共用同一 DB 的服務、排程、migration、監控。pool 上限只對單一實例有效，DB 要承受全部實例的總和；K8s 不知道加 replica 會吃光共享連線預算。應用擴展與 DB 容量不能分開規劃。
2. **加 replica 為何降低吞吐**：無狀態 CPU 型工作加實例有益；DB 型工作競爭共享列、索引、儲存頻寬。交易從 25ms 漲到數百 ms，連線被占用更久、HikariCP 排隊、重試再加壓。Little's Law（L = λW）：交易時間漲、到達率不變，在途並發就漲；沒有 admission control，工作在 app 佇列、連線池、DB 等待佇列累積。吞吐降＋並發升＝壅塞，不是擴展。
3. **看似合理的 HikariCP 設定**：pool 30 本身無對錯，取決於交易時間、DB 容量、實例數。危險假設是同一份 per-pod 設定在 replica 被乘算後仍安全。連線預算要在部署層級算：Σ（replica × pool）＋ workers ＋ migration ＋ 維運連線 ＋ 預留管理容量。pool 大小應由負載測試與 DB 容量分析決定，設定值本身診斷不了。
4. **第一個錯誤訊息會誤導**：HikariPool 連線取得逾時（30,000ms）與 PG 連線上限錯誤，看似「DB 需要更多連線」，但調大 max_connections 會增加競爭。先分辨：連線洩漏？交易內呼叫外部？慢查詢？還是太多請求搶受限 DB——症狀相同、修法不同。用 pg_stat_activity 依 state／wait_event 分組：結果是大量 session 在等鎖而非做工。關鍵問題不是 DB 能接受多少連線，而是現有連線為何完成這麼少工作。
5. **一筆長交易形成鎖佇列**：pg_blocking_pids 找出阻擋鏈源頭——一筆交易更新庫存後等待外部付款回應才 commit。問題寫法：@Transactional 內 findByIdForUpdate → reserveInventory → paymentClient.charge → markPaid。供應商 150ms 時沒事、5 秒時一條鎖鏈拖住整排連線。修法：短交易寫預留＋穩定付款身分 → 交易外呼叫供應商 → 另一筆受控轉移收尾；模糊結果對帳，不盲目重試。
6. **重試風暴把壅塞變故障**：client、內部服務、Kafka consumer 各自重試，總放大倍數沒人算過。backoff＋jitter 防同步爆發，但不能讓非冪等操作變安全；付款與預留要穩定 operation identity。在工作抵達受限 DB 前先限並發：admission limits、circuit breaker、依賴別並發預算，保住能完成請求的容量。
7. **Redis 為何救不了**：Redis 快取商品與部分可用量、降低一般讀取，但最終庫存預留仍需交易更新權威列——平台優化了瀏覽路徑、放任預留路徑承受集中需求。延遲上升時 cache miss 與重試讀同批熱 key 增加；cache 不可用時 fallback 再加壓。韌性快取要分「可容忍 stale」與「需要權威狀態」，request coalescing 與受控 fallback 避免快取故障壓垮交易服務。
8. **四分鐘復原計畫**：不能亂重啟或亂殺 session（有些交易已觸發外部金融操作），先分清可重試與需對帳的工作。第一步停止增加並發：凍結 replica、限流 checkout、暫限 async consumer；再找阻擋交易、評估能否安全終止。鎖壓下降後連線取得延遲恢復——並發更少、完成更多，證明是壅塞而非 replica 不足。復原未完成直到模糊付款對帳完、backlog 受控排空；HTTP 成功率回正常不算修好。
9. **永久修法是改擴展模型**：不是調小 pod 上限就好——全部署連線預算、各服務依工作量配並發額度、擴展策略不超過共享 DB 容量；pooling 基礎設施（如 PgBouncer）管理 client 連線開銷，但消不掉交易競爭。短交易、明確 timeout、外部呼叫移出持鎖交易、狀態機處理模糊結果、有界重試＋冪等、consumer 依下游健康調並發。停止把 CPU 當有用容量的充分指標。
10. **Readiness 給了假信心**：新 pod 的 readiness probe 回 200 就通過——證明 process 能回輕量請求，不證明能完成 checkout；K8s 繼續把流量送給拿不到 DB 連線的 pod。分三層：liveness（要不要重啟）、readiness（要不要收流量）、business availability（客戶能否完成有意義的操作）。probe 若每秒打 DB 查詢，數百 pod 會自製流量且在 DB 抖動時造成 readiness 震盪。
11. **早該建的儀表板**：原儀表板只有 app CPU、pod 數、PG CPU、HTTP 錯誤率——知道壞了、不知道為什麼。該看：HikariCP active／idle／pending＋連線取得延遲；PG active sessions、lock waits、transaction age、完成交易吞吐；K8s replica 變化與 DB 連線需求、完成率的對照；業務指標——成功 checkout/分鐘、待對帳付款數、預留失敗數。基礎設施全綠、業務交易全掛是可能的。
12. **AI 生成設定如何引入此故障**：AI 幾秒生成 HPA manifest 與 HikariCP 設定，YAML 合法、整合測試通過、staging 健康——都不證明尖峰下安全。模型建議調大 maximumPoolSize 或提高 HPA 上限，若沒算全域連線預算、交易時間與鎖競爭就是不完整的。AI 生成的變更要過與手寫程式碼相同的架構與營運審查：改 replica 上限前先算潛在連線、負載測試要打到相關交易路徑。
13. **Staff 部署前該挑戰什麼**：Senior 驗證 YAML 合法、閾值符合預期；Staff 追問 replica 成長如何影響 DB、重試流量是否有界、全域連線預算的 owner 是誰。架構審查要含「DB 延遲上升但 CPU 不飽和」的故障情境：交易持鎖過久、Kafka consumer 同時重試、多個 DB 型服務同時擴容——平台有沒有機制阻止一個慢依賴耗盡整個系統。全域預算若每隊各自設 pool 就無效；營運所有權與共享容量規劃是架構的一部分。
14. **Production readiness 是系統層級性質**：單一服務測試測不出來——每個實例都能處理請求、HPA 照設定運作，故障只在部署、DB、重試策略、交易邊界於集中流量下互動時出現。需要系統層級負載測試與故障注入：邊加 replica 邊監控 DB 連線壓力、注入下游延遲、驗證重試有界，證明過載產生受控降級而非連鎖故障。改 pool 或 replica 上限的部署也要有 rollback 與復原計畫——沒改程式碼也能製造重大營運風險。

### 面試練習段（文章給的題型）
系統設計面試：Spring Boot 中等流量正常擴展 → 面試官加壓並揭露 PG 延遲上升但 CPU 低於 50%（候選人應查 pool 占用、wait events、交易時間、replica 與總連線需求的關係）→ 再引入慢供應商與激進重試（說明為何加 replica 增加競爭、如何穩定系統、如何重設計流程而不產生重複金融操作）。強答法區分即時止血與永久架構變更。

### 面試或實務角度
- 這篇是筆記 08、09 的「事故版」：08 給步驟、09 給追問推演、11 把假性健康（CPU 低、P99 高）完整演出。擴展題答到 HPA 時，用本篇當反例、筆記 09 的指標清單當正解。
- 診斷順序可直接背：先看 pg_stat_activity 在等什麼 → pg_blocking_pids 找阻擋鏈 → 最後才談容量；連線錯誤是症狀不是診斷，調大 max_connections 前先證明是容量問題。
- 三層健康分工（liveness／readiness／business availability）是 K8s 題的加分答法：readiness 回 200 只證明 process 活著；業務指標（成功 checkout/分鐘、待對帳數）才是客戶視角的健康。
- 第 12 節接筆記 10：AI 建議調大 pool 與 HPA 上限時，Staff 的工作是要求它算全域預算——AI 生成變更過同一套架構審查。
- 地雷：事故當下亂殺交易（已觸發外部付款的不能亂殺）；以 HTTP 成功率回正常宣告復原（要對帳完才算）；probe 每秒打 DB 自製流量；只調小 pod 上限當永久修法。

### 面試答題句型
「HPA 擴容後吞吐反而下降，我先不加機器，先算兩筆帳：部署層級連線預算（replica 乘 pool 加上 workers 與預留，跟 DB 高效並發比），和 Little's Law（交易停留時間漲多少，在途並發就漲多少）。診斷上先看 pg_stat_activity 的 wait events 與 pg_blocking_pids 的阻擋鏈——CPU 低、延遲高通常是等鎖不是缺容量，調大 max_connections 只會讓更多交易搶鎖。根因常在交易邊界：交易內呼叫外部付款握著庫存列鎖，我改成短交易寫預留與穩定付款身分、交易外呼叫、模糊結果對帳；重試有界且冪等，工作進 DB 前先做 admission control。止血先凍結擴容、限流、評估阻擋交易能否安全終止，驗收看完成交易量與對帳狀態。永久修法是改擴展模型：全域連線預算有 owner、擴展訊號看業務完成量與 DB wait 而不是 CPU、readiness 分 liveness 與 business availability，並用系統層級負載與故障注入證明過載是受控降級而不是連鎖故障。」

