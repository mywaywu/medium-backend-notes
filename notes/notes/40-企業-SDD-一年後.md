# 筆記 40：企業 SDD 一年後：選擇性使用、spec review 與 constitution

- 日期：2027-01-02 深入彙整（使用者提供連結，當日會員免費開放讀到全文）
- 原文：[Spec-Driven Development in Enterprise After a Year: Spec Review, Constitution and Selective SDD](https://levelup.gitconnected.com/spec-driven-development-in-enterprise-after-a-year-spec-review-constitution-and-selective-sdd-7f7d9ee9e28b)（Jaroslaw Wasowski，14 min，Level Up Coding）
- 付費狀態：會員限定，2027-01-02 當日免費開放（已讀全文）

## 一句話結論

SDD 一年後最重要的修正是誠實：spec 沒有可量測的品質提升證據，它買到的是 accountability（defect 能追溯到被違反的 requirement）；spec review 也沒有比較便宜。真正決定成敗的是團隊流程——選擇性門檻由團隊訂、spec review 有具名負責人、constitution 由 senior 寫且規則用 CI 強制——不是工具。

## 文章在解決什麼問題

作者一年前寫了企業導入 SDD（agent 依已撰寫且經審查的規格實作）的七個 lessons，現在公開推翻其中兩個。三個決策變得最關鍵：何時給 agent spec、誰讀 spec、conventions file 放什麼。

證據邊界先講清：SDD 約有一年業界實務，已有初步描述性研究與一項小型實驗，但**沒有研究在規模上量測完整 SDD 流程**；多數 repo 數字來自公開 open-source，不是私有企業 repo，只能看方向。所讀版本還留有多處作者編輯佔位文字，團隊實例未補入——引用時把這點算進去。

## 被推翻的兩個舊主張

1. **「不要用速度賣，改用有硬證據的品質賣」——替代賣點錯了。**
   - Hill（ESEM 2026）：119 個 open-source repo、88,052 個 PR，specification quality 既不預測 defects 也不預測 fixes（限制：主要量 PR 與 ticket 的連結，非 Spec Kit 式完整流程；原作者歸因於開發者為最難的工作寫 spec）。
   - Garg controlled pilot（InfoQ 描述，5 名 reviewers、banking-services code）：defect detection 有 spec 0.525 對無 spec 0.518，幾乎無差。
   - 較受支持的是 accountability：有 spec 時 81% 已偵測 defects 可追溯到特定 requirement；無 spec 的 0 是研究設計的必然（沒有核准的 contract 可參照），樣本又只有 5 人，只能看方向。
   - 另有 114 repo 分析顯示 spec quality 與較低 bug-fix commit 占比相關——correlation，不是因果。
2. **「review 移到 spec，錯誤比較便宜」——價格判斷錯了。**
   - 同一 pilot：有 spec 的 review 48 分鐘、無 spec 27 分鐘，detection 相同。
   - 瓶頸移動的方向他保留，但「spec review 本身是瓶頸」證據屬間接；review 被跳過的頻率沒人量測。

## 七個新 lessons

### 1. 選擇性門檻由團隊訂，不是個人
Selective SDD 已是常態：完整 spec／輕量 plan／不用 spec，依任務調整。Agarwal et al.（CMU／Google，arXiv 2608.25202）：約 82% 被檢視的 spec 描述新功能；bug、小改動、hotfix 通常不走完整流程。問題不在選擇性，在任意性——沒有受訪者描述團隊層級規則，同類變更時而有 spec 時而沒有。做法：門檻寫成一句話（依大小、風險或天數擇一），放進 definition of ready；大功能拆多份小 spec，不寫一份包山包海。

### 2. 瓶頸是 spec review，而且多數團隊沒人負責
市場訊號要打折讀：GitLab／Harris Poll 2026（1,528 人、85% 認為瓶頸移到 review）是 vendor-commissioned、且談的是 code review 不是 spec review；Harvard working paper 初步資料（718 家公司、經媒體得知）merge waiting 約增一半；Octopus Deploy 說 review 後還卡 deployment batches。保守結論：review 集中了風險與注意力成本，未必永遠限制 throughput。CMU／Google 研究裡多數人只部分讀 spec 或交給另一 agent，只有 7 人完整讀完；spec file 的 comments 68.5% 由 bots 寫（不能證明沒人審，討論可能在 repo 外）——但 spec review 很少被明確指派負責人，是實情。

### 3. Constitution 由 senior 寫，而且 agent 照樣違規
EPAM 2025 vendor brownfield 案例：系統刻意沒有 service layer，agent 因常見 router→service 模式自己加了；重複既有 module；在 handlers 加了 constitution 明文禁止的 try-catch。寫下規則不保證被遵守。反向風險也存在：過時指示與可運作 code 衝突時，agent 約 90% 遵循檔案而非 code。2026 context-files 研究：不論自動產生或手寫，context files 使 inference cost 增加逾 20%、通常不改善 success rate。實務規則：constitution 約少於 200 行、只記非標準做法；可重複驗證的規則移入 deterministic CI checks；描述現況的規則加一句「existing code 優先於指示」，但 prohibition 仍優先並以 CI 強制。

### 4. Spec 寫了比工具預期更多的「how」
工具主張 spec 只寫 what、how 留給 agent；實際 77.6% 的 spec 含 implementation details（class names、file paths、library versions）。這不全是實務者錯——人們在 agent 較弱或不熟內部介面處補 how。代價（implementation details 更快過時）是研究作者假設、未量測。典型 spec 不大：257 個 repo（排除 OpenSpec change records）每 repo spec 中位數 19 份、每份約 673 words。兩個漂移要分清：**implementation drift**（spec 寫 session 30 分鐘到期、實作成 60 分鐘）靠 conformance test 抓；**spec rot**（團隊刻意改 60 分鐘、spec 還寫 30）靠 code 與 spec 同步更新的規則。Living spec 保留 what，how 標示為本次變更範圍，持久知識移入 conventions file。

### 5. Spec 不可量測地提升品質，但讓 defect 有地址
見上方被推翻主張一。作者的工作假設是品質來自 CI checks 與真的核對成果的 review——明言研究未證實。優先順序：constitution（不可任意更動、plan gates 驗證）＞能強制規則的 checks＞核對成果是否符合約定的 review。向 board 的訊息是 accountability，不是品質承諾。

### 6. Agent 起草、senior 定 conventions、spec 離開 repo
98.3% 有變更歷史的 spec file 只有單一 author；受訪者稱幾乎所有 spec 由 agent 起草。協作效益只出現在 spec 在 developers 與 PM／analyst／tech lead 間流動的組織；純 developer 團隊效益有限。部分團隊因此搬位置而非改角色：planning 移到 analysts 的工具（Git 對非技術人員是障礙）、主要 review 從 diff 移到 plan、加 scoring rubric 在弱 spec 到 agent 前退回（皆團隊自述、無獨立量測）。規則：agent 起草、人類負責、constitution 由 senior 掌管；spec 放在真正要編輯它的角色能用的地方，PM／analyst 不能留言就先換工具再改流程。

### 7. 成功與漂移訊號可以在 repo 裡數
Spec 數量不是導入指標。81.5% spec file 只有一筆 commit，但多半是 file lifecycle（archived OpenSpec changes 本來就設計一筆），不能直接等同 spec rot；近 30% 用具名工具的 repo 至多一筆 spec commit，研究作者解讀為採用未持續。每週看三個數字：第一次之後的 spec commits、人類 comments 占比、重複出現的 convention fixes。三者都可灌水——是 signals，不是 targets（有公司放棄 spec coverage metric，因為寫 spec 就能達標、逃逸 defects 沒降；未具名、無資料）。

## Starter checklist（順序重要）

1. 選擇性門檻寫進 definition of ready
2. 具名 spec reviewer＋spec review 時間預算
3. Senior 寫的 constitution：短，規則用 CI checks 而不是請求
4. Spec template 有「implementation（本次變更範圍）」段
5. 給 board 的訊息：SDD 交付 accountability，不是品質承諾
6. 每週 review 看 repo 的三個數字

沒有 1 與 2，其餘很快變成文件更完整的 specification theater。

## 取捨與地雷

- **證據強度分層**：描述性研究（公開 repo）≠ 企業私有實務；vendor survey 與 blog 自述要打折；5 人 pilot 只能看方向。作者把每條證據的來源與限制寫出來，這本身就是可學的誠實格式。
- **Constitution 的雙向失敗**：agent 會違規（常見模式壓過明文禁止），也會過度服從過時指示（90% 選檔案不選 code）。解法不是寫更長，是把可驗證規則搬進 CI、現況描述讓 code 優先、prohibition 用 CI 強制。
- **Context bloat 是真成本**：context files +20% inference cost 且通常不改善成功率——conventions file 不是免費的，每一行都要付租金（接筆記 26 OKF：格式不產生真相；這裡是文件不產生遵守）。
- **Spec review 的注意力帳**：長篇 agent-generated spec 的讀取成本沒人量測；部分閱讀或交給 agent 審是常態，流程設計要假設這點，而不是假設人人讀完。

## 面試或實務角度

面試被問「你們怎麼用 AI agent／spec-driven」時，考官在考你分不分得清賣點與證據：速度賣點不成立、品質賣點也沒證據、accountability 是目前站得住的說法。講得出選擇性門檻、具名 reviewer、constitution＋CI 強制這三件流程事，比列工具名有說服力。

實務上三分鐘版：寫下團隊何時寫 spec 的門檻、指定 spec reviewer、constitution 交給懂架構的人寫。先有這三件，再談 template 與指標。

## 面試答題句型

> 「SDD 一年後的證據我會這樣讀：spec 沒有可量測的品質提升，88k PR 的研究裡 spec quality 不預測 defects；它買到的是 accountability，defect 能追溯到被違反的 requirement。Spec review 也不便宜，pilot 裡有 spec 的 review 更久、detection 相同。所以我不會用速度或品質賣它，我會先定三件流程事：選擇性門檻由團隊寫進 definition of ready、spec review 有具名負責人與時間預算、constitution 由 senior 寫短、規則用 CI 強制而不是寫在文件裡拜託 agent 遵守。」

## 與既有筆記的關係

- 筆記 39（不再寫程式後如何成長）：實驗迴圈的 spec 層——先寫預測／假設就是輕量 spec；本篇補上團隊層的門檻與 reviewer。
- 筆記 34（AI 讓 codebase 變差）：specification theater 是「架構膨脹、修症狀」的流程版；三個 repo 數字是量測句的具體化。
- 筆記 21／26（第二大腦／OKF）：conventions file 與知識格式的成本面——context bloat +20%、格式不產生遵守。
- 筆記 12／13（資深訊號／Clean Code 第二層）：constitution 由 senior 寫＝把「第二個問題」寫成不可任意更動的原則，再用 CI 守。
- 2027-01-02 digest 待選兩篇（給 Agent 的效能規格、用返工率衡量 Agent）同作者：spec 內容層與量測層，可與本篇串成 SDD 三部曲。
