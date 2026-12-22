# 筆記 14：Senior 怎麼設計 API（2026-12-21 深入彙整）

原文：How I Design APIs as a Senior Developer for Better Results（Saif Ur Rehman，13 分鐘，JavaScript in Plain English）
付費狀態：會員限定，作者提供免費連結，已以免費連結讀完整篇。
連結：https://medium.com/@saif.rehman00002/how-i-design-apis-as-a-senior-developer-for-better-results-609e0c44c2bc
免費連結：（作者曾公開分享閱讀連結，連結未收錄於公開版）
來源：2026-12-21 每日 digest 入選第 1 篇。

### 一句話結論
資深 API 設計的重點不是 URL 用單複數，而是把 API 當成能承受網路失敗、避免 client drift、同時服務人類開發者與自主 AI agents 的 production 架構：contract-first 契約、正確的 HTTP 語意、標準化的失敗處理（錯誤、冪等、限流）、無狀態 agent 邊界、最小權限安全，再用 Fowler 的經典模式檢驗新工具是否解決真實問題。

### 文章在解決什麼問題
作者早期用「本機多快拿到 200 OK」評斷 API，直到 silent breaking changes、重複付款重試、partner 解析純文字錯誤訊息的深夜警報改變標準。面向 2027，OpenAPI 3.2、HTTP QUERY（RFC 10008）與 stateless MCP 改變了基本規則；本文是作者的一套實務 playbook：哪些標準值得採用、哪些只是追逐 IETF tracker。

### 重點拆解

**一、API 為什麼上線後壞掉**：三個常見錯誤——(1) URL 一對一鏡射 DB tables，內部重構即變 breaking change；(2) spec 事後匯出，造成 client drift，應 schema-first／contract-first；(3) 忽略 machine consumers——下一個消費者是 AI agents，會積極重試、依結構化回應推理，只為人類設計會放大失敗。作者把 API 視為 composable specification stack：OpenAPI 3.1/3.2（HTTP endpoints）、Arazzo（多步驟 workflows）、Overlays（filtered views）、AsyncAPI 3.0（event streams），因為單一規格表達不了同步請求、流程、篩選視圖與事件流。

**二、協定依 network boundary 選**：公開／partner API 幾乎總是 REST + OpenAPI（HTTP caching 讓 CDN 在 origin 前吸收讀取流量）；自有 cluster 內部 greenfield 用 ConnectRPC（一個 handler 同時支援 gRPC、gRPC-Web、Connect protocol，protobuf 型別安全，可用 curl 除錯）；GraphQL 只在多端資料形狀差異夠大時值得——它繞過 HTTP caching、把風險移到 resolver N+1 與不受控 query depth。每個協定只是把 operational complexity 移到不同位置。
- 慢工作不塞同步 HTTP：超過數秒的工作回 202 Accepted＋status URL，以 signed webhooks 通知完成。Webhook 用 Standard Webhooks 三個 headers（webhook-id、webhook-timestamp、webhook-signature），驗 HMAC-SHA256、拒絕時間戳差超過 5 分鐘（防 replay）、以 webhook-id 去重；忽略過期檢查，被竊 payload 可無限重播。

**三、OpenAPI 3.2 與 QUERY**：3.2（2025-09，基於 3.1 的 JSON Schema 2020-12）實用改進：hierarchical tags、native streaming schemas（itemSchema 描述 SSE 與 NDJSON）、in: querystring 參數、一級 query: operation。兩個警告：OpenAPI 已放棄 strict SemVer，minor upgrade 可能含 breaking changes，spec 升級比照 major 審查；code generators 會默默忽略不認識的欄位（itemSchema 被丟棄、SDK streaming 型別消失卻不報錯），必須在 CI 驗證 generated output。

**四、RFC 10008 QUERY**：2026-06 發布，是自 2010 年 PATCH 以來首個新標準 method。複雜搜尋的兩難：GET 把 filter 放 URL 會外洩到 logs 且受長度限制，POST 有 body 但失去 safe/idempotent 語意、自動重試與 CDN caching 不安全；QUERY 像 GET 一樣 safe 且 idempotent、像 POST 一樣可帶 body。推出四條規則：強制明確 Content-Type（禁止 sniffing body type，不符以 400/415/422 拒絕）；cache key 必須含 request body、永遠送 Cache-Control: private；Location header 指向等效 GET 時用 opaque ID、不編碼原始 filter；推行期雙路由保留 POST fallback（瀏覽器 CORS preflight、舊 WAF/proxy/runtime 可能 mishandle），監控 preflight failures。

