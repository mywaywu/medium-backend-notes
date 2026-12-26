# AI 時代的 Staff：知識與資料基礎設施 — 5 分鐘口述稿（筆記 10＋20–21＋24–27）

> 前三份口述稿收在筆記 19：付款（01–04）、擴展（07–11）、API 設計（12–14＋19）。
> 12/24–12/25 你連續收了筆記 20（軟體工廠）、21（第二大腦）、24（Lakebase）、
> 25（Ontology）、26（OKF）、27（資料工程 9 技術）——這六篇其實是同一題：
> 當 agent 寫程式、也讀你的知識、也操作你的資料庫時，Staff 的工作移到哪裡。
> 這份把六篇排成第四條答題鏈。不是新彙整，是把你已有的結論串成講得出來的順序。

## 一句話主線（開場先講這句）

「AI 時代 Staff 的工作不是編排 agent——編排正是工廠在自動化的那一層。
我做的是設計 agent 腳下的 substrate：決策理由有沒有被寫下來、知識有沒有
owner 與新鮮度、語意有沒有邊界、資料格式開不開放。程式是 agent 產的，
substrate 的品質決定它產得對不對。」

這句同時用了筆記 20 的「編排不是護城河」、筆記 25 的
「thinner agents on a smarter substrate」、筆記 26 的「知識是基礎設施」。

## 90 秒精簡版

「先講誠實版：軟體工廠連編排都包了，『改做 agent 編排』只是搬到下一個
會被自動化的位置，headcount 會不會縮我不知道、沒人能可靠預測。我押注的
價值在兩種知識：deep knowledge 是知道 agent 何時自信地答錯——最典型是它
用局部最佳推翻當初因預算或合規選的次佳方案，因為決策理由沒寫下來，
測試與 review 都攔不住；wide knowledge 是把方案接上業務流程、成本與
失敗模式，判斷這是不是對的方案。所以我把力氣放在 substrate：知識用
Markdown 加 YAML frontmatter 進 Git，owner、status、last_reviewed、
sensitivity 必填，CI 驗證，wiki 只當呈現層；語意層用 ontology 連業務詞彙
到技術實體，每條邊帶 source 與 confidence，推論事實和明說事實分開、
匹配弱先問不猜，而且先凍結問題集量測有圖沒圖的差異，不靠信仰；資料層
選開放格式——Parquet、Arrow、Iceberg——儲存運算解耦，成本是搬家不是消失，
規模先問數字，中小資料 DuckDB 單機就夠，不必多養一套系統。格式不產生
真相，metadata 也不保證正確，它們只讓過期、無主、敏感的東西變得可見
可擋——這正是 Staff 的邊界工作。」

## 5 分鐘完整版

### 1. 先承認不確定：編排不是護城河（筆記 20＋10）

- 筆記 10 回答「AI 寫程式時 Staff 做什麼」；筆記 20 是它的極端追問：
  工廠連需求拆解、編排、部署監控都包了，還剩什麼？
- 不要答「我來編排 agent」——那正是工廠在自動化的那一層，
  押注任何單一「下一個位置」都重蹈覆轍。
- 誠實講 headcount：十人團隊在成熟工廠下可能四人就夠，
  也可能留十人做多得多的產品，結果取決於經濟學與組織選擇。
  假裝「工程師永遠不會被取代」反而顯得沒想清楚。
- 最弱環節會移動：coding 快十倍，需求理解、資料存取核准、
  採用率沒跟上，整體交付幾乎沒快。評估 AI 導入看整條鏈，不看產出量。

### 2. Deep／wide 兩種知識（筆記 20＋07＋12）

- **Deep**：懂方案為什麼成立。經典場景——團隊因預算刻意選次佳的
  Option B，幾個月後 agent 建議改回 Option A，程式能跑、測試全過、
  review agent 沒意見，但架構上是錯的，因為它不知道當初為什麼。
  這是筆記 04 靜默失效的 AI 版：失敗不在程式，在理由遺失。
- 解法是把理由寫進 substrate：ADR 寫被否決的選項與理由，
  讓 agent 與新人都不會用局部最佳推翻全域取捨（筆記 07 決策紀錄）。
- **Wide**：懂這是不是對的方案。客戶說要做 AI agent，真正的問題
  可能是業務流程、系統整合、安全要求、能不能產生可衡量的價值。
- 一句話收：deep 讓你攔下 agent 自信的錯誤，wide 讓你不做錯的東西。

