# 筆記 37：Go 與 .NET 效能實測（2026-12-30 深入彙整）

原文：Everyone Says Go Is Faster Than .NET. I Measured It.（Krati Varshney，6 分鐘，2026-12-25）
付費狀態：會員限定，作者提供免費連結，已讀完整篇。
連結：https://medium.com/@krativarshney7/everyone-says-go-is-faster-than-net-i-measured-it-4d824ad7df33
來源：2026-12-30 每日 digest 入選第 2 篇。

### 一句話結論
同 API、同 core、同 JSON：.NET 贏四項速度測試中的三項（single order 近兩倍、basket 超過兩倍），呼叫下游那項平手；Go 贏的是記憶體——約 20 MB 對超過 330 MB。「Go 比 .NET 快」在這組測試不成立，準確說法是 Go 更輕量。

### 文章在解決什麼問題
留言區反覆出現「Go 比 .NET 快」，作者用數字回答：同一支小型 orders API 用 Go 1.27.5 與 .NET 10 各寫一次，只用標準函式庫（無 Gin／fasthttp、無第三方 JSON），.NET 用 Minimal APIs＋source-generated System.Text.Json（未測 MVC controllers）。每個 server 給 1 個 CPU core，wrk 64 連線跑在另一顆 core，不搶受測者。Go 版 127 行、C# 版 61 行——作者說這講的是 Go 的 error handling，不是效能。

### 重點拆解

**四個 endpoints 與速度（暖機後 rps，1 core）**

| Endpoint | Go | .NET | .NET Native AOT |
|---|---:|---:|---:|
| Single order（記憶體查一筆、JSON 回傳） | 47,700 | 92,600 | 80,900 |
| Order list（100 筆、約 15 KB JSON） | 13,900 | 23,100 | 15,500 |
| Price a basket（POST 50 個 line items 加總） | 11,800 | 26,300 | 19,500 |
| Call another service（10 ms 下游） | 5,700 | 5,500 | 5,400 |

差距相當一部分來自 JSON：C# source generation 在 compile time 產生 serialization code；Go 標準 `encoding/json` 在 runtime 用 reflection 判斷型別（Go 1.27 已重建該 package，實測仍落後）。第四項平手最重要：服務主要在等 10 ms 下游時，語言速度幾乎不重要——API 主要跟 database 溝通的話，這一列才最像實際情境。

**記憶體：Go 贏的那件事**

| 狀態 | Go | .NET | .NET Native AOT |
|---|---:|---:|---:|
| Idle | 13 MB | 68 MB | 27 MB |
| Under load | 19–23 MB | 333–345 MB | 約 285 MB |

Go GC 預設 heap 成長約一倍就再跑；.NET 讓 heap 持續成長到感受 memory pressure——以記憶體換速度。作者說這才是 Go 支持者應該引用的數字。

**交換記憶體條件**
給 Go 更多（`GOGC=off GOMEMLIMIT=300MiB`）：single 53,600、basket 16,100（提升約三分之一）、peak 約 290 MB——變快但仍未追上 .NET。給 .NET 更少（`DOTNET_GCHeapHardLimit=0x4000000`，heap 上限 64 MB；注意十六進位，寫成 64000000 約等於 1.6 GB 且不警告）：single 95,800 反而略快、basket 22,200 下降、peak 約 88 MB。原本約 335 MB 大多不是必要，只是「記憶體在那裡就拿來用」。警告：不要直接把 64 MB cap 丟 production——測試 API live data 只有幾百 KB，真實服務接近上限會 OutOfMemoryException，先量自己的服務。

**啟動與 JIT 暖機**
啟動到第一個成功 response（20 次中位數）：Go 10 ms、Native AOT 25 ms、.NET 312 ms。三分之一秒對跑數週的 server 無妨，對 scale-to-zero 不利。作者承認第一輪差點量錯：只暖機 8 秒時 basket 看似接近（.NET 13,300 vs Go 11,800）；持續觀察同一個 .NET process，basket throughput 隨負載時間 0–8 秒 8,300、8–16 秒 8,200、16–24 秒 18,500、24–32 秒 26,000——tiered JIT 先快速 compile、再把忙碌部分重新最佳化。前約 16 秒 .NET 比 Go 慢，約 25 秒後超過兩倍。one-core pods 每次 release 後有 latency bump，值得查這個。Native AOT 跳過暖機，代價是效能上限較低。

**Caveats（作者自列）**
1 core 小型 cloud VM，更多 cores 可能改變結果尤其記憶體；無真實 database（10 ms 下游代替）；Go 與 AOT 是五次 runs 中位數、暖機後 .NET 等數字各來自一次較長 run，方法不完全一致；測 LTS .NET 10 非 11；作者調高 Go 下游 idle connection limit（預設每 host 兩條，否則不公平限制 Go）；只用標準函式庫，Go 有更快的 HTTP／JSON packages 很多團隊會用。另一項 Apple M4 Max、每 container 兩 cores 的相似比較 throughput 平手、Go 記憶體與啟動大勝——測試設定本身塑造答案。

**作者的選擇**：有 database 的一般 business API 留 .NET，語言不是瓶頸；小型 sidecar、CLI 工具、同一台機器塞四十個 tiny services，Go 約 20 MB footprint 很有吸引力。

### 取捨與地雷
- 接筆記 22（超越 async/await 的 .NET 高效能模式）：22 講 ValueTask 消配置稅、Channels 背壓——本篇是 runtime 層的對照組，.NET 的速度優勢一半來自 source-generated JSON 這種「把工作移到 compile time」的同一思路。
- 接筆記 08／09（百萬／兩百萬 RPS）：那兩篇說 Spring 很少先倒、每 request 的工作量決定上限；本篇第四列（等下游平手）是同一句話的實測版——瓶頸在等待時，換語言不解決問題。
- Benchmark 方法學地雷：暖機時間改變結論（8 秒 vs 32 秒）、load generator 要隔 core、預設值不對等要先校正（Go 連線 limit）、記憶體上限是可調參數不是語言宿命。引用任何「X 比 Y 快」前先問這四件事。
- 數字邊界：1 core、標準函式庫、Minimal APIs、無真實 DB——超出這個範圍引用，就是把測試設定當成普遍真理。

### 面試或實務角度
被問 runtime 選型或「Go 一定比較快嗎」，不要站隊，講量測條件：工作型態是 CPU／JSON 密集還是等下游、記憶體預算多少、啟動與暖機是否重要（scale-to-zero、one-core pods）。能講出 tiered JIT 暖機曲線與 GC heap 策略差異，比背 rps 數字有鑑別度。

### 面試答題句型
「同 API、同 core 實測：.NET Minimal APIs 加 source-generated JSON，在查單筆、列表、basket 加總三項 throughput 贏 Go 近兩倍；但呼叫 10ms 下游那項平手——服務主要在等 database 時語言速度不重要。Go 贏的是記憶體，約 20MB 對 330MB，啟動 10ms 對 312ms。所以選型先看工作型態與部署形狀：一般 business API 語言不是瓶頸；sidecar、CLI、塞很多 tiny services，輕量才是重點。引用 benchmark 前我會先問暖機多久、load generator 有沒有隔 core、預設值校正了沒。」

### 付費狀態與可讀範圍
會員限定，作者提供免費連結，已讀完整篇。數字表照原文收錄如上。
