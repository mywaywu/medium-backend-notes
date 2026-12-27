# AI 時代的 Staff：知識與資料基礎設施 — 5 分鐘口述稿（筆記 10＋20–21＋24–32）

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
規模先問數字，中小資料 DuckDB 單機就夠，不必多養一套系統。架構也一樣：先拆四個問題——放哪裡、怎麼移動、塑形成什麼、誰負責——語意先定義，Medallion 是 pattern 不是架構，ontology 先查領域標準取 slice 再延伸。預設答案之前，先問問題、查既有共識。格式不產生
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

### 4. 語意層：ontology 是邊界，不是裝飾（筆記 25＋29）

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
- 先別建，查標準（筆記 29）：醫療有 SNOMED CT（50+ 國）與 ICD-11
  （WHO，靠映射相連不合併）、金融有 FIBO（約 2,446 類）、供應鏈組裝
  GS1 EPCIS＋SCOR＋PROV。自己重建 Patient 與 Diagnosis 不是工藝，是重工。
  實務是混合式：取需要的 slice、保留標準識別碼、延伸自己獨有的部分；
  「標準太大」不是自建理由——2,446 類只需 40 類，解法是 curated slice。
  自建只在三種情況：領域真新穎或狹窄、需要的概念真的不存在、
  封閉系統求快且圖不出牆。重用不免費：curation、mapping、fit 是持續
  成本，錯誤映射比沒有更糟——和過期文件被當真相是同一種錯（接筆記 26）。
  一句話收：「標準讓你 interoperable，延伸讓你 interesting；agent 站在
  共識上推理，還是站在上個 sprint 有人發明的 schema 上推理——後者是 vibes。」

### 5. 資料層：解耦與開放，成本搬家不消失（筆記 27＋24＋28＋30＋31＋32）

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
- 先給地圖，再給詞彙（筆記 31＋32）：十種架構不是十個互斥選項，
  是四個問題的答案——放哪裡（warehouse／lake／lakehouse）、怎麼移動
  （Lambda／Kappa／CDC＋事件）、塑形（star schema／Data Vault 2.0）、
  誰負責（data mesh／data fabric）。八種面試詞彙（Medallion、Lambda、
  Kappa、Data Lake、Lakehouse、Event-Driven、CDC、Modern Data Platform）
  是這張地圖的常用名詞，時間有限先精通 Medallion、Lambda、Kappa、CDC
  與 Modern Platform。第一步永遠是語意：一列代表什麼、要數的是什麼、
  grain 與時間語意定義清楚。訂單日誌兩列（下單、付款）共用 order ID，
  答案是一筆訂單、金額只數一次——口徑錯了，把資料從 warehouse 搬到
  lakehouse 修不好。移動層看延遲與準確：Lambda 雙路徑去重不好總額就
  翻倍，Kappa 靠重播日誌修正邏輯（受保留期限制），CDC 只送 delta、
  消費端必須冪等，專門事件用 transactional outbox。決策順序：語意先行
  → 需求定選型 → 批判檢查 → 增量演進（從 orders table＋排程查詢開始，
  需求長出來再加 CDC、star schema、ownership 與 lineage；驗收永遠是
  總額對不對）。
- 分層是 pattern，不是架構（筆記 28）：Bronze／Silver／Gold 只是依精煉
  程度分層的 design pattern，真正的架構問題它一個都沒回答：重跑是否
  idempotent、semantic model 用 import 還是 direct lake、中間步驟要不要
  materialize。實務常需要三層之外：ingestion 落地（重建不必再打來源 API，
  不被 rate limit 與 downtime 綁架——與 outbox 同構）；intermediate 共用
  重運算（dbt ephemeral 避免表膨脹）；data mart 承接部門客製、不污染共用
  Gold 這個 single source of truth。Gold 甚至不必是實體表：semantic model
  或自動 CSV 報表就能扮演，除非重複、安全或稽核要求它落地。消費者在哪裡
  最高效，就讓他在哪裡算。Medallion 在三篇中的位置一致：必學詞彙（32）、
  十個決策之一（31）、批判預設套用（28）——理解它、用它，但不把它當答案。
  面試先講 idempotency、materialization、消費者形狀，再講分層。