### 3. 知識層：檔案版先行，治理跟上（筆記 21＋26）

- 個人／小團隊版（筆記 21）：狀態就是 Git repo 裡的 `.md` 檔，
  純文字可 grep、可 diff、可攜帶、任何 agent 都能讀；
  skills 與分工也寫成文字檔。魔法不在概念，在純文字。
- 組織版（筆記 26 OKF）：同一個哲學加治理層——frontmatter 帶
  `id / type / status / owners / last_reviewed / sensitivity / related`，
  一個檔案同時給人讀、給 Git 版控、給機器解析。
- metadata 讓檢索可治理：RAG 能過濾敏感與過期、優先已審核、
  用穩定 ID 引用；沒 owner 的頁面會變成謠言，owner 必填就可強制。
- 落地順序：選一個高價值窄領域 → 最小 schema
  （title/type/owners/status/last_reviewed）→ 模板 → Git →
  CI 驗證 → 索引 → 維護習慣。Wiki 當呈現層，OKF 當 canonical。
- 誠實講邊界：格式不產生真相；metadata 太多會官僚化；
  太容易被索引，sensitivity 分類必須認真（接筆記 19 預設站在安全那邊）。

### 4. 語意層：ontology 是邊界，不是裝飾（筆記 25）

- 事實住知識圖譜，詞彙與規則住 ontology。業務 ontology（人說的
  checkout）經 `MAPS_TO` 連到技術 ontology（schemas、IDs、repos、tables），
  execution traces 是自我學習訊號。
- 每條邊帶 `source / createdBy / confidence / validFrom`——
  provenance 寫進資料，和 OKF frontmatter 是同一個想法。
- 推論是雙面刃：推論事實與明說事實分開標記，匹配弱先問、不要猜。
  「你的老樣子？」勝過自信地給錯的。
- 維護是持續成本：webhooks＋夜間 reconcile「會很貴」，
  沒有 owner 的 ontology 會 drift 成另一份過期文件。
- 先量測再宣稱：凍結問題集當 baseline，比較有圖／沒圖的答案差異。
  沒有 baseline 的語意層是信仰。

### 5. 資料層：解耦與開放，成本搬家不消失（筆記 27＋24）

- 九種技術（DataFrame、Parquet、Spark、Airflow、object storage、
  cloud warehouse、Arrow、Iceberg、DuckDB）共同主題是解耦與開放：
  把廠商私有或自己維運的東西變成 commodity。
- 開放格式的護城河是生態與可攜性，不是單點效能：
  Parquet 選 3 欄不讀 15 欄、Arrow 交換免序列化、
  Iceberg 在 lake 上疊 metadata 層拿 ACID 與 time travel。
- Lakebase（筆記 24）是同一主線的 OLTP 版：WAL 翻轉為資料庫本身，
  歷史完整保留在 object storage，branch 變成指標操作——
  為 agent 的大量短命 sandbox 而設計。效能數字是廠商宣稱，未獨立驗證，
  面試講機制不背數字。
- 規模判斷先問數字（筆記 07）：中小資料才是主流，DuckDB 單機嵌入
  就夠時，多養一套分散式系統是買維運負擔。dbt 是結果還是創新可爭論，
  重點是 ELT＋SQL 轉換讓 SQL 維護品質變成團隊級議題（筆記 23）。
- 每種「改變」都是成本搬家：object storage 省維運付 egress、
  warehouse 省機房付用量、open table format 省 lock-in 付自管 metadata。

### 6. 收尾：substrate 是 Staff 的邊界工作（筆記 10＋12）

- 三層 substrate 一句話：知識層管「什麼是真的、誰負責、多新」，
  語意層管「詞彙怎麼對到系統」，資料層管「格式開不開放、成本搬去哪」。
- 這正是筆記 12「真相住在哪」的放大版：source_of_truth 明寫、
  canonical 與草稿分開、沒 owner 的東西不進 agent 的脈絡。
- 收束句：「agent 會越來越強，我不跟它比產出；我設計它腳下的
  substrate，讓它用的是有 owner、未過期、語意對齊、格式開放的東西——
  判斷寫進基礎設施，而不是只留在我腦袋裡。」

## 面試官追問地雷

