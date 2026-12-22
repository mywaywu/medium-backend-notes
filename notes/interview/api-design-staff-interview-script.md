# API 設計 Staff 面試 — 5 分鐘口述稿（筆記 12–14＋19）

> 今天早上你完成了筆記 13（Clean Code 第二層）與 14（Senior 怎麼設計 API），加上昨晚的筆記 12（資深的七個訊號），三篇正好成一組：12 給判斷框架、13 給「邊界與失敗也是品質」的底層道理、14 給 API 層的機制清單。這份把三篇排成面試現場講得出來的順序，跟付款 API 口述稿（筆記 01–04）、擴展題口述稿（筆記 07–11）是三姊妹篇。不是新彙整，是把你已有的結論串成第三條答題鏈。安全段已於 2026-12-22 由筆記 19（OWASP 八個錯誤）擴充為「預設值站在哪邊」版本。

## 一句話主線（開場先講這句）

「API 設計我先看第二個問題：第一個解法是讓它回 200，第二個問題是網路失敗、client 演進、和機器消費者進來之後，這個合約還守不守得住。所以我先定契約與權威，再談協定，最後把失敗契約當一級架構設計。」

這句同時用了筆記 12 的「看見第一個解法後的第二個問題」、筆記 13 的「邊界承載假設」、筆記 14 的「失敗契約是一級架構」。

## 90 秒精簡版

「我設計 API 先定契約再寫程式：OpenAPI 描述 HTTP 介面，spec 事後匯出必然造成 client drift，URL 也不鏡射 DB table，否則內部重構就變 breaking change。協定依邊界選：公開 API 用 REST 借 HTTP caching，內部服務用 ConnectRPC 拿型別安全，GraphQL 只在多端資料形狀差異夠大時才付治理成本；慢工作回 202 加 signed webhooks，不塞同步 HTTP。失敗契約我當一級架構：錯誤用 RFC 9457 problem+json，client 以 type URI 分支、且不洩漏 existence oracle；寫入強制冪等鍵，server 以 tenant、route、key 複合查詢並回放原始回應，用 problem type 區分冪等衝突與驗證錯誤，避開 409/422 混淆；限流用標準 RateLimit headers 讓 client 程式化退避。分頁預設 cursor 加穩定排序鍵，offset 只留給真的需要跳頁的場景。演進只做 additive，breaking change 才發 Deprecation 與 Sunset headers。安全上我先看預設值站在哪邊：授權預設 deny、查詢以 tenant 與 owner 限縮防 BOLA，DTO 用 allowlist 管進來的形狀，認證驗證全開、登入限流，失敗時 fail closed——漏寫一行的後果是被擋下，不是被攻破。消費者越來越多是 agent，所以同一份契約透過 stateless MCP 暴露 intent-aligned tools，不建第二個後端。」

## 5 分鐘完整版

### 1. 先看後果：契約、權威、可逆性（筆記 12 + 07 + 14）
- 先問三件事再選機制：這個 API 做了什麼假設（例如把 plan 等同 permission）？權威狀態歸誰？這個合約多難逆轉？
- Public API contract 是「年」級不可逆決策（筆記 07 可逆性分級的最高級）：外部消費者一旦依賴形狀，內部重構就變相容性決策。所以契約先行（contract-first）、URL 不鏡射 DB tables、spec 不是事後匯出的文件。
- API 視為 specification stack：OpenAPI 描述 HTTP endpoints、Arazzo 描述多步驟 workflows、AsyncAPI 描述 event streams——單一規格表達不了全部，不要假裝一份文件就夠。
- 誠實先講不保證什麼：契約寫得好不保證 client 不漂移，要靠 CI 的 consumer-driven contracts 與 generated output 驗證（code generator 會默默丟掉不認識的欄位）。

