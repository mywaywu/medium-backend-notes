# 筆記 36：SQL 資料庫轉知識圖譜（2026-12-29 深入彙整）

原文：Convert a SQL Database into a Knowledge Graph — In Your Browser (Live Demo)（Vishal Mysore，6 分鐘，2026-07-24）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@visrow/convert-a-sql-database-into-a-knowledge-graph-in-your-browser-live-demo-072b0f9f94ec
來源：2026-12-29 每日 digest 入選第 3 篇。

### 一句話結論
關聯式 schema 本身就是 ontology、rows 本身就是 knowledge graph——所以轉換不需要 LLM，是確定性解析、零幻覺；而且映射可逆，能匯出回 SQL。邊界也清楚：它只儲存與匯出 OWL，不做 reasoning。

### 文章在解決什麼問題
作者前一篇用資料庫類比講 ontology 與 knowledge graph 的差別（schema 是 ontology、rows 是 KG），這篇把類比變成功能：GraphBaby 工具在瀏覽器裡把真實 SQL 資料庫映射成 OWL ontology，再映射回來，並加 PDF 作為第二個入口。全程在瀏覽器分頁執行、無雲端、資料庫路徑不需要模型。

### 重點拆解

**類比藏著一個功能**
如果 schema「是」ontology、rows「是」KG，翻譯就不該需要 LLM：foreign key 本來就是 typed relationship，column 本來就是帶 datatype 的 property，結構就躺在 `information_schema` 裡等著被讀。AI extractor 是從散文「猜」結構，這條路是「讀」已存在的結構——確定性、零幻覺。

**映射規則（direct mapping，精神同 W3C R2RML）**
- 表 → class（掛在 `owl:Thing` 下）
- foreign key → object property（帶標籤的邊，如 `Film —director→ Director`）
- 欄位 → data property（帶型別）
- rows → individuals（ABox），以表所屬 class 定型、以外鍵關係連接
- many-to-many join table（如 Role）就是一個有兩條關係的 class；它的 rows 把關係 reify 成一級節點

操作上丟入 `.sqlite`／`.db` 檔或直接打 SQL，工具用 sql.js（SQLite 編譯成 WASM）在瀏覽器建庫、introspect schema 先給你看，確認後才轉換。Schema／Instances 切換就是 TBox（藍圖）與 ABox（建築）兩個高度。

**確定性是刻意的**
AI extractor 的失效模式是幻覺：發明的 class、定錯型的 individual、斷言的廢話。關聯式 schema 沒有這種模糊：型別已宣告、關係由 constraint 強制、cardinality 已知——讀它的是 parsing 問題，不是 guessing 問題。兩個入口在光譜兩端：一端把段落變成圖的「猜測」，一端把資料庫變成「可證明忠實」的圖；多數真實專案兩個都要——凌亂的前門與嚴謹的那扇。

**映射雙向**
因為對應是 isomorphism，可以反轉：任何 ontology（文字建的、教學建的、資料庫建的）都能匯出回關聯形式——class 變 `CREATE TABLE`、data property 變 typed column、object property 變 `FOREIGN KEY`、individual 變 `INSERT`；或每表一個 CSV 打包 zip。匯出共四種：JSON、OWL/RDF-XML（語意網工具鏈）與 SQL、CSV（關聯世界）。SQL 匯出可 round-trip：重新匯入產出的 `.sql`，表與外鍵原樣回來。作者稱這是類比最強的陳述：不是「資料庫像 ontology」，而是就這個共享子集而言，兩者攜帶相同資訊、可自由互換表示。

**文件也行：PDF 入口**
結構化資料是嚴謹入口，但多數知識仍以散文檔案抵達。文字 extractor 現在直接吃 PDF：pdf.js 在瀏覽器抽文字，餵給同一個兩段式 AI pipeline（先草擬 classes、再在 schema 下填 individuals）。PDF 不離開機器；掃描式影像 PDF 沒有可選文字，工具會明說而不是默默失敗。兩條輸入路徑覆蓋知識的兩種形狀：已結構化（資料庫，精確映射）與未結構化（文件，AI 草擬、你 review）。

**邊界：儲存不等於推論**
GraphBaby 儲存與匯出 OWL axioms，不對它 reasoning。把 foreign key 映射成帶 domain／range 的 object property 是記錄 constraint，不是跑 description-logic reasoner 去 entail 新事實或抓矛盾；推論層級仍是 HermiT、Pellet、ELK 吃匯出的 OWL 的工作。確定性映射反而 sharpen 這一點：它免費給你正確的 ontology＋graph，然後把你交給同一面牆——捕捉結構與在結構上推論是兩件事。

```
映射（原文結構重繪）
表 → class（TBox）        rows → individuals（ABox）
外鍵 → object property    欄位 → data property
反向：class → CREATE TABLE、外鍵 ← object property、可 round-trip
入口兩端：資料庫（確定性解析）／文件 PDF（AI 草擬＋review）
邊界：存 OWL，不 reasoning（HermiT／Pellet／ELK）
```

### 取捨與地雷
- 接筆記 25（Ontology 讓 agent 更聰明）：25 講事實住 KG、詞彙與規則住 ontology；本篇證明既有資料庫裡兩者都已存在，只是 implicit。給 agent 的語意模型不必從零建，先把 schema 讀出來。
- 接筆記 29（不該自己建的 Ontology 清單）：29 說先查領域標準再延伸；本篇補另一端——先查自己資料庫已宣告的結構。兩者都反對從空白開始猜。
- 「零幻覺」只在共享子集成立：schema 沒宣告的語意（欄位真實含義、隱含規則、跨表業務約束）映射不出來，工具也不假裝能。確定性換來的是忠實，不是完整。
- 工具文的邊界意識值得學：明說不做 reasoning、掃描 PDF 明說失敗——與筆記 34「修症狀不修原因」的反面：先講清不做什麼。

### 面試或實務角度
被問「怎麼把既有系統接上知識圖譜／給 agent 語意層」，先講確定性路徑：schema 是 ontology、rows 是 KG、外鍵是 typed relationship，讀 information_schema 即可，不需要 LLM 猜；文件等非結構化來源才走 AI 草擬＋人工 review。最後補邊界：映射只捕捉結構，推論要另外的 reasoner。分得清 parsing 與 guessing，是這題的鑑別點。

### 面試答題句型
「既有資料庫其實已經含著 ontology 和 knowledge graph：schema 是 ontology、rows 是 KG、foreign key 本來就是 typed relationship。所以轉換是確定性解析不是 LLM 猜測——讀 information_schema，表變 class、外鍵變 object property、rows 變 individuals，零幻覺，而且可逆、能匯出回 SQL round-trip。非結構化文件才走另一扇門：AI 草擬、人工 review。邊界要講清：映射只捕捉結構，不做推論；entail 新事實和抓矛盾是 HermiT、Pellet 這類 reasoner 的事。」

### 付費狀態與可讀範圍
免費，已讀完整篇。映射表以文字重繪收錄如上。
