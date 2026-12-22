# 筆記 19：ASP.NET API 的 8 個 OWASP 錯誤（2026-12-22 深入彙整）

原文：8 OWASP Mistakes I See in ASP.NET Core APIs（Bharat Chandera，4 分鐘，2026-12-12）
付費狀態：會員限定，2026-12-22 當日免費開放（頁面標示「This one's on us」），已讀完整篇。
連結：https://medium.com/@bharat.chandera/8-owasp-mistakes-i-see-in-asp-net-core-apis-edacbc1f7da7
來源：2026-12-22 每日 digest 入選第 3 篇。

### 一句話結論
這八個錯誤沒有一個需要資安學位才能修，共同形狀是「預設值站在方便那邊」：預設放行、預設全開、預設信任、失敗時預設通過。修法也同構——把預設翻到安全那邊（deny by default、fail closed、allowlist、參數化），讓漏寫一行程式的後果是「被擋下」而不是「被攻破」。這正是筆記庫 Security 群集缺的那一層：筆記 05 講基礎設施的捷徑債務，筆記 14 講 BOLA 的合約面，這篇補上應用程式碼層的預設值清單。

### 文章在解決什麼問題
OWASP Top 10 在 2026 年更新（第八版），新增 Software Supply Chain Failures 與 Mishandling of Exceptional Conditions 兩類，SSRF 併入 Broken Access Control。作者把新清單對照自己在 ASP.NET Core API 裡反覆看到的八個錯誤，逐一給修法，最後附一個 15 分鐘自我稽核，並明說有兩類（A08 完整性失效、A09 日誌與告警失效）本文未涵蓋。

### 重點拆解

**一、已認證但未授權（A01 Broken Access Control）**。經典 BOLA：任何登入使用者改一下 ID 就能讀別人的紀錄。修法兩層：查詢條件限定在呼叫者本人（以身分宣告比對資源的擁有者，查不到回 NotFound，不洩漏存在性）；並把全域預設改為 deny by default——用 fallback policy 要求已認證，漏加授權屬性時 endpoint 是被擋下，而不是被暴露。

**二、安全設定錯誤（A02）**。CORS 不要來源、標頭、方法全開，限定到實際的前端來源與需要的方法。另外三項：開發者例外頁與 Swagger UI 只在 Development 環境開啟、啟用 HSTS、不留預設或範例憑證。形狀與筆記 05 的 privileged container 相同：開發期的方便設定沒有到期日，就變成正式環境的入口。

**三、盲目信任相依套件（A03 Software Supply Chain Failures，2026 新增）**。API 大部分是別人的程式碼，應當風險看待：掃描已知漏洞（含傳遞相依）、開啟套件稽核、提交 lock file、CI 以鎖定模式還原確保建置可重現；安裝新套件前核對名稱拼字，防 typosquatting。這是把筆記 05「例外要有 owner 與 expiry」推到相依層：你沒寫的程式碼，也需要盤點與期限。

**四、自製密碼學與密鑰進版控（A04 Cryptographic Failures）**。密碼不能用 MD5、SHA-1 或裸 SHA-256 雜湊，改用框架內建的 PasswordHasher（處理 salt 與 work factor）。密鑰不要放進版控的設定檔：本機用 user-secrets，正式環境用環境變數或 key vault。原則是密碼學不要自己發明，密鑰不要跟程式碼住在一起。

**五、Injection（A05）**。不要把字串串接進 SQL；用 ORM 的參數化查詢讓插值自動變參數，手寫查詢時傳參數物件而不是組字串。這條與筆記 06 的 SQL 形狀同源：查詢的形狀固定、值永遠是參數，注入就沒有入口。

**六、直接綁定到實體（A06 Insecure Design）**。endpoint 若直接接受資料庫實體，client 可以設定你不想暴露的欄位（如 IsAdmin、Price）——mass assignment。修法是接受小型 request 型別，只含允許的欄位，自行映射並強制商業上限。作者的定義值得記：安全設計就是決定請求被允許說什麼。這與筆記 14 的 DTO allowlist、以及 12-20 digest 的「JPA Entity 不要直接回 API」是同一條邊界的兩面：出去的形狀要管，進來的形狀也要管。

