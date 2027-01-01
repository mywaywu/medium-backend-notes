# 筆記 38：什麼是 Data Product？

- 日期：2027-01-02 深入彙整（2027-01-02 digest 入選）
- 原文：[What Is a Data Product?](https://medium.com/@vutrinh274/what-is-a-data-product-bac9b4bbe59b)（Vu Trinh，11 min）
- 付費狀態：會員限定，作者提供免費連結（已讀免費全文）
- 作者曾公開分享閱讀連結（連結未收錄於公開版）

## 一句話結論

Data product 不是一張表或一個 dashboard 的別名，而是「有 owner、有 interface、有承諾」的資料單位：把 ownership 推回最懂業務的 domain team，再用 data contract 把每個 port 的承諾變成可驗證的檢查。定義本身不產生信任，驗證機制才產生。

## 文章在解決什麼問題

作者自承沒實作過 data product，本文是研究整理＋想像實作，讀的時候要把「定義史」和「他的推測」分開。問題有三層：

1. **中央資料團隊的黑箱**：所有團隊把資料丟給一個中央團隊，它懂技術、不懂業務；上游 source system 一改，中央團隊和大家一樣，是等下游爆了才知道。
2. **沒有 interface 的資料必爆**：軟體團隊把資料當自己 app 的副產品，改 schema 時零可見度，不知道誰在依賴；catalog 和 monitoring 只能在損壞發生後看到。
3. **先建基礎設施、後發現不合用**：花幾個月建 pipeline 和模型，最後產出跟使用者期待對不上。

## 重點拆解

### 三個定義，三種切法

| 來源 | 年份 | 定義核心 | 在解什麼 |
|---|---|---|---|
| DJ Patil | 2012 | 先 product、後 data；先交付 MVP 給一小群使用者試 | 不要一拿到難題就上最先進的技術，先把問題縮小、接地氣 |
| Zhamak Dehghani（data mesh） | 2019 | 可獨立部署、高內聚的元件：資料＋metadata＋ingest/process/serve/govern 的 code＋跑它的基礎設施，有 owner、有 interface | 中央團隊瓶頸；ownership 推回 domain |
| Chad Sanderson | 2023 前後 | 為業務需求組織的資料元件總和，dashboard 也算；不綁 data mesh 組織模型 | 產品一直壞，因為沒有被強制執行的 interface；contract 是為產品服務的護欄，不是反過來 |

三者的共同祖先都是軟體產品的 playbook：有使用者、有 owner、有 interface、迭代交付。差別在 Patil 講流程紀律、Zhamak 講組織與部署單位、Sanderson 講護欄。

### 標準層：ODPS 描述產品，ODCS 描述承諾

Bitol 同時維護兩個標準（另有一個同名 ODPS，作者明說只談 Bitol 的 Open Data Product Standard）：

- **ODCS（Open Data Contract Standard）**：關於「資料」的承諾——形狀、品質門檻、對消費者的保證。
- **ODPS（Open Data Product Standard）**：高一層——「這東西整體是什麼、誰負責、它站在哪些 contract 後面」。

一個產品可暴露多個 **port**，每個 port 背後一份 ODCS contract（以 contract ID 指向）：

```
Data Product（ODPS：owner、ports 清單）
├─ Input ports      消費什麼（上游承諾）
├─ Output ports     對下游承諾什麼
└─ Management ports 可觀測性、lineage、管理（常被摘要漏掉）
        每個 port → 一份 ODCS contract
```

### 驗證層：定義寫完之後呢？

作者想像的 validation 流程（注意：這段是他的推測，不是某產品的實作紀錄）：

1. **YAML 驗證**：Bitol 的 Data Product CLI／Data Contract CLI 做 create、lint、publish，確認欄位合規；走訪每個 port 取得 contract ID 再逐一驗。
2. **CI 物理驗證**：commit 後 CI 檢查 contract 定義的 schema 與資料品質。
3. **資料流上驗證**：對 live dataset 跑檢查，確認 schema、品質、SLA 真的被滿足；或消費者端自己驗收到的東西。

品質驗證引擎拆成兩件：**rule engine**（存規則、讓人增刪，如 Great Expectations、dbt tests 或自建）＋ **compute engine**（真的掃資料；最好與 transformation 用同一個，避免語法不一致；近即時可用 Spark Streaming／Flink）。少數規則可用 metadata 驗（如 freshness 看更新時間），多數要掃資料，compute 成本要算進去。

### 真正的障礙是文化，不是 YAML

- Enforcement = 更多工作、raw-to-insight 更慢。
- Contract／product 不像 lakehouse、warehouse、ETL 那樣「有形」，很容易變成「被迫做」而不是「想做」。
- 需要大量教育與對齊、牽涉很多人——而牽涉很多人的事永遠難。

## 取捨與地雷

- **定義不產生信任**：寫了 ODPS YAML 但沒有驗證在跑，只是把黑箱換成文件。信任來自 port 承諾被持續檢查。
- **Ownership 推回 domain 的代價**：每個 domain team 都要養資料能力，平台團隊的角色從「代工」變「提供鋪好的路」；小公司或單一產品線可能根本不需要這層組織成本（接筆記 31：先 orders table＋排程查詢，痛了再演進）。
- **Contract 先行還是產品先行**：Sanderson 的立場是 contract 為產品服務；反過來先訂一堆 contract 再找產品，容易變成治理儀式。
- **驗證成本會搬家**：品質檢查要掃資料，compute 與延遲都是真金白銀；檢查太重，團隊就會繞過它。
- **作者經驗邊界**：本文是研究整理，validation engine 是想像；引用時標明這點，別把推測講成業界定論。

## 面試或實務角度

面試被問「什麼是 data product／data mesh」時，考官在考的是你分不分得清三件事：**ownership（誰負責）、interface（承諾長什麼樣）、enforcement（承諾怎麼被驗證）**。只背「domain-oriented、decentralized」是詞彙層；講得出「上游改 schema 時誰先知道、靠什麼機制知道」才是判斷層。

實務落地順序（依本文邏輯）：先挑一個真的常爆的資料介面 → 明確 owner → 寫下 output port 的 contract（schema＋品質＋freshness）→ 在 CI 與資料流上跑驗證 → 再談要不要推廣成產品目錄。不要從全公司 ODPS 模板開始。

## 面試答題句型

> 「Data product 我會定義成有 owner、有 interface、有可驗證承諾的資料單位。Patil 講先產品後資料的紀律，Zhamak 把它變成 data mesh 裡可獨立部署的單位，Sanderson 補上 contract 是護欄。實作上 ODPS 描述產品與 ports、ODCS 描述每個 port 的承諾；但定義不產生信任，信任來自驗證真的在 CI 和資料流上跑。代價是 domain team 要養資料能力、驗證要付 compute 成本，所以我會從一個常爆的介面開始，不會一上來就全公司推模板。」

## 與既有筆記的關係

- 筆記 31／32（資料架構全景／面試覆蓋）：data mesh 是「誰負責」那一組的答案；本篇補上 mesh 裡的單位——data product——到底是什麼。
- 筆記 28（別再預設 Medallion）：分層是精煉程度，data product 是 ownership 與介面，兩者正交，別混為一談。
- 筆記 25／26／29（Ontology／OKF）：語意與格式層解決「資料是什麼意思」，data product 解決「誰保證它對」；格式不產生真相，定義也不產生信任，同一種誠實。
- 筆記 35（CDC）：input port 的承諾若靠 CDC 供數，offset、schema 演進、bootstrap 接縫就是 contract 要寫明的東西。