### 2. 邊界與協定：依 network boundary 選，不依偏好選（筆記 14 + 03）
- 公開／partner：REST + OpenAPI，借 HTTP caching（ETag、Cache-Control）讓 CDN 在 origin 前吸收讀取流量。
- 自有 cluster 內部 greenfield：ConnectRPC，一個 handler 同時支援 gRPC、gRPC-Web、Connect protocol，protobuf 型別安全、可用 curl 除錯。
- GraphQL 只在多端資料形狀差異夠大時：它繞過 HTTP caching，風險移到 resolver N+1 與不受控 query depth——不是免費的彈性。
- 慢工作不塞同步 HTTP：超過數秒回 202 Accepted＋status URL，signed webhooks 通知完成（Standard Webhooks 三 headers、HMAC 驗證、時間戳差超過 5 分鐘拒絕防 replay、webhook-id 去重）。
- 邊界買獨立性（筆記 13 第 7 點、筆記 03 Stage 1）：DTO mapping 的成本出現在現在，好處出現在未來的變更；直接回傳 DB entity 省下的 mapping，之後用相容性決策還。

### 3. 失敗契約：一級架構（筆記 14 + 02）
- **結構化錯誤 RFC 9457**：不回 200＋error body、不外洩 stack traces；client 以 type URI 分支，extension fields 可被不認識的 client 安全忽略。不區分「not found」與「存在但屬於別的 tenant」——那是 existence oracle。
- **冪等鍵**：POST/PATCH 強制 Idempotency-Key；server 以 (tenant/client, route, key) 複合查詢，存 payload hash、status、response body，同 key 同 payload 回放原始回應。陷阱：domain validation 已用 409/422，冪等層用 problem type（如 idempotency-key-reused）區分，client 才分得清錯誤來源。這正是付款稿第 4 段的 API 層版本：筆記 02 講 durable operation＋UNKNOWN 對帳，這裡補 HTTP 層實作。
- **限流**：標準 RateLimit headers（Policy／剩餘／重置秒數），429 配 Retry-After，讓 client 程式化退避——自訂 X-RateLimit-* 各廠商語意不一，不要自創。
- **查詢端點**：複雜搜尋用 QUERY（RFC 10008，safe＋idempotent 又可帶 body）解 GET 外洩與 POST 語意的兩難；但生態未熟，推行期雙路由保留 POST fallback、cache key 含 body、Cache-Control: private。講得出「為什麼還要 fallback」比背新 method 更像 Staff。

### 4. 讀路徑與演進：分頁與 additive-only（筆記 14 + 01 + 07）
- 分頁預設 opaque cursor＋穩定排序鍵（created_at＋id）＋has_more：OFFSET 100,000 每次掃描丟棄十萬列、寫入下出現 duplicates 與 gaps。但 offset 不是禁用：需要真實跳頁與總數的後台列表才用 offset 並接受代價（筆記 01 的 Page Contract：先問 Access 與 Stability，再選方法）。
- 演進只做 additive：新增 optional fields、不移除或改名既有 keys、不把 optional 改 required（Tolerant Reader）。不可避免的 breaking change 發 RFC 9745 Deprecation＋RFC 8594 Sunset headers，window 從第一天公開——把「難逆轉」做成 client 與 agent 可自動偵測的流程。
- 狀態表示接筆記 13 第 4 點：訂單狀態用生命週期 enum（PENDING、PROCESSING、PAID、FAILED、REFUNDED）而非四個布林值，讓非法組合難以表達；API 回傳的狀態同理，invariant 要能被 client 推理。

