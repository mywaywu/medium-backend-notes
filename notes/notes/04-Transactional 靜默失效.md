# 筆記 04：Transactional 靜默失效（2026-12-17 深入彙整）

原文：Spring Boot @Transactional Mistakes: 8 Ways Your Transactions Silently Fail in Production（Gopi C K，14 分鐘，Javarevisited）
付費狀態：會員限定，作者提供免費連結；已用免費連結讀完整篇。
連結：https://medium.com/@gopi_ck/spring-boot-transactional-mistakes-8-ways-your-transactions-silently-fail-in-production-e43623e5af35
免費連結：（作者曾公開分享閱讀連結，連結未收錄於公開版）

### 一句話結論
@Transactional 保護的是一個交易邊界，不是一整個業務流程。Spring 預設只管理「經 proxy 攔截、綁在當前執行緒、由單一 transaction manager 管理的本機資料庫交易」；超出這條邊界的東西——外部 API、非同步工作、checked exception、併發競態——它都不保證，而且失敗時通常靜默地表現為資料不一致，而不是錯誤訊息。

### 文章在解決什麼問題
開場工單：顧客被扣款 ₹4,999，訂單卻不存在、庫存沒扣、稽核紀錄不見；service 方法明明有 @Transactional，團隊卻說不清為什麼。作者的診斷：這些失敗之所以「靜默」，是因為程式看起來正確、能編譯、一般測試也通過，只有在 production 的特定條件下（同類別內部呼叫、checked exception、外部服務逾時、兩人同時搶最後一件庫存）才爆發。錯誤的安全感來自把「加了註解」誤認成「整個流程被保護」。

### 八個錯誤與修法

1. **Self-invocation 繞過 proxy**：Spring 預設用 proxy-based AOP，只有外部呼叫經 proxy 進入 bean 時註解才生效；同類別內 this.saveOrder() 直接呼叫物件本身，註解形同不存在。症狀是流程中途失敗時先前寫入沒一起回滾。修法：交易方法移到另一個 bean 透過注入呼叫（跨越 proxy），或用 TransactionTemplate 明確劃定邊界；self-injection 也是讓呼叫經 proxy 的一種方式。原則：不要因為註解「寫在那裡」就假設它在運作。
2. **以為所有例外都 rollback**：預設只回滾 unchecked exception（RuntimeException）與 Error；checked exception 預設 commit（Spring 認為它可能是可預期的業務結果）。症狀：save 後丟 checked Exception，訂單列卻被提交。修法：明確 @Transactional(rollbackFor = Exception.class) 或指定型別；Spring 6.2 起也可設全域 rollback policy。回滾規則要刻意決定，不要靠預設猜。
3. **吞掉例外讓交易照常 commit**：try-catch 只 log 不再丟出，proxy 看到的是正常返回，照常 commit，Spring 無從得知失敗。修法：讓例外往外拋，或在 catch 中 setRollbackOnly()。隱晦變體：內層以 REQUIRED 加入同一交易並失敗會把交易標記 rollback-only，外層 catch 後想正常結束，commit 時會丟 UnexpectedRollbackException。原則：失敗必須離開方法或被明確標記，否則 Spring 當作成功。
4. **在資料庫交易內呼叫外部 API**：本機交易回滾不了支付閘道等外部副作用；外部成功後本機 commit 失敗，外部動作不會撤銷；程序在外部扣款後、commit 前崩潰，狀態無從確定。而且等待外部回應期間交易一直開著，佔連線與鎖，慢閘道會拖垮連線池。修法：交易切短、只做資料庫工作，分三段——短交易建 PENDING 付款紀錄並 commit → 交易外呼叫閘道（帶 idempotency key）→ 短交易更新最終狀態；production 版還要有處理中狀態、逾時重試、對帳與補償（退款）。原則：資料庫交易只管資料庫，外部系統用冪等、狀態機與補償銜接。
5. **誤解 propagation**：REQUIRED 加入既有交易、共用同一個 commit/rollback 命運；REQUIRES_NEW 掛起外層、另開獨立交易。症狀：稽核以 REQUIRES_NEW 寫入後主流程失敗，訂單回滾但稽核留下來——若以為同進退就會困惑。資源風險：外層掛起期間通常仍佔一條連線，內層又要一條，巢狀或高併發容易耗盡連線池甚至死結。修法：REQUIRES_NEW 只用在確實必須獨立存活的紀錄（如稽核本來就希望主交易失敗時也留下）；它不是「更強的 REQUIRED」，是另一個邊界加連線成本，要連同連線池大小一起設計。
6. **以為 @Async 共用呼叫端交易**：命令式 Spring 的交易上下文綁執行緒，@Async 換了執行緒就不繼承交易（自己有註解也是另開新交易）。症狀：非同步通知查不到尚未 commit 的訂單，或交易 rollback 了通知卻已發出。修法：事件驅動——交易內 publishEvent，以 @TransactionalEventListener(AFTER_COMMIT) + @Async 在 commit 後處理；listener 要寫資料庫就給它自己的 @Transactional。提醒：記憶體內事件在 commit 後、listener 執行前程序崩潰就會遺失，可靠傳遞要靠 outbox。原則：執行緒邊界就是交易邊界。
7. **把 readOnly 當成不會改資料的保證**：readOnly 只是 hint，效果取決於資料庫、driver 與 provider（Hibernate 可能關 dirty checking、改手動 flush、路由 replica），不強制禁止寫入；直接 save、native SQL、明確 flush 仍可能寫入。反過來，在 read-only 交易改 managed entity 可能因不 flush 而「改了沒存」。它也不保證多次查詢的 snapshot 一致性，那取決於 isolation level。修法：readOnly 只用於純讀取（最好回 DTO）；當作最佳化與意圖宣告，不是完整性保證；要一致 snapshot 就刻意選 isolation level。
8. **以為 @Transactional 防併發問題**：交易給原子性，但預設 isolation（多為 READ_COMMITTED）不讓「讀取—檢查—寫回」自動安全。症狀：庫存剩 1，兩人同時讀到 stock=1、都通過檢查、都扣減 → 超賣（lost update）；錢包餘額、座位預約同理。修法三選一刻意用：悲觀鎖 @Lock(PESSIMISTIC_WRITE)（SELECT ... FOR UPDATE）；原子條件更新（UPDATE ... SET stock = stock - 1 WHERE stock > 0，檢查受影響列數，作者認為庫存預留情境常是最簡單快速的）；樂觀鎖 @Version，衝突時由程式決定重試或回報。原則：原子性不等於併發正確性。