| 追問 | 不要這樣答 | 這樣答 |
|---|---|---|
| AI 都能寫程式了，Staff 還剩什麼？ | 「我來編排 agent」 | 「編排正是工廠在自動化的那一層。我押注 deep／wide 兩種知識與 substrate 設計：攔下 agent 自信的錯誤、判斷是不是對的方案、讓知識與資料可治理。headcount 會不會縮我誠實說不知道。」 |
| 為什麼不用向量資料庫就好，還要檔案與 frontmatter？ | 「檔案比較潮」 | 「向量索引是檢索層，不是 canonical。檔案加 frontmatter 給 owner、status、last_reviewed、sensitivity，CI 可驗證、PR 可 review；索引從 canonical 產生，過期與敏感在進索引前就可擋。」 |
| Ontology 會不會過度設計？ | 「agent 都需要 ontology」 | 「先從 10–20 個真問題開始，凍結問題集量測有圖沒圖的差異；沒量到改善就不建。建了就要有 owner 與 reconcile 預算，否則它 drift 成過期文件，比沒有更糟。」 |
| 推論錯了怎麼辦？ | 「模型會越來越準」 | 「推論事實與明說事實分開標記，邊上帶 source 與 confidence；匹配弱先問不猜。準確率是模型的事，可不可見、可不可擋是 substrate 的事。」 |
| DuckDB 還是 Snowflake／Databricks？ | 「上雲倉庫比較正規」 | 「先問資料多大、查詢型態、團隊規模。中小資料 DuckDB 單機嵌入就夠；大到塞不進記憶體、要多人並發治理，才付 warehouse 的用量與維運。規模判斷先於工具選擇。」 |
| Lakebase 這種新資料庫敢用嗎？ | 「Databricks 出的，應該沒問題」 | 「機制我講得出：WAL 即資料庫、object storage 存不可變歷史、branch 是指標操作，為 agent sandbox 而生。效能是廠商宣稱未獨立驗證，我會先在非核心路徑試 branch 工作流，核心 OLTP 等證據。」 |
| 知識庫沒人維護怎麼辦？ | 「規定大家要更新」 | 「最小 schema 先行，owner 與 last_reviewed 必填，CI 擋缺欄位，過期自動可見；選一個窄領域證明價值再擴。維護習慣是設計出來的，不是宣導出來的。」 |

## 今天 digest 的四個現成插槽（尚未深入彙整，僅 digest 層級）

2026-12-26 digest 剛好全是這條主線的續集，之後選了哪篇就插進對應段落：

- 「DuckDB 挑戰 Databricks 與 Snowflake」（預覽＋延伸）→ 第 5 段：
  單機何時不夠、延伸執行模型 vs 換引擎的取捨。
- 「一億列比 PostgreSQL、DuckDB、ClickHouse」（免費全文）→ 第 5 段：
  規模門檻的實測數字（約一千萬列以下不必多養一套）。
- 「別再預設 Medallion 架構」（免費全文）→ 第 5 段：
  分層是 pattern 不是架構，ingestion／intermediate／data mart 的補層判斷。
- 「不該自己建的 Ontology 清單」（免費全文）→ 第 4 段：
  成熟領域先取標準 slice（SNOMED、FIBO、GS1）再延伸，curation 是持續成本。

## 四稿對照（面試現場分流）

| 題目 | 開場句 | 主力段落 |
|---|---|---|
| 付款／交易正確性 | 先定不變量，再畫交易邊界 | 付款稿第 1、4 段 |
| 擴展／高流量 | 先反問請求在做什麼，再算兩筆帳 | 擴展稿第 2、3 段 |
| API 設計／合約演進 | 先看第二個問題：合約守不守得住 | API 稿第 1、3、4 段 |
| AI 時代 Staff／知識與資料基礎設施 | 不跟 agent 比產出，設計它腳下的 substrate | 本稿第 1、3、5 段 |

## 對應筆記與誠實提醒

- 筆記 10 AI 寫程式時 Staff 做什麼、20 軟體工廠、21 第二大腦、
  24 Lakebase、25 Ontology、26 OKF、27 資料工程 9 技術；
  串連引用筆記 04（靜默失效）、07（決策紀錄與規模判斷）、
  12（真相住在哪）、19（sensitivity 預設）、23（SQL 維護）。
- 筆記 24 效能數字為廠商宣稱未獨立驗證；筆記 27 的九種是作者個人清單、
  dbt 定位可爭論；筆記 20 對 headcount 明說沒有答案——
  這三處的誠實標記本身就是答題的一部分，不要講成定論。
- 今天 digest 四篇只到 digest 彙整層級，未深入彙整前不要當筆記引用。