### 5. 安全：預設值站在哪邊（筆記 14 + 19，基礎設施層接筆記 05）
- 一條原則先講：漏寫一行程式的後果，應該是被擋下，不是被攻破。八個常見 OWASP 錯誤裡多數是預設值站在方便那邊——預設放行、CORS 全開、失敗時 catch 後通過。Senior 問的不是「這個功能怎麼開」，是「漏寫這行時系統預設發生什麼」。
- **落點一，授權預設 deny**：全域 fallback policy 要求已認證，漏加授權屬性的 endpoint 被擋下而非被暴露；每個查詢同時以 tenant_id 與 owner_id 限縮、查不到回 NotFound 不洩漏存在性、non-sequential UUIDs、自動化 tests 驗證 A 存取不了 B。Gateway 驗證不了 object ownership，WAF 抓不到合法 request 裡換掉的 invoice_id——BOLA 年年居 OWASP API Top 10 首位。
- **落點二，進來的形狀用 allowlist 管**：DTO 只列舉 writable fields、接受小型 request 型別並強制商業上限，永不直接綁定或序列化 ORM/DB models，防 mass assignment 寫入 is_admin。安全設計就是決定請求被允許說什麼——邊界同時是安全邊界。
- **落點三，認證與設定不留方便的後門**：JWT 驗證全開（issuer、audience、lifetime、signing key，時鐘偏差收緊），不為了「讓它能跑」關掉 audience 驗證；登入 endpoint 限流。CORS 限定實際來源與方法，Swagger 與例外頁只在開發環境，HSTS 開啟，密鑰不進版控、密碼用框架的 hasher 不自製。開發期的方便設定沒有到期日，就變成正式環境的入口（同筆記 05 的捷徑債務）。
- **落點四，失敗時 fail closed**：權限檢查出錯就記錄並拒絕，不 catch 之後放行；錯誤回應走一致格式（接第 3 段 RFC 9457）、不洩漏 stack trace 與 existence oracle。東西壞掉時，安全預設是「不」。
- 相依套件當風險盤點：漏洞掃描含傳遞相依、lock file 進版控、CI 鎖定還原、防 typosquatting——你沒寫的程式碼也需要 owner 與期限（筆記 05 的例外登記推到相依層）。
- OAuth 2.1 baseline 現在就做：強制 PKCE、refresh token rotation、拒絕 implicit 與 password flows。W3C Trace Context 從第一天傳播，否則失敗契約無從驗證。
- 誠實講缺口：這套覆蓋授權、設定、供應鏈、密碼學、注入、設計、認證、例外處理；完整性失效與日誌告警（OWASP A08、A09）是另外兩塊，日誌告警接筆記 05 的偵測層，不假裝一張清單全包。

### 6. 收尾：機器消費者與第二層品質（筆記 14 + 13 + 10）
- 下一個消費者是 agent：會積極重試、依結構化回應推理。所以錯誤格式、限流 headers、冪等鍵不是禮貌，是機器行為的控制面。
- 不建第二個後端：一份 canonical OpenAPI，透過 stateless MCP 暴露挑選過的 intent-aligned tools（如 orders.get_support_context），相同 rate limits、auth、audit trails；agent 有自己的 OAuth client 身分，scopes 為 agent 與 user 權限的嚴格交集。
- 用筆記 13 收束：agent 寫多數程式碼時，第一層 clean code（命名、小函式）agent 做得無可挑剔，品質移到第二層——邊界、假設、狀態、失敗語意必須寫進 spec 與契約，否則 agent 只會把錯誤的慣例複製得更整齊（筆記 13 第 6 點：重複顯示現況，不證明應該存在）。

## 面試官追問地雷