### 驗證與實務設計
- **不要用猜的**：開 transaction interceptor TRACE log 觀察交易啟動與 commit，或用 TransactionSynchronizationManager.isActualTransactionActive() 驗證；最便宜有效的保障是整合測試——方法中途強制失敗，斷言資料確實回滾（只用 mock 的單元測試測不到 proxy 問題）。另可設 timeout 並刻意選 isolation level。
- **Outbox 五步**（作者的實務設計範例）：短交易內建 PENDING 訂單並同寫 outbox 事件 → commit 讓兩者同生共死 → 獨立 publisher 送 broker、失敗可重試 → 下游在各自本機交易處理 → 消費者冪等，後段失敗用 saga／補償處理。外部處理全在原交易之外，不會有「commit 了但訊息遺失」的窗口。
- **加註解前 Checklist 五組**：邊界（呼叫有經 proxy 嗎？同類別內呼叫？transaction manager 對嗎？）／Rollback 行為（checked exception？吞例外？rollback-only？）／Propagation 與執行（真需要 REQUIRES_NEW？非同步是否只在 commit 後跑？）／效能與併發（交易內呼叫外部 API？交易開太久？鎖策略？連線池配合？）／分散式可靠性（commit 後訊息會遺失嗎？需要 outbox？消費者冪等？部分失敗的復原計畫？）。

### 面試或實務角度
- 這篇是「Spring 交易機制」面試的標準題庫：proxy 為什麼讓 self-invocation 失效、checked exception 為什麼不回滾、REQUIRED 與 REQUIRES_NEW 的差別與連線成本、@Async 為什麼不繼承交易、readOnly 的真實語意、READ_COMMITTED 為什麼擋不住 lost update。面試官真正考的是「你知不知道邊界在哪」，而不是「你會不會加註解」。
- 與筆記 03（六角形架構）的配對：六角架構把交易用 decorator 顯式放在 inbound port 外層，正是把這篇的隱形邊界變成可見邊界；self-invocation、吞例外這類失效，在「邊界顯式」的結構下更容易在 code review 被看見。
- 與筆記 02（Staff 系統設計）的配對：錯誤四的「PENDING 紀錄 → 交易外呼叫（冪等鍵）→ 更新狀態」就是 Staff 筆記情境一的 durable operation + idempotency key；outbox 五步就是情境二。Staff 面試談 partial failure 時，這篇的八個錯誤是「本機交易層」的具體地雷清單。
- 可直接套用：任何「先寫 DB 再呼叫外部服務」的流程，先套錯誤四的三段式；搶庫存/餘額/座位的場景，先決定悲觀鎖、條件更新、樂觀鎖三選一，不要指望交易本身。

### 面試答題句型
「@Transactional 保護的是一個本機交易邊界，不是整個業務流程。我會先確認呼叫真的經過 proxy、回滾規則涵蓋 checked exception、例外不被吞；外部 API 一律移出交易，改用 PENDING 紀錄加冪等鍵、交易外呼叫、再回寫狀態，事件用 outbox 保證不遺失；併發場景另外選悲觀鎖、原子條件更新或樂觀鎖，因為原子性不等於併發正確性；非同步工作只在 commit 後以 AFTER_COMMIT 事件觸發。」

