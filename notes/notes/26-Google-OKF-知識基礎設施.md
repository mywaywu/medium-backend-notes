# 筆記 26：Google OKF 知識基礎設施（2026-12-25 深入彙整）

原文：Knowledge as Infrastructure: Google's Open Knowledge Format (OKF), a Practical Guide（balaji bal，15 分鐘，2026-09-15）
付費狀態：免費，已讀完整篇。
連結：https://medium.com/@balajibal/knowledge-as-infrastructure-googles-open-knowledge-format-okf-a-practical-guide-69554a0cf0fa
來源：2026-12-25 每日 digest 入選第 5 篇。

### 一句話結論
OKF 是開放、廠商中立的知識格式：目錄裡的 Markdown 檔案加 YAML frontmatter。簡單是重點——知識變成可版控、可 review、可索引、可解析的工程資產，而不是困在工具裡的頁面。AI 時代知識凌亂不再只是拖慢人，而是系統品質問題：agent 用過期 wiki 產出權威口吻的答案。

### 文章在解決什麼問題
機構知識散在 wiki、共享硬碟、Slack、簡報、會議記錄、issue tracker、README 與少數人的腦袋裡，結果是重複、不一致、上手慢、難發現，AI 在部分脈絡上自信作答。舊堆疊（Jira、Confluence、共享硬碟）是 systems of record，但不是 systems of execution/reasoning。作者主張：統一知識基礎設施是 agentic enterprise 的底層，貫穿產品啟動、工程、營運與長期維護。

### 重點拆解

**一、核心設計**。Markdown 內文＋YAML frontmatter 結構化 metadata＋目錄檔案組織＋開放表示法。一個知識資產就是一個檔案：人可讀、Git 版控、PR review、搜尋索引、script 解析、embedding 進向量管線、轉換成其他視圖。範例 frontmatter（原文收錄）：
```yaml
---
id: arch-llm-gateway
title: LLM Gateway Architecture
type: architecture-note
status: approved
owners: [platform-team]
domain: ai-platform
tags: [llm, gateway, governance]
last_reviewed: 2026-09-13
sensitivity: internal
related: [policy-model-routing, service-prompt-redaction]
summary: >
  Describes the standard gateway pattern for routing, tracing,
  redaction, retries, and policy enforcement for LLM access.
---
```

**二、六種用途**。知識管理（架構筆記、ADR、runbook、術語表）；RAG 管線（metadata 讓檢索能過濾敏感/過期、優先已審核、縮小 domain、用穩定 ID 引用——比爬整個 wiki 可控）；agentic workflow 與內部助理（引用確切文件、顯示 owner、依新鮮度推理）；治理與可審查（owner、last_reviewed、status 明寫在 frontmatter，過期偵測可自動化）；GitOps 知識營運（同一個 PR 改程式碼與文件、介面變更要求更新架構筆記）；跨工具互通（渲染文件站、索引、向量庫、JSON、圖模型、CI 驗證）。

**三、它解的問題**。碎片化（一致表示可聚合索引）、弱 ownership（沒 owner 的頁面會變成謠言；owner 是必填欄位就可強制）、過期文件（review 訊號讓老化可見）、AI grounding 差（結構與信任標記）、可攜性（canonical 形式是開放文字檔，降低 SaaS lock-in）。

**四、怎麼組織與落地**。目錄依 domain 切（architecture/、services/、product/、policies/、operations/、people-and-teams/），原則：有意義的邊界、可預測命名、canonical 與草稿分開、標準 frontmatter、owner 與 status 明確。太鬆難發現、太硬難採用。Frontmatter 最小集：`title`、`type`、`owners`、`status`、`last_reviewed` 已勝過無生命週期訊號的文件；完整欄位另有 id、tags、domain、summary、sensitivity、related、source_of_truth、audience。落地七步：選一個高價值窄領域（架構標準、runbook、術語表）→ 小 metadata 標準 → 模板 → 放 Git → CI 驗證（必填欄位、status 白名單、ID 唯一、連結可解析）→ 索引進搜尋/RAG → 維護習慣（季 review、架構 PR 同步更新、過期提醒、deprecated 指向替代品）。

**五、與 wiki 的關係**。不是二選一：wiki 適合低摩擦貢獻與廣泛發布，OKF 適合 canonical、結構化、版控、機器可用。混合模型：wiki 呈現人類視圖，canonical 來源是 Git 裡的 OKF，搜尋與助理直接索引 OKF。

### 取捨與地雷
- 不自動產生好知識：內容含糊、錯誤、過期，格式救不了；它改善表示與治理，不改善真相本身。
- Metadata 會官僚化：必填欄位太多太早，人會繞過系統。從最小有價值 schema 開始。
- 檔案蔓延仍可能：命名、ownership、結構被忽視，Markdown 目錄一樣會亂；格式降低混亂，不取代資訊架構。
- 敏感內容不該全索引：OKF 太容易被 ingest，sensitivity 分類必須認真——不是每份文件都該給每個助理。
- 營運紀律仍是關鍵：review 週期、ownership、deprecation 還是要人做；格式只是讓它可編碼。

### 面試或實務角度
這篇是筆記 21（第二大腦）與筆記 25（Ontology）的第三個視角：21 是個人版 markdown+Git，25 是圖譜語意層，26 是組織版的同一哲學加 metadata 治理。三篇合起來就是完整的 agent memory 答案：檔案當 canonical、frontmatter 當治理與檢索訊號、圖當關係走訪。你的筆記庫本身就是 OKF 的雛形——一檔一篇、索引、Git 同步；差的是 frontmatter（owner/status/last_reviewed）。面試談知識基礎設施時，講得出「record vs execution」「metadata 讓檢索可治理」「最小 schema 先行」就是完整度。

### 面試答題句型
「AI 時代知識凌亂是系統品質問題：agent 會用過期內容自信作答。OKF 把知識做成 Markdown 加 YAML frontmatter 的檔案目錄——人可讀、Git 版控、PR review、機器可解析。Metadata 是關鍵：owner、status、last_reviewed、sensitivity 讓檢索能過濾與排序、過期可偵測、引用有穩定 ID。落地從一個高價值領域與最小 schema 開始，CI 驗證，wiki 當呈現層、OKF 當 canonical。格式不產生真相，維護習慣才是價值。」

### 付費狀態與可讀範圍
免費，已讀完整篇。Frontmatter 範例收錄如上。