**五、失敗契約是一級架構**（本節核心）：
- **結構化錯誤 RFC 9457**：永遠不回 200＋error body、不外洩 stack traces；clients 以 type URI 分支，extension fields 須能被不認識的 clients 安全忽略。安全取捨：不得用 client-visible error codes 區分「resource not found」與「存在但屬於別的 tenant」——那是給攻擊者的 existence oracle。
- **冪等鍵與 409/422 陷阱**：POST/PATCH 用 Idempotency-Key（IETF draft 中，模式源自 Stripe）；server 以 (tenant/client, route, key) 複合查詢，存 payload hash、status、response body，同 key 同 payload 回放原始回應（保留期常 7 天）。教程常忽略的陷阱：domain validation 已用 409/422，冪等層若也用相同 status code，client 分不清錯誤來源——用 problem type 區分（如 idempotency-key-reused，要求改用新 UUIDv4）。
- **限流**：自訂 X-RateLimit-* 各廠商不一（有的送 Unix timestamp、有的送秒數）；用 IETF RateLimit headers（RateLimit-Policy: "writes";q=100;w=60、RateLimit: "writes";r=84;t=42），429 搭配 Retry-After，讓 clients 程式化退避。
- **分頁**：OFFSET 100,000 每次掃描並丟棄十萬列，寫入負載下出現 duplicates 與 gaps；預設 opaque cursor＋穩定排序鍵（created_at＋id），回應含 has_more。
- **演進**：breaking change 是最後手段——additive-only（新增 optional fields、不移除或改名既有 keys、不把 optional inputs 改成 required）；不可避免時發機器可讀訊號：RFC 9745 Deprecation＋RFC 8594 Sunset headers，deprecation window 從第一天公開。

**六、為 AI agents 設計但不建第二個後端**：保留一份 canonical OpenAPI contract，透過 MCP 暴露挑選過的 tools，agents 用相同 rate limits、auth、audit trails 呼叫同一後端；另建 LLM backend 維護成本翻倍、多一個 attack surface。三協定分工：OpenAPI 描述 service 做什麼、MCP 選擇性暴露 tools、A2A 僅在 agent 間委派時介入。2026-07-28 MCP 大改版後 protocol layer 完全 stateless（移除 initialize handshake 與 Mcp-Session-Id）。設計四點：多步驟 workflow 發明確 continuation handles、嚴禁假設 server-side session affinity；用 Mcp-Method／Mcp-Name headers 讓 gateway 在解析 body 前路由與強制 policies；list responses 帶 ttlMs 與 cacheScope、用 Multi Round-Trip Requests 在不保存狀態下要求額外輸入；把多步驟 lookup 合併為 intent-aligned tools（如 orders.get_support_context），只回傳推理所需欄位——每個額外 round-trip 都耗 context window 並增加 tool-selection errors。

**七、安全：BOLA 與過權 agent**：gateway 驗證不了 object ownership，必須 server-side 每個 request 強制 tenant/user checks。BOLA（API1:2023）年年居 OWASP API Security Top 10 首位，WAF 抓不到登入使用者把 invoice_id 換成他人的。五項不可妥協：(1) non-sequential UUIDs、查詢同時以 tenant_id 與 owner_id 限縮、自動化 tests 驗證 A 存取不了 B 的資源；(2) 明確 DTO allowlist，永不直接序列化 ORM/DB models（防 mass assignment 寫入 is_admin）；(3) OAuth 2.1 baseline 現在就做（強制 PKCE、refresh token rotation、拒絕 implicit 與 password flows，即使仍是 draft）；(4) 每個 AI agent 自己的 OAuth client 身分，scopes 為 agent 與 user 權限的嚴格交集，audit logs 同時記 agent 與代行 user；(5) W3C Trace Context（traceparent/tracestate/baggage）從第一天傳播。邊界防禦不能取代物件層級授權與最小權限身分。

**八、Fowler 經典模式在 2027 的位置**：Richardson Maturity Model（POST-for-everything 毀掉 caching；Level 3 discoverability 幫助 agents 導覽）；Tolerant Reader（Postel's Law 支撐 additive evolution 與 RFC 9457 extension handling；Data Contracts 禁止 SELECT *）；Consumer-Driven Contracts（consumers 發布可執行 expectations、providers 在 CI 驗證，配 openapi-changes 與 Schemathesis 抓靜態 schema 遺漏的 behavioral regressions）；Smart Endpoints, Dumb Pipes（輕薄 gateway、Bounded Contexts、Circuit Breaker；modular monolith 通常勝過過早 microservices，後者約 30 名 developers 以上才回本）。

