# 筆記 29：不該自己建的 Ontology 清單（2026-12-26 深入彙整）

原文：The Ontologies You Shouldn't Build Yourself: A Field Guide for Knowledge Graph Builders（Konrad Kaliciński，Neo4j Developer Blog，9 分鐘，2026-07-02）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@akkonrad/the-ontologies-you-shouldnt-build-yourself-a-field-guide-for-knowledge-graph-builders-7088dab7c37c
來源：2026-12-26 每日 digest 入選第 7 篇。

### 一句話結論
建 ontology 之前先問：你的領域是不是已經有一個了？很多領域有數十年委員會工作、正式治理與對外映射的成熟 ontology，自己重建 Patient 與 Diagnosis 不是工藝，是重工。實務解是混合式：取需要的 slice、保留標準識別碼、延伸自己獨有的部分。標準讓你 interoperable，延伸讓你 interesting，分清自己在哪一半是大部分的技能。

### 文章在解決什麼問題
作者先前主張 ontology 是過程不是圖（隨資料生長、不預先凍結），這篇補上另一半：哪些不該自己建。先分清三詞：taxonomy 是階層（is-a 樹）；ontology 加上關係與規則（Fracture affects Bone、連接約束）；knowledge graph 是 ontology 填入真實資料。沒有約定模型，同實體兩個標籤、同事實三種關係型別，圖會漂移成重複噪音。

### 重點拆解

**一、各領域的成熟 ontology**：
| 領域 | 標準 | 治理者 | 用途 |
|---|---|---|---|
| 醫療 | SNOMED CT | SNOMED International，50+ 國 | 臨床術語，數十萬概念，EHR 參考詞彙 |
| 醫療 | ICD-11 | WHO，150+ 國 | 疾病分類、計費、流行病學（SNOMED 之上的分類層，靠映射相連不合併）|
| 醫藥 | MedDRA | ICH（監管者本身）| 不良事件與藥物安全 |
| 醫藥 | RxNorm／UMLS | 美國國家醫學圖書館 | 藥名正規化；UMLS 跨映射 SNOMED/ICD/RxNorm/MedDRA |
| 生物 | Gene Ontology | 學術聯盟，20 年 | 基因功能；2025 中 110 萬+ 實驗支持註解 |
| 金融 | FIBO | EDM Council＋OMG | 約 2,446 類，風險報告、監管申報、agentic banking 的「語意作業系統」|
| 供應鏈 | GS1 EPCIS＋CBV | GS1 | 產品移動的 what/when/where/why/how，事件形狀天然適合 property graph |
| 供應鏈 | SCOR＋W3C PROV | ASCM／W3C | 流程模型（plan/source/make/deliver/return）＋provenance |
| 法律 | LKIF | 學術起源 | 義務、許可、禁止、規則；採用較零散 |
| 通用 | schema.org／Wikidata | — | 人/組織/地點/產品的淺層膠水 |

供應鏈是反例：沒有單一 ontology，而是組裝 GS1（身分與事件）＋SCOR（流程）＋PROV（provenance）。共同模式：維護者幾乎都是 WHO、監管聯盟、非營利標準組織、學術聯盟——不是廠商產品，所以是基礎設施而非會被 pivot 棄用的功能：慢、受治理、無聊得恰到好處。

**二、何時重用、何時自建**。重用：受監管或需互通的領域（資料會被交換、稽核、映射時標準詞彙不是選項）；概念穩定（drug、diagnosis、security 已被吵透）；想要免費治理（版本、deprecation、映射有人維護）。自建或延伸：領域真新穎或狹窄（運動逐球事件、專有製程、內部產品分類）；需要的概念真的不存在於任何標準（「標準太大」不是自建理由，2,446 類只需 40 類的解法是 curated slice 不是自創 schema）；封閉系統要快（圖不出牆，互通論證消失）。混合式通常最對：取 slice、curate、延伸獨有部分、保留標準 ID 以便日後對外映射。只答藥物交互作用的圖不需要整個 SNOMED，幾百個對齊其編碼的概念勝過全量倒入沒人看。

**三、比看起來難的部分**。Curation 是真工作：標準會 deprecate、拆分、合併概念，curated subset 不維護就只是 stale subset。Mapping 是工作藏身處：概念幾乎從不一對一，微妙錯誤的映射比沒有更糟——你信任一條在說謊的連結。Fit 永遠不完美：標準編碼的是別人的領域觀點，延伸而不破壞標準性需要比自建更多的理解——重用是把建模工作換成理解工作，通常值得，但不免費。載入 ontology 不等於用它推理：RDFS/OWL 的形式語意常在 property graph 裡被壓平為標籤與關係，邏輯被丟在門口。

### 取捨與地雷
- 「永遠重用」和「永遠自建」一樣常錯；價值不在大小，在你借的那塊已與所有人達成一致。
- 從零建模感覺乾淨，通常不是：乾淨的自創 schema 是你私下逐個節點標籤重發明 SNOMED。
- 醫療與金融是知識圖譜走最遠的領域，也正是共享 ontology 最成熟的領域——不是巧合，ontology 是 on-ramp。
- Agent 讓共享詞彙更值錢：站在 FIBO 2,446 類共識上推理 vs 站在上個 sprint 有人發明的 schema 上推理，後者是 vibes。

### 面試或實務角度
這篇是筆記 25 的續集：25 講怎麼建語意層，29 講先別建——查領域是否已有標準。與筆記 07（先問問題）、筆記 28（pattern 不是架構、別預設）同一判斷：預設答案之前先查既有共識。與筆記 27 的開放格式同理：護城河是生態與治理，不是你的建模品味。第四份口述稿插槽：語意層段的「重用 vs 自建」追問題。

### 面試答題句型
「建 ontology 前先查領域是否已有成熟標準：醫療 SNOMED CT 與 ICD-11 靠映射相連、金融 FIBO 約 2,446 類、供應鏈組裝 GS1 EPCIS 加 SCOR 加 PROV。重用的理由是互通、概念穩定與免費治理；自建只在領域真新穎、概念不存在或封閉系統求快時。實務是混合式：取 slice、保留標準 ID、延伸獨有部分。但重用不免費——curation、mapping、fit 都是持續成本，錯誤映射比沒有更糟。標準讓你 interoperable，延伸讓你 interesting。」

### 付費狀態與可讀範圍
免費，已讀完整篇。各領域標準整理為表格收錄如上。
