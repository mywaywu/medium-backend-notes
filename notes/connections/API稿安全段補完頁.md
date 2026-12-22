# API 稿安全段補完頁（筆記 19 → 口述稿第 5 段）

> 筆記 19 存入後，Security 群集三層齊了（05 基礎設施、14 合約面、19 程式碼層），但 API 設計口述稿第 5 段還停在筆記 14 的版本：查詢限縮＋DTO allowlist 兩個機制。這頁把第 5 段換成筆記 19 的形狀——一條原則（預設值站在安全邊）加四個落點——並附 90 秒版的替換句與兩題新追問。存入時一併修正口述稿文末兩處過期文字（見頁末）。

## 可直接貼入的第 5 段（取代現有第 5 段）

### 5. 安全：預設值站在哪邊（筆記 14 + 19，基礎設施層接筆記 05）
- 一條原則先講：漏寫一行程式的後果，應該是被擋下，不是被攻破。八個常見 OWASP 錯誤裡多數是預設值站在方便那邊——預設放行、CORS 全開、失敗時 catch 後通過。Senior 問的不是「這個功能怎麼開」，是「漏寫這行時系統預設發生什麼」。
- **落點一，授權預設 deny**：全域 fallback policy 要求已認證，漏加授權屬性的 endpoint 被擋下而非被暴露；每個查詢同時以 tenant_id 與 owner_id 限縮、查不到回 NotFound 不洩漏存在性、non-sequential UUIDs、自動化 tests 驗證 A 存取不了 B。Gateway 驗證不了 object ownership，WAF 抓不到合法 request 裡換掉的 invoice_id——BOLA 年年居 OWASP API Top 10 首位。
- **落點二，進來的形狀用 allowlist 管**：DTO 只列舉 writable fields、接受小型 request 型別並強制商業上限，永不直接綁定或序列化 ORM/DB models，防 mass assignment 寫入 is_admin。安全設計就是決定請求被允許說什麼——邊界同時是安全邊界。
- **落點三，認證與設定不留方便的後門**：JWT 驗證全開（issuer、audience、lifetime、signing key，時鐘偏差收緊），不為了「讓它能跑」關掉 audience 驗證；登入 endpoint 限流。CORS 限定實際來源與方法，Swagger 與例外頁只在開發環境，HSTS 開啟，密鑰不進版控、密碼用框架的 hasher 不自製。開發期的方便設定沒有到期日，就變成正式環境的入口（同筆記 05 的捷徑債務）。
- **落點四，失敗時 fail closed**：權限檢查出錯就記錄並拒絕，不 catch 之後放行；錯誤回應走一致格式（接第 3 段 RFC 9457）、不洩漏 stack trace 與 existence oracle。東西壞掉時，安全預設是「不」。
- 相依套件當風險盤點：漏洞掃描含傳遞相依、lock file 進版控、CI 鎖定還原、防 typosquatting——你沒寫的程式碼也需要 owner 與期限（筆記 05 的例外登記推到相依層）。
- OAuth 2.1 baseline 現在就做：強制 PKCE、refresh token rotation、拒絕 implicit 與 password flows。W3C Trace Context 從第一天傳播，否則失敗契約無從驗證。
- 誠實講缺口：這套覆蓋授權、設定、供應鏈、密碼學、注入、設計、認證、例外處理；完整性失效與日誌告警（OWASP A08、A09）是另外兩塊，日誌告警接筆記 05 的偵測層，不假裝一張清單全包。

## 90 秒版替換句

把 90 秒版裡「安全上每個查詢都以 tenant 與 owner 限縮防 BOLA，DTO 用 allowlist 防 mass assignment。」換成：

「安全上我先看預設值站在哪邊：授權預設 deny、查詢以 tenant 與 owner 限縮防 BOLA，DTO 用 allowlist 管進來的形狀，認證驗證全開、登入限流，失敗時 fail closed——漏寫一行的後果是被擋下，不是被攻破。」

## 新增追問地雷（加進追問表）

| 追問 | 不要這樣答 | 這樣答 |
|---|---|---|
| 權限檢查的下游服務掛了，先放行還是先擋？ | 「先放行，別影響使用者體驗」 | 「fail closed：記錄並拒絕。放行等於把可用性問題變成授權漏洞，而且沒人會回頭關掉它——這正是捷徑債務。真要降級，也要明說降到哪一層、誰核准、何時到期。」 |
| CORS 全開有什麼關係？反正有 token。 | 「有 token 就安全，CORS 只是瀏覽器擋」 | 「CORS 全開加憑證模式時，任何網站都能帶著使用者的憑證讀回應；就算只用 bearer token，全開也把攻擊面和誤設定一起放大。限定實際來源與方法是幾行設定，代價接近零，不做是預設值站錯邊。」 |

## 存入時一併修正的過期文字

1. 口述稿標題「（筆記 12–14）」→「（筆記 12–14＋19）」，開頭說明補一句安全段已由筆記 19 擴充。
2. 文末「還缺的一塊」整段已過期（筆記 15、16 皆已存入，擴展稿第 3 段已補完）：改為「Security 群集三層齊備（05／14／19）；三份口述稿機制上無已知缺口，剩下的是練習節奏由你決定。」

## 對應筆記

筆記 19（ASP.NET API 的 8 個 OWASP 錯誤，2026-12-22 全文存入）、14（BOLA 合約面）、05（基礎設施捷徑債務與例外登記）、12（資深訊號：看第二個問題）、13（邊界承載假設）。八條裡只有 API 名稱是 .NET 的，形狀在 Java/Spring 完全對應（fallback policy ↔ SecurityFilterChain 預設、PasswordHasher ↔ BCryptPasswordEncoder、參數化 ↔ PreparedStatement），面試這樣講比背清單穩。