- 規模門檻有實測數字了（筆記 30）：決策變數是「表相對記憶體多大、人期待
  多快」，不是列數本身。同機實測（4 核、8 GB）：約 1,000 萬列以下，調校後
  PostgreSQL 多數查詢 1–2.6 秒，多養一套分析系統只換來快一秒；表塞不進
  記憶體後，欄式引擎不是最佳化，是互動查詢的前提。一億列時欄式分析查詢快
  20–230 倍、儲存約七分之一（只讀需要的欄＋壓縮塞進記憶體）；但 PostgreSQL
  單列操作全勝，也是唯一能在記憶體上限內算完 exact percentile 的
  （sort to disk）。架構答案：不要取代 PostgreSQL——它當 system of record，
  報表表複製到 DuckDB／ClickHouse。便宜的第一招先試 expression statistics，
  再碰伺服器設定。誠實邊界：單機單 client、未測並發與多節點、4 GB 上限是
  作者自選，全套只跑一次。講門檻與方法，不背倍數。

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
| 資料架構怎麼選？ | 背十種名詞逐一介紹 | 「先拆四個問題：放哪裡、怎麼移動、塑形、誰負責。第一步定義語意——一列代表什麼、grain 是什麼，口徑錯換任何架構都修不好。再依延遲、準確、重處理選 Lambda／Kappa／CDC，最小可用開始增量演進，驗收看總額。」 |
| Lakehouse 怎麼分層？ | 「Bronze／Silver／Gold 三層」 | 「那是 pattern 不是架構。先答重跑 idempotent 嗎、中間步驟 materialize 嗎、消費者在哪裡算；實務常另需 ingestion 落地、intermediate 共用重運算、data mart 隔離部門客製，Gold 可以由 semantic model 扮演。」 |
| Ontology 自己建還是用標準的？ | 「自己建比較乾淨」 | 「先查領域標準：醫療 SNOMED、金融 FIBO 已有數十年治理。混合式取 slice、保留標準 ID、延伸獨有部分；自建只在領域新穎、概念不存在或封閉系統。重用也有 curation 與 mapping 成本，錯誤映射比沒有更糟。」 |
| 要不要加一套分析資料庫？ | 「報表慢就上 ClickHouse」 | 「先量表相對記憶體：約一千萬列以下調校加 expression statistics 就夠；塞不進記憶體後把報表表複製到欄式引擎，PostgreSQL 繼續當 system of record。門檻是記憶體，不是列數。」 |

## 四稿對照（面試現場分流）

| 題目 | 開場句 | 主力段落 |
|---|---|---|
| 付款／交易正確性 | 先定不變量，再畫交易邊界 | 付款稿第 1、4 段 |
| 擴展／高流量 | 先反問請求在做什麼，再算兩筆帳 | 擴展稿第 2、3 段 |
| API 設計／合約演進 | 先看第二個問題：合約守不守得住 | API 稿第 1、3、4 段 |
| AI 時代 Staff／知識與資料基礎設施 | 不跟 agent 比產出，設計它腳下的 substrate | 本稿第 1、3、5 段 |

## 對應筆記與誠實提醒

- 筆記 10 AI 寫程式時 Staff 做什麼、20 軟體工廠、21 第二大腦、
  24 Lakebase、25 Ontology、26 OKF、27 資料工程 9 技術、28 別再預設
  Medallion、29 Ontology 清單、30 一億列實測、31 10 種資料架構、
  32 8 種資料架構；
  串連引用筆記 04（靜默失效）、07（決策紀錄與規模判斷）、
  12（真相住在哪）、19（sensitivity 預設）、23（SQL 維護）。
- 筆記 24 效能數字為廠商宣稱未獨立驗證；筆記 27 的九種是作者個人清單、
  dbt 定位可爭論；筆記 20 對 headcount 明說沒有答案——
  這三處的誠實標記本身就是答題的一部分，不要講成定論。
- 筆記 28 的補層是作者實務判斷，不是標準；筆記 29 的標準清單以醫療／
  金融／供應鏈為主，其他領域要自己查；筆記 30 是單機實測，倍數換硬體
  就換，門檻邏輯才可攜；筆記 31 的十種是教學地圖、32 的八種是面試
  詞彙，兩者都不是「照著建」的清單，Lakehouse「消除取捨」的說法要
  打折——成本搬家不消失（筆記 27）。
- 「DuckDB 挑戰 Databricks 與 Snowflake」仍未深入彙整（預覽＋延伸），
  不要當筆記引用。
