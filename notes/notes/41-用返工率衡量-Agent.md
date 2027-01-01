# 筆記 41：用返工率衡量 Agent：cost per accepted change 取代 agent speed

- 日期：2027-01-02 深入彙整（使用者提供連結，登入後當日免費開放讀到全文）
- 原文：[Spec-Driven Development — Spec Rework Rate and Cost per Accepted Change Instead of AI Agent Speed](https://levelup.gitconnected.com/spec-driven-development-spec-rework-rate-and-cost-per-accepted-change-instead-of-ai-agent-speed-43e4718a1d86)（Jaroslaw Wasowski，14 min，Level Up Coding）
- 付費狀態：會員限定，2027-01-02 當日免費開放（已讀全文）

## 一句話結論

不要量 agent 寫得多快，量「我保留下來的 change 花了多少、為何一直回來」：cost per accepted change 把被拒與放棄的 attempts 留在分子，spec rework rate 每次 return 記錄 cause（spec gap／agent error／requirements change／unknown）——三種原因導向三種不同決策，speed 一個都區分不了。

## 文章在解決什麼問題

Agent speed 即使在實驗室也量不準：METR 2025 RCT（16 名有經驗 developers、自己的成熟 repo）任務時間 +19%（區間 +2% 至 +39%），受試者事後仍自評快 20%；2026 follow-up 中 10 名 returning developers −18%（−38% 至 +9%）、47 名 new developers −4%（−15% 至 +9%），兩區間都含零，連方向都不確定。同一團隊稱新資料是「unreliable signal」：30–50% 受訪 developers 因不想在沒有 AI 時做而不提交某些任務（developers 占比、非 tasks 占比），樣本系統性流失 AI 幫助最大的任務；多 agents 並行時 task time 不等於 working time。Sprint report 的 speedup 百分比有同樣兩個缺陷，只是沒人記錄。DORA 2025 把較高 AI adoption 同時連結較高 throughput 與較高 delivery instability（association、非因果）；作者未核實數字故不引用。

作者邊界講在前面：不提供 universal productivity percentage，自己沒跑過這類 pilot，configuration 比較來自已發表資料。

## 兩個指標

### Cost per accepted change

```
cost per accepted change
= （generation tokens/tooling
 + human time：clarification、spec、review
 + rework：reruns、manual fixes
 + verification infrastructure：CI、tests、contracts）
 ÷ 人類接受的 changes 數
```

- Abandoned／rejected attempts 留在分子、永不進分母——它們是成本不是成果。10 次 attempts 接受 3 次，unit cost 就超過單次成本三倍；分母為零時無定義，改報 total cost 與 attempts 數。
- **最難的是分母**：acceptance 三種定義——ready for review／merged／merged 且時間窗內未 revert；定義越晚成本越誠實，「tests passed」不等於「accepted」。METR 2026-03 maintainers note：通過 benchmark tests 的 patches 約一半他們不會 merge（caveat：只審 500 tasks 中 95 個、無 CI、agent 不能依 feedback 修改，不是能力上限）。
- 分子含不含 labor 要標示；不含 human time 就不是 fully loaded。Verification tax（寫作省下的時間轉去檢查）必須納入，否則 review 紙面上免費。
- 盲點：不為 change 價值定價，五行 security fix 與四百行 reformat 都算一個單位——acceptance 定義寫在表單頂部，不要跨完全不同的 task classes 比較。

### Spec rework rate

```
spec rework rate
= 至少一次 return for rework 的 tasks 數
 ÷ 同期 accepted 或 closed 的 tasks 數（open tasks 另報）
```

- Return 是 process event：狀態回到 in progress、或 reviewer 要求修改；agent 工作中的 red test 不算。一個 task 回來五次仍算一個 task。
- 這是作者的 working term，不是標準 metric；最接近的 DORA deployment rework rate 只計 production incident 後的 unplanned deployments，merge 前被退回的 spec 對它不可見。
- **價值在 rework cause 欄位**（每次 return 人類單選）：
  1. **Spec gap**：缺 test requirement、未明定 constraints、漏 edge case，agent 猜意圖猜錯 → 修 task template。
  2. **Agent error despite explicit spec**：requirement 已寫明仍違反（實驗例：brief 要求 invalid request 回 400，實作回慣例的 415；「attention lapse」是詮釋、非機制證據）→ 改 agent configuration／harness。
  3. **Requirements change**：新知識驅動的 rework 不是浪費，計數不要對抗 → 改 change-management process。
  4. **Unknown**：rejected agent PRs 研究（人工審 717 PR、353 被拒）33.1% 沒有可見理由，所以要留這個值，但避免它變預設。
- 計數陷阱：單一 defect 可點亮多個 red tests——數 defects，不數 tests。

## Measurement log 與工具邊界

逐 task 精簡記錄，維護成本成長快於價值，所以欄位刻意少：task id 與 class、configuration（model 與 control 類型）、human minutes（clarification／spec／verification／rework 分開）、agent execution 與等待時間、calendar time、tool/token cost、returns 次數與每次 cause、outcome。**三個量分開**：active human minutes、calendar time、tool bill——agents 並行時 calendar time 不是 working time。

Jira／Git 給 events（狀態轉回、review cycles、reverts／hotfixes 連結），不給 active minutes 與 cause，這兩欄手填。先跑 10–15 個 tasks；三種 configurations 每種 3–5 個時，一個 outcome 改變就移動 rate 20–33 個百分點——這是流程描述，不是證明。

## Configuration 比較（已發表資料，非作者實驗）

Naresh Jain（Specmatic 創辦人，martinfowler.com 2026-10）同一 backend service 任務、brief 異常詳細、178 個 independent acceptance tests 全過才算 accepted、每種 configuration 10 runs（generation cost 為 estimated API equivalent；possible conflict of interest）：

| Configuration | Accepted | 每 run generation cost |
|---|---|---|
| 較強 model，無 harness | 10/10 | 約 $0.406 |
| 較便宜 model，無 harness（只有 final check） | 3/10 | 約 $0.086 |
| 較便宜 model，加 harness | 10/10 | 約 $0.273 |
| 較強 model，加 harness | 10/10 | 約 $2.679 |

作者自己的推導（非實驗作者的）：便宜 model 無 harness 的 generation cost per accepted run 約 $0.287（10×$0.086÷3），與加 harness 幾乎相同——「attempt 較便宜、process 較貴」既未證實也未推翻。Harness 讓強 model 成本約七倍卻沒多接受任何 run，效益取決於 model 而非 control 概念本身；instructions 與 checks 的貢獻沒分開。沒人量的成本：七次失敗的人力 diagnosis／repair／rerun、harness 撰寫維護、brief 不完整時的行為。便宜 model 無 harness 通過 94.8% 個別 checks，但只有 3/10 通過整套 suite——tests passed 占比與 accepted change 是兩個單位。作者不推薦任何 configuration。

## 三數字 dashboard（+1 control）

1. 依 cause 拆分的 spec rework rate
2. Discrepancy incidents：結果與已記錄 acceptance criterion 不符的案例，不論 tests 是否通過
3. 接受一個 change 所需的 human corrections（以 defects 計、不是 commits）
4. Control：cost per accepted change，永遠同一 acceptance 定義標籤；標籤改變，series 重新開始

規則：同 task classes 變更前後比較，永遠不比較 teams 或 individuals；hotfix 連回原始 change（防把 hotfix 記成新 task 躲 rework）；rework cause 由接受 change 的人填、單一記錄位置；第一次 review 排三個 sprints 後、事先指定 owner；指標初升可能只是記錄變完整，不是流程變差。

## 取捨與地雷

- **沒有合格門檻**：作者只給操作規格，不給 rate／cost 的及格線——小 pilot 描述自家流程，不產生普遍百分比。
- **Speed 不是不可量，是日常不可信**：randomized experiment 能量平均效果，問題在樣本代表性與時間會計。
- **歸因有成本**：cause 分類需要時間與脈絡知識；unknown 會膨脹成預設，要守。
- **記錄本身是 overhead**：欄位上限與 10–15 tasks 是刻意妥協，先讓團隊願意記。

## 面試或實務角度

被問「AI 讓團隊快多少」時，考官在考你知不知道這個數字量不準、以及你量什麼替代。答法：不報 speedup 百分比（task selection 與 parallel agents 污染它），報 cost per accepted change 與依 cause 拆分的 rework rate，acceptance 定義先講清。

實務五點：speedup 不當證明；acceptance 定義寫表頭、abandoned 留分子；ticket 加四值 rework cause、數 defects 不數 tests；10–15 tasks measurement log 分開 human／calendar／tool；已發表 configuration 比較當待驗證假設。

## 面試答題句型

> 「我不量 agent speed，METR 自己的 follow-up 都說是 unreliable signal：任務會被選擇性提交、多 agent 並行時 task time 不是 working time。我量兩個數：cost per accepted change——generation、人力、rework、verification 全進分子，被拒與放棄的 attempts 也留在分子，分母是人類接受的 changes，acceptance 定義先寫死；和 spec rework rate，每次 return 記 cause 是 spec gap、agent 明知故犯、還是 requirements change，因為三者導向修 template、改 configuration、改流程三種完全不同的決策。先跑 10–15 個 tasks 描述自家流程，不假裝這是普遍生產力百分比。」

## 與既有筆記的關係

- 筆記 40（企業 SDD 一年後）：同作者流程層；本篇是量測層——筆記 40 的三個 repo 數字（spec commits、human comments、重複 convention fixes）與本篇 dashboard 互補。
- 筆記 34（AI 讓 codebase 變差）：量 validated-change 的交付時間／defects／review 負擔——本篇給出可操作的單位與 cause 分類。
- 筆記 39（不再寫程式後如何成長）：goodput 取代 throughput——accepted change 就是 goodput 的計數單位。
- 筆記 10（AI 寫程式時 Staff 做什麼）：METR −19% 與 DORA amplifier 的來源筆記；本篇補上 METR follow-up 的自我折減。