**七、弱認證設定（A07 Authentication Failures）**。JWT 驗證應全開：issuer、audience、lifetime、signing key 都驗，時鐘偏差收緊；作者仍常見有人把 audience 驗證關掉「讓它能跑」。另外登入 endpoint 要限流（固定視窗、每分鐘數次）。「關掉驗證讓它能跑」是筆記 05 捷徑債務的程式碼版：當下省十分鐘，之後沒人記得要打開。

**八、失敗時放行並洩漏細節（A10 Mishandling of Exceptional Conditions，2026 新增）**。反例：權限檢查丟例外，catch 之後放行。修法是 fail closed——記錄錯誤並拒絕；錯誤回應走一致、安全的格式，不外洩 stack trace。配圖的標語是這一節的總結：東西壞掉時，安全預設是「不」。這也接筆記 14 的錯誤契約：不洩漏 existence oracle，本質上是同一條 fail-closed 原則用在錯誤訊息上。

### 15 分鐘自我稽核（照原文範圍整理）
1. 隨機挑一個以 ID 查資源的 endpoint，換成別人的 ID 試——查得到就是 BOLA。
2. 全域授權預設是不是 deny by default？漏加屬性的 endpoint 會怎樣？
3. CORS 設定有沒有全開？Swagger 與例外頁在正式環境開著嗎？
4. 跑一次相依漏洞掃描（含傳遞相依）；lock file 有進版控、CI 有鎖定還原嗎？
5. 版控裡搜尋密鑰與連線字串；密碼雜湊用的是不是框架的 PasswordHasher？
6. 搜尋字串串接的 SQL；endpoint 有沒有直接綁定實體？
7. JWT 驗證四項是否全開？登入 endpoint 有限流嗎？
8. 搜尋 catch 之後放行的權限檢查；錯誤回應有沒有洩漏 stack trace？
未涵蓋（原文明說）：A08 完整性失效、A09 日誌與告警失效——後者作者另文談過，是這份清單已知的缺口。

### 面試或實務角度
- 這篇補的是 Security 群集的中間層：筆記 05 是基礎設施（etcd、privileged、SA 權限），筆記 14 是合約面（BOLA、DTO allowlist、agent 最小權限），本篇是程式碼層的預設值。三層合起來的答法：邊界防禦（WAF、gateway）擋不住已登入使用者的 ID 替換，所以授權要在物件層、預設要 deny、失敗要 closed。
- 「預設值站在哪邊」是可遷移的判斷框架，接筆記 12 的資深訊號與筆記 13 的第二層：junior 問「這個功能怎麼開」，senior 問「漏寫這行時，系統預設發生什麼」。八個錯誤裡有六個是預設值問題（放行、全開、信任套件、裸雜湊、直接綁定、關驗證、失敗放行），面試講這個形狀比背八條清單有力。
- API 設計口述稿第 5 段（BOLA 安全）可以直接擴充：原本講查詢限縮與 DTO allowlist，現在補上 deny by default 的 fallback policy、fail closed、JWT 全驗與登入限流，安全段從「兩個機制」變成「一條原則（預設站在安全邊）加四個落點」。
- 地雷：把清單講成 ASP.NET 專屬（八條裡只有 API 名稱是 .NET 的，形狀在 Java/Spring 完全對應：fallback policy 對應 SecurityFilterChain 預設、PasswordHasher 對應 BCryptPasswordEncoder、參數化對應 PreparedStatement）；宣稱涵蓋完整 OWASP（原文自承缺 A08、A09）；把 CORS 全開講成小事（它與憑證模式組合時是實質入口）。

### 面試答題句型（Security 版）
「我看 API 安全先看預設值站在哪邊。授權預設 deny，漏加屬性是被擋下不是被暴露；查詢永遠以呼叫者限縮，改 ID 讀不到別人的資料，查不到回 NotFound 不洩漏存在性。進來的形狀用小型 request 型別管住，client 說不了它不該說的欄位；出去的錯誤走一致格式、不洩漏細節。認證驗證全開、登入限流；相依套件當風險盤點，lock file 加 CI 鎖定還原。最重要的是失敗時 fail closed：權限檢查出錯就拒絕並記錄，不 catch 之後放行。基礎設施層我再疊上最小權限的 service account 與例外登記 owner 和到期日——三層的共同原則只有一句：漏寫一行程式的後果，應該是被擋下，不是被攻破。」

### 付費狀態與可讀範圍
會員限定，2026-12-22 當日免費開放，已讀完整篇（八節與 15 分鐘稽核結尾），無不可讀部分。免費開放為當日狀態，之後可能回到會員限定。