### 面試或實務角度
- 這篇是 API 設計面試準備（2026-12-18 digest 第 6 篇，僅預覽）的實務版：那篇說面試官考的是對 clients、失敗與變更的思考方式，本篇給出可直接講的機制清單。答題順序可借它的章節順序：契約先行 → 協定依邊界選 → 失敗契約（錯誤格式、冪等、限流）→ 分頁與演進 → 安全（BOLA）→ agent 消費者。
- 冪等鍵與 409/422 陷阱是筆記 02 情境一（provider 已收款但回應遺失）的 API 層版本：筆記 02 講 durable operation＋idempotency key＋UNKNOWN 對帳，本篇補上 HTTP 層的實作細節——複合查詢鍵、payload hash、回放原始回應、problem type 區分錯誤來源。付款口述稿第 4 段可以直接引用。
- 分頁段是筆記 01 的結論複述（OFFSET 成本與寫入下 duplicates/gaps、cursor＋穩定排序鍵＋has_more），但多了「預設 cursor」的立場；筆記 01 的 Page Contract 說 offset 在需要真實頁碼時仍是唯一選擇——兩篇合看才是完整取捨：feed/timeline 預設 cursor，需要跳頁與總數的後台列表才用 offset 並接受代價。
- DTO allowlist 與「永不直接序列化 DB models」接筆記 13 第 7 點邊界買獨立性與 2026-12-20 digest 第 2 篇（JPA Entity 不要直接回 API，僅預覽）：邊界不只防內部形狀外洩，還防 mass assignment 寫入 is_admin——邊界同時是安全邊界。
- Tolerant Reader＋additive-only 演進是筆記 07 可逆性分級在 API 合約上的應用：public API contract 是「年」級不可逆，所以演進策略先選 additive，breaking change 才動用 Deprecation/Sunset 機器可讀訊號——把「難逆轉」做成可被 client 與 agent 自動偵測的流程。
- Machine consumers 段接筆記 10 與 13：agent 會積極重試、依結構化回應推理，所以錯誤格式、限流 headers、冪等鍵不只是給人類工程師看的禮貌，而是機器行為的控制面；intent-aligned tools（orders.get_support_context）是筆記 09「拆分公開與個人化 endpoint」的 agent 版——為消費者的存取形狀設計介面。
- 地雷：把 QUERY、OpenAPI 3.2 當追新（作者明言先驗證 code generator、雙路由推行）；GraphQL 當免費彈性（繞過 HTTP caching、N+1 與 query depth 治理）；為 agent 另建後端（維護翻倍＋第二個 attack surface）；錯誤訊息洩漏 existence oracle。

### 面試答題句型
「我設計 API 先定契約再寫程式：OpenAPI 描述 HTTP 介面，spec 事後匯出必然造成 client drift。協定依邊界選——公開 API 用 REST 借 HTTP caching，內部服務用 ConnectRPC 拿型別安全，GraphQL 只在多端資料形狀差異夠大時才付它的治理成本。失敗契約我當一級架構：錯誤用 RFC 9457 problem+json，client 以 type URI 分支、不洩漏 existence oracle；寫入操作強制冪等鍵，server 以 tenant、route、key 複合查詢並回放原始回應，而且用 problem type 區分冪等衝突與一般驗證錯誤，避免 409/422 混淆。限流用標準 RateLimit headers 讓 client 程式化退避。分頁預設 cursor 加穩定排序鍵，offset 只留給真的需要頁碼的場景。演進只做 additive，breaking change 才發 Deprecation 與 Sunset headers。安全上每個查詢都以 tenant 與 owner 限縮、防 BOLA，DTO 用 allowlist 防 mass assignment，agent 有自己的身分與最小權限交集。最後我用 Fowler 的模式檢驗：Tolerant Reader 支撐演進、consumer-driven contracts 在 CI 抓行為回歸、modular monolith 先行。API 的消費者越來越多是機器，所以這些契約不只是文件，是行為控制面。」

### 付費狀態與可讀範圍
會員限定，作者提供免費連結；已以免費連結讀完整篇（含 Fowler 四模式圖片表格），無不可讀部分。文中多處引用 2026 年的規格狀態（RFC 10008、MCP 2026-07-28 改版、Idempotency-Key draft-09），引用時留意其時效性。