| 追問 | 不要這樣答 | 這樣答 |
|---|---|---|
| REST、gRPC、GraphQL 怎麼選？ | 「GraphQL 最彈性，全部用它」 | 「依邊界選：公開 REST 借 HTTP caching，內部 ConnectRPC 拿型別安全，GraphQL 只在多端形狀差異夠大時付 N+1 與 query depth 的治理成本。每個協定只是把複雜度移到不同位置。」 |
| 冪等鍵回 409 還是 422？ | 「409 就好」 | 「重點不是 status code，是 client 分不分得清。domain validation 已用 409/422，冪等衝突要用 problem type 區分（如 idempotency-key-reused），並回放原始回應。」 |
| 為什麼不用 offset 分頁？ | 「offset 效能差，禁用」 | 「預設 cursor，因為 offset 掃描丟棄列且寫入下有 duplicates/gaps；但需要真實跳頁的後台列表 offset 仍是唯一選擇，先問 Access 與 Stability 再決定。」 |
| 錯誤訊息該多詳細？ | 「越詳細越好，方便除錯」 | 「對程式穩定、對人類清楚、對攻擊者不洩漏：RFC 9457 以 type URI 分支，不區分 not found 與他人資源，避免 existence oracle；stack trace 永不外洩。」 |
| QUERY 這麼新，敢用嗎？ | 「標準出來了就用」 | 「語意正確，但生態未熟：推行期雙路由保留 POST fallback、cache key 含 body、監控 preflight failures。先驗證 code generator 與 WAF 支援再切。」 |
| 為 agent 建一組專用 API？ | 「建，agent 需求不同」 | 「不建第二個後端：同一份 OpenAPI 透過 stateless MCP 暴露 intent-aligned tools，相同 auth 與限流，agent 用自己的身分與權限交集。另建後端維護翻倍、多一個 attack surface。」 |
| Gateway 有做驗證，BOLA 還要管？ | 「gateway 擋就好」 | 「gateway 驗證不了物件所有權。WAF 抓不到合法 request 換 invoice_id；每個查詢以 tenant 與 owner 限縮、DTO allowlist、A/B 存取測試缺一不可。」 |
| 權限檢查的下游服務掛了，先放行還是先擋？ | 「先放行，別影響使用者體驗」 | 「fail closed：記錄並拒絕。放行等於把可用性問題變成授權漏洞，而且沒人會回頭關掉它——這正是捷徑債務。真要降級，也要明說降到哪一層、誰核准、何時到期。」 |
| CORS 全開有什麼關係？反正有 token。 | 「有 token 就安全，CORS 只是瀏覽器擋」 | 「CORS 全開加憑證模式時，任何網站都能帶著使用者的憑證讀回應；就算只用 bearer token，全開也把攻擊面和誤設定一起放大。限定實際來源與方法是幾行設定，代價接近零，不做是預設值站錯邊。」 |

## 10 分鐘 rehearsal 流程

1. 計時講一次 90 秒版，錄下來聽有沒有把三個數字講順（5 分鐘 replay 窗口、OFFSET 100,000、RateLimit 42 秒重置）。
2. 計時講一次 5 分鐘版，每段只講一句結論＋一個機制。
3. 隨機抽上表兩題，練習「先講不保證什麼，再講怎麼做」。
4. 跟付款稿對接一次：本稿第 3 段的冪等鍵就是付款稿第 4 段的 API 層——面試被追問付款情境時，兩稿互相引用；跟擴展稿對接一次：第 2 段的 HTTP caching 正是擴展稿第 3 段快取漏斗的入口。

## 三稿對照（面試現場分流）

| 題目 | 開場句 | 主力段落 |
|---|---|---|
| 付款／交易正確性 | 先定不變量，再畫交易邊界 | 付款稿第 1、4 段＋本稿第 3 段冪等鍵 |
| 擴展／高流量 | 先反問請求在做什麼，再算兩筆帳 | 擴展稿第 2、3 段＋本稿第 2 段 caching |
| API 設計／合約演進 | 先看第二個問題：合約守不守得住 | 本稿第 1、3、4 段＋筆記 13 四問收尾 |

## 對應筆記與誠實提醒

- 筆記 12 資深的七個訊號、13 Clean Code 第二層、14 Senior 怎麼設計 API、19 ASP.NET API 的 8 個 OWASP 錯誤，皆在 Medium 筆記庫；串連引用筆記 01（分頁）、02（冪等與對帳）、03（邊界）、05（基礎設施捷徑債務）、07（可逆性）、10（AI 時代的 Staff）。
- 筆記 14 文中多處引用 2026 年的規格狀態（RFC 10008、MCP 2026-07-28 改版、Idempotency-Key draft-09）：引用時留意時效性，面試講「依邊界選、用標準 headers、推行期保留 fallback」比背規格編號穩。
- Security 群集三層齊備（05／14／19）；三份口述稿機制上無已知缺口，剩下的是練習節奏由你決定。
