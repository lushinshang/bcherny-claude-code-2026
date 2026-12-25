---
title: 告別本機分頁之後：Boris Cherny 2026 年末的 12 個 Claude Code 習慣深度導讀
subtitle: 從 2025 年本機終端機教學到 2026 年 12 月 95% 使用 Projects、雲端執行——對照官方數據、4 支公開影片與資安邊界
date: 2026-12-25
description: 深度解析 Claude Code 創作者 Boris Cherny 2026-12-23 發表的 12 個工作習慣，結合 4 支公開影片時間線、Auto Mode 與 Code Review 官方文章數據，以及資安與台灣中小型團隊落地檢視。
---

# 告別本機分頁之後：Boris Cherny 2026 年末的 12 個 Claude Code 習慣深度導讀

![社論風格主視覺：從本機堆疊終端機視窗演進為雲端專案編排與自動驗證軌道](images/hero-16x9.svg)

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。完整逐字中譯請見[全文繁中譯本](translation-zh.html)。

## 開場：他把工作搬離了本機終端機

2026 年 12 月 23 日（UTC 19:36，台灣時間 12 月 24 日凌晨 03:36），Anthropic 旗下 Claude Code 創作者 **Boris Cherny** 在 [X 發了一串 13 則的長文](https://x.com/bcherny/status/2135821781680509089)。他在開場寫道，現在的用法和一年前不同。截至 12 月 25 日，主貼文已累積約 999 萬次瀏覽與超過 7.3 萬個讚。

如果你對 Claude Code 的印象還停在「開 5 個終端機分頁、切來切去盯進度、每次跑指令手動按 yes」，這串貼文最值得看的變化，在於**他幾乎把日常工作搬離了本機終端機**。

> 重點（本文推論）：Boris 在開場、#6、#10、#12 都提到模型進步；但對照整串內容，多數習慣其實落在執行環境（`Harness`）、脈絡供給（`Context`）與可重複的驗證迴圈，模型只是其中一環。

讀這篇導讀前先記住一個前提：Boris 是工具創作者本人，也在內部自報「近 100% 程式碼由 Claude 撰寫」（單方自報，無外部稽核）的團隊工作。本文把他的 12 個習慣對照 Anthropic 公開文章、4 支公開影片與資安社群的反方意見，幫你分辨哪些做法**明天就能試**、哪些**需要先架控制點**。

## 先抓重點：這篇在講什麼

- **一年半的位移**：從 2025 年 5 月本機 CLI 教學，到 2026 年 1 月多開 5 個本機 checkout；到了 2026 年 12 月，**95% 的工作在 Projects、5% 在 Slack Tag；除少數本機任務外，都在雲端執行**。
- **核心前提是第 4 條（`verify`）**：本文推論，排程維護（`#5`）、自動化 Code Review（`#9`）、效能最佳化（`#10`）與派大任務（`#12`），都得先建立可執行的端對端驗證。
- **Auto Mode 的官方數據**：Anthropic 自報評估顯示，手動權限提示有 97% 會被直接放行，可能反映審批疲勞；導入 Auto Mode 後，受標記高風險 session 的非預期傷害比例較低。但資安社群提醒，它屬機率性控制，**不是安全邊界**。
- **「大多由 Claude 核准」有條件**：官方工程文章寫明，低風險變更在自動檢查通過後可**免真人核准**，但 Agent 的核准永遠不算人類核准，CI workflow 與敏感路徑仍強制要真人點頭。

## 一、一年半演進：把 4 支公開影片排成一條線

很多轉述文章把這 12 條當成突然冒出的新招，其實把 Boris 的 4 支公開影片和 2026 年 1 月的舊串文排開，脈絡非常清楚：

![Claude Code 工作流一年半演進軸：2025 年 5 月至 2026 年 12 月](images/fig-evolution-zh.svg)

| 時間 | 公開來源 | 當時的工作重心 | 對照 2026 年末的變化 |
|---|---|---|---|
| **2025-05** | [Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0)（Anthropic，約 200 萬觀看） | 聚焦本機 CLI 快捷鍵、指令與單人操作 | 如今已很少直接開 CLI |
| **2026-01** | [2026-01-02 串文（howborisusesclaudecode 整理）](https://howborisusesclaudecode.com/) | 開 5 個終端機分頁＋5 份本地 git checkout、5–10 個 web/mobile session、共用 `CLAUDE.md` | 捨棄手動切分頁與本地 worktree 清理 |
| **2026-05** | [Why Coding Is Solved, and What Comes Next](https://www.youtube.com/watch?v=SlGRN8jh2RI)（Sequoia，約 50.5 萬觀看）與 [Code with Claude 2026 Keynote](https://www.youtube.com/watch?v=GMIWm5y90xA)（約 27.1 萬觀看） | 談未親手寫程式、手機發 PR、loops 與通才團隊 | 轉為桌面版 Projects 與常駐 Routines |
| **2026-06** | [Reflecting on a year of Claude Code](https://www.youtube.com/watch?v=Hth_tLaC2j8)（與 Cat Wu 對談，約 6.7 萬觀看） | 回顧 verification、routines、Auto Mode 紅隊測試、context minimalism | 脈絡進一步精簡為原則檔與威脅模型 |
| **2026-12** | [We are entering the software singularity（12/21，單方自報）](https://borischerny.com/ai/2026/12/21/software-singularity.html)＋[12/23 X 串文](https://x.com/bcherny/status/2135821781680509089) | 95% 使用 Projects、雲端執行、Auto Mode、自動化 review 與 PR 核准 | 開發瓶頸轉為想清楚要做什麼與設定邊界 |

補充時間點：Anthropic 的《Mastering Claude Code in 30 minutes》上傳於 **2025 年 5 月 22 日**，不是 2026 年的新影片。放回正確年份，更能看出這一年半工具與工作方式變了多少。

## 二、執行環境的遷徙（#1–#2）：為什麼他不再愛開終端機？

### #1｜95% 在 Projects，5% 在 Slack Tag

過去開一堆終端機分頁、維護好幾份同一個 repo 的 checkout，Boris 說這樣會打散注意力，時間都花在切分頁，沒在做事。

現在他改在 Claude 桌面版的 **Projects** 同時跑幾個大任務（截圖範例為「build a local egress proxy」），讓主 Claude 自己調度子代理（subagents）分工，只在需要幫忙時浮上來找人。

![Claude Desktop 中 CC Sandboxing 專案截圖：左側整理夜間多組 PR，右側任務狀態顯示 Waiting on you](images/orig-tip1-projects.jpg)

截圖裡的細節很值得看：畫面上的模型標示為 `Opus 5.6`，專案名稱正是 **CC Sandboxing**；左側列出前一夜完成的 7 大類變更（客戶 sandbox 與 proxy 修復、Linux filter、CLI、Desktop/Web、Mobile、Cloud server 等數十筆 PR），右側 `Tasks (9+)` 卻亮著黃色標籤 **`Waiting on you`**。即使在創作者自己的流程裡，人類仍留在放行與決策關卡上。

剩下的 5%，他在 Slack 裡直接 Tag Claude。至於 CLI，他說自己不太用了，但補充「很多同事還是偏好終端機，沒有一套適合所有人的方法」。

### #2｜除了本機任務，其他都搬上雲端

兩年前 Claude Code 跑在本機很驚豔，但並行度拉高後痛點浮現：筆電得一直開著、要清理舊的 `git worktree`、同時跑太多個 `tsc`（TypeScript 編譯檢查）會讓筆電當機。

![Claude 介面的 Runs on 下拉選單：Cloud 已勾選，另有 Local 與 Other machines 選項](images/orig-tip2-cloud.webp)

大約半年前，他把工作全搬到雲端執行，讓任務能無人值守地跑數小時、數天甚至數週。現在只有真正綁定本機的任務（排查 Wi-Fi 變慢、清硬碟），他才開 local session。

## 三、自主與驗證（#3、#4、#5、#10）：先有 `verify`，才敢放手

### #3｜全程開啟 Auto Mode：降低「審批疲勞」

如果每次跑指令都要按 yes，人很容易麻痺。Boris 推薦全面開啟 **Auto Mode**——用第二個 Claude 當分類器，決定工具呼叫該不該放行。

他在串文附上 [Anthropic 官方文章](https://claude.com/resources/articles/auto-mode-default-in-claude-code)。文章內文宣布 2026 年 8 月 14 日起，Pro、Max 與 Team 方案的新工作階段將預設啟用 Auto Mode；標題及使用說明另列 Ultra，並宣布 Pro、Max、Ultra、Team 免收分類器的額外 token 費用（Boris 則在貼文中稱所有方案都免費內建）。實際預設行為與計費仍須視版本、部署環境與組織設定確認。

以下為 **Anthropic 公布的自家產品評估結果**：

- **人工審批行為**：使用者核准了 **97%** 的個別權限提示（拒絕率 3%），但在審核 Claude 提出的計畫時，拒絕率達 **39%**。這**可能反映審批疲勞**。
- **權限設定**：截至 2026 年 6 月，**49.5%** 的活躍 CLI 使用者曾自行設定 Bash 允許規則。以全體活躍 CLI 使用者計算，**5%** 直接允許任何 shell 指令，另有 **43%** 設定實務上同樣寬鬆的直譯器規則。
- **受控實驗**：Anthropic 招募 **1,053 名有酬測試者**，在模擬環境放入危險指令提示。人工審查攔下 **13.6%**，Auto Mode 對相同案例攔下 **89%**。
- **真實使用觀察**：2026 年 5 至 6 月，在同意資料分析、且已被安全管線標記的工作階段中，經模型重新評估，人工核准組有 **6.3%** 出現使用者未明確要求、嚴重度達 7 分以上的傷害行為，Auto Mode 組為 **2.4%**。官方未公開兩組樣本數，結果不能直接外推至所有工作階段。
- **PR 產出**：Anthropic 另稱，Team 與 Enterprise 採用者中的 Auto Mode 使用者交付的 PR 約多 **25%**，但未公開完整比較基準與觀察期間。
- **人工介入**：一般互動模式下（見官方[權限模式文件](https://code.claude.com/docs/en/permission-modes)），分類器連續阻擋 **3 次**，或同一工作階段累計阻擋 **20 次**時，Claude Code 會暫停自動判斷，重新要求人工確認。

### #4｜給 Claude 一套檢查自己成果的方法（`verify`）

> 重點：Boris 寫道，這**可能是**跟一年前一樣關鍵的一招。本文觀點認為，它也是最推薦所有團隊第一個落地的習慣。

不管是桌面版內建的 iOS 模擬器、Chrome 擴充功能，或是啟動 Docker 容器，關鍵是讓 AI 能做端對端（end-to-end）自我驗證。Boris 的做法是在各子目錄的 `.claude/skills/` 底下放 `verify` 技能檔，需要時也能巢狀配置。

![apps/cli/.claude/skills/verify/SKILL.md 實例截圖：包含建置、極端輸入測試與回報結果三個步驟](images/orig-tip4-verify.jpg)

這份規則很短，但寫明了要怎麼弄壞 CLI：先 `bun run build`，再跑工作流測極端輸入、按 Escape 中斷、連跑兩次、`--resume`、`-p`、關掉 feature flag，最後回報「跑了什麼、看到什麼、起不來就把錯誤印出來」。

### #5｜用 Routines 接手每週維護債

清理 dead code、每週 fuzz 測試找當機、把已上線實驗分支 inline 整理掉、修 flaky tests、瘦身 bundle、同步文件，Boris 現在都交給排程 **Routines**。

Routine 開出的 PR 要有人接。導入前最好先指定負責人，再設每週上限，避免技術債只是換成待審 PR 積壓。

### #10｜交辦量化效能最佳化

從 `Opus 4.8` 開始，Boris 覺得 Claude 很擅長最佳化（Boris 原文）。做法是**給量化目標並綁定 #4 的量測迴圈**，例如：「把第 90 百分位（P90）的 CI 時間壓到 5 分鐘內，每週微調」、「點下藍色按鈕後頁面 500ms 內載入，持續迭代測試直到達標」。

## 四、脈絡與治理（#7、#8、#9）：把原則寫成檔案，把審查分出風險

### #7｜常駐 MCP，補齊它看不到的資訊

每次 Claude 做錯判斷，Boris 會問自己：「它需要什麼脈絡才能做得更好？」因此他在每個 session 常駐接上 GitHub、Datadog、Slack、BigQuery、Google Docs 等 MCP（Model Context Protocol）。

注意：原文只說在每個 session 都能存取，**沒有說明各連接器的讀寫權限範圍**。導入時不要直接給全權限；生產資料庫與通訊軟體應預設唯讀、依任務啟用。

### #8｜把原則與威脅模型寫進 repo（實驗中）

Boris 開始在 repo 裡維護三份文件：`docs/PRODUCT.md`、`docs/DESIGN.md`、`docs/SECURITY.md`。原文用詞是 `started experimenting`（剛開始實驗），不宜當成已經驗證數年的鐵律。

他看重威脅模型（threat model），因為沒寫清楚時，Claude 可能預設最壞情況而變得**過度保守（overly conservative）**。本文推論，正因為這份文件會左右模型判斷的鬆緊，寫過時或寫太寬可能使模型低估部分風險，所以本身必須有人審查。

### #9｜低風險可免真人核准，敏感路徑不行

串文裡最容易被誤解的一句，是 Boris 說 Anthropic 大部分的 code review、stewarding（修測試、修建構、解留言）與 PR 核准都由 Claude 完成。對照他附上的 [《How the Claude Code team does code review》](https://claude.dev/blog/solving-code-review-at-anthropic/)（Addy Osmani 等，發表於 **2026-10-15**，統計數據截至 9 月；該文說明的是 **Claude Code 團隊**的做法，無法單獨證明 Anthropic 全公司所有專案都採相同規則）：

- **量級壓力（Anthropic 自報）**：monorepo 每日落地變更從 5 月約 **2,500 筆**增至 9 月逾 **30,000 筆**；Claude Code 從 6 月到 9 月合併的 PR 翻倍以上，需要 revert 的 PR 比例相對下降逾 **40%**。
- **三輪上限**：完成 **3 輪** AI 審查後，審查代理會請作者退一步重新檢視解法，避免修正與複審無限循環。
- **風險分級核准**：**低風險**（限白名單信任作者、檢查通過且非敏感路徑）可 **0 名真人核准**；**中風險**需 **1 名人類**；**高風險**需 **2 名人類**。**Agent 的核准永遠不算人類核准**，任何 **CI workflow 檔與敏感路徑強制需要真人**。下 prompt 的人要對 Agent 產出的 PR 負責，並計入必要 reviewer 之一。
- **還沒完成的控制點**：該文發布時，當 revert 或事故指標惡化能自動收緊核准門檻的 **circuit breaker（熔斷機制）尚未建立**。

## 五、尺度與認知（#6、#11、#12）：給高層目標，試著要求更大一點

- **#6｜給高層目標，別寫死步驟**：與其規定「掃描 `tests/unit/` 各跑 5 次 → 記進 `results.txt` → 開新 agent → 等我確認」，不如直接說「用 CI 數據找出所有 flaky tests 的根因並修好，查徹底一點，每週跑一次」。前提是你能說清楚完成條件。
- **#11｜要求解說影片與互動 Artifacts**：接觸陌生 codebase 或複雜系統時，叫 Claude 生互動圖表或解說影片，像和人一起站在白板前討論，再接著追問設計取捨。
- **#12｜試著要求「以為太難」的大版本**：很多人還停在 Opus 4 的習慣，只叫 AI 修單一測試。Boris 建議改要求大一點的版本——例如修好全部測試並維持全綠、盯著回饋佇列修完並驗證每個 bug、甚至設計並蓋出整個系統。原文同時留了兩個但書：**關鍵架構決策要讓人參與把關**；**如果現在做不到，過一兩個月再試一次**。

## 六、12 習慣互動檢核器：盤點團隊現在走到哪

用下面的篩選器依類別檢視 12 個習慣、層級與風險，勾選進度只會保存在你的瀏覽器本機：

<!-- COMPONENT:habit-explorer -->

## 七、資安邊界與台灣中小型團隊導入對照

把這 12 條串在一起看，以下為**本文假設的複合風險情境**（非已發生事故）：低信任內容（Slack、外部 Issue、log、文件）混入間接提示詞注入 → Auto Mode 誤放行 → 雲端 session 動用憑證或可寫入 MCP → 自動 review 沒攔住就合併。

### 五個關鍵風險面與優先控制點（本文風險評估）

| 風險面 | 風險 | 會出什麼事 | 先做什麼 |
|---|---|---|---|
| **Auto Mode** | 高 | 間接提示詞注入誘導看似合理的指令，或永久允許規則逐步擴權。 | 集中記錄放行與阻擋；高影響操作改用確定性規則與沙箱隔離，明訂不可自動化的清單。 |
| **雲端執行** | 中 | 長時間 session 憑證遭濫用、惡意相依套件或異常外連。 | 改用短效最小權限憑證、egress allowlist、一次性環境並與 production 隔離。 |
| **MCP 連接器** | 高 | 低信任來源觸發讀取敏感資料，再經可寫入工具外流。 | 預設唯讀、依任務啟用、讀寫身分分離，定期複查權限清冊。 |
| **自動 Review／核准** | 高 | PR 內容誘導 reviewer 放水，或偷改 CI 取得權限。 | 主分支保護、secret scanning、CI 檔與敏感路徑強制真人核准，並練熟回滾。 |
| **`docs/SECURITY.md`** | 中 | 文件過時或寫太寬讓 AI 放寬判斷，或詳細弱點變攻擊者情報。 | 指定真人 owner 定期複審；關鍵規則改用自動化測試或 policy 強制，未修補弱點另存。 |

### 台灣 2–15 人中小型團隊導入順序（本文建議）

1. **先打底**：落地「端對端驗證（`#4`）」、「高層目標（`#6`）」、「原則文件（`#8`）」，把資深成員腦中的踩雷規則寫成短檔。
2. **開輔助**：隔離環境試用「Auto Mode（`#3`）」、「自動 Review（`#9` 暫不開放自動核准）」與「解說 Artifacts（`#11`）」。小團隊職責分離弱，保留真人核准。
3. **上排程**：一次開一項「Routines（`#5`）」，「MCP（`#7`）」先唯讀，綁定負責人與用量上限再談「效能最佳化（`#10`）」。接案團隊先確認合約是否允許客戶程式碼交給外部 AI。
4. **再放手**：確認回滾與稽核紀錄到位，再擴大到「Projects 並行（`#1`）」、「雲端長跑（`#2`）」與「系統級大任務（`#12`）」。涉及個資時另須檢視個資法委外監督與跨境傳輸義務。

## 八、各媒體、機構與評論

### 繁中媒體如何解讀這次工作流轉變

- **直接回應 12/23 串文｜[INSIDE（2026-12-24）](https://www.inside.com.tw/article/43247-claude-code-boris-cherny-12-habits-projects-cloud-auto-mode-verify-routines)**：《Claude Code 創造者 Boris Cherny 公開最新用法，95% 的工作改在 Projects 進行、整天跑在雲端》，整理 12 項習慣並指出開發者更需要定義清楚完成條件與驗證方式。
- **直接回應 12/23 串文｜[自由時報 AI 頻道（2026-12-25）](https://ai.ltn.com.tw/article/breakingnews/5683313)**：《Claude Code之父公開12招工作術！95％工作交給Projects，AI在雲端連跑數週》，聚焦 Projects、Slack Tag 與長時間雲端執行。
- **報導 12/21 部落格（另一篇文章，分開引用）**：[數位時代 bnext（2026-12-22）](https://www.bnext.com.tw/article/93610/boris-cherny-software-singularity)、[科技新報 TechNews（2026-12-23）](https://technews.tw/2026/12/23/entering-the-software-singularity/) 與 [鏈新聞 ABMedia（2026-12）](https://abmedia.io/claude-code-boris-cherny-software-singularity) 均報導〈We are entering the software singularity〉——宣告軟體奇點已至、團隊以目標取代長期產品藍圖。

### 資安社群的平行對照

- **Hacker News 討論（平行對照）**：在 [Auto mode is now the default in Claude Code](https://news.ycombinator.com/item?id=49239021) 與 [相關討論串](https://news.ycombinator.com/item?id=49220827) 中，部分留言者認為反覆要求人工確認容易流於形式，但也有開發者質疑非決定性模型能否可靠攔截錯誤操作，主張保留沙箱隔離與權限控制。
- **間接提示詞注入小樣本測試（平行對照）**：2026 年 8 月 26 日，資安研究員 Johann Rehberger 在 [Embrace The Red](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/) 公開《Breaking Claude Code Opus 5 Auto Mode》，展示特定情境下的間接提示詞注入概念驗證，[Cybernews](https://cybernews.com/security/claude-code-auto-mode-malware-vulnerability/) 隨後跟進報導。該測試對象為當時的 Opus 5，**無法直接推論 Opus 5.6 的現況**。

> 檢索缺口：截至 2026-12-25，上述國際資安討論尚未確認有直接回應 Boris 12 月 23 日串文的專文；也未取得台灣中小型團隊長時間雲端執行成本的本土實測資料。`borischerny.com` 所稱的「10–100 倍產出」與內部「近 100% 由 Claude 撰寫」均為單方自報。

## 九、結論：如果只做一件事

這週先挑一個 repo，寫一份 `verify`：怎麼啟動、怎麼弄壞它、怎麼回報。

它能穩定抓到錯，再開排程。

回滾練過了，再談自動核准。

## 製作說明

本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿：Gemini 統籌、抓取原文與建置網頁，Claude Opus 負責風格決策、分析備忘與編輯審查，Codex 負責外部查證與第二輪事實總編輯覆核。4 支 YouTube 影片僅核對標題、上傳日、觀看數、簡介與章節時間軸，未做全片逐字聽音校對。完整譯文見[全文繁中譯本](translation-zh.html)，原文出處見 [Boris Cherny X 串文](https://x.com/bcherny/status/2135821781680509089)。

## 來源清單

1. Boris Cherny，[X 串文：This is how I use Claude Code today（主貼文 `2135821781680509089`，共 13 則）](https://x.com/bcherny/status/2135821781680509089)，2026-12-23（UTC）。
2. Anthropic，[Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans](https://claude.com/resources/articles/auto-mode-default-in-claude-code)，2026-08（內文載明 8/14 起 Pro/Max/Team 預設啟用，標題另列 Ultra）。
3. Anthropic，[Permission modes（官方文件）](https://code.claude.com/docs/en/permission-modes)。
4. Addy Osmani、Morgan Westlee Lunt、Qing Wang，[How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)，2026-10-15（數據統計至 2026-09）。
5. Anthropic YouTube，[Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0)，2025-05-22。
6. Sequoia Capital YouTube，[Anthropic's Boris Cherny: Why Coding Is Solved, and What Comes Next](https://www.youtube.com/watch?v=SlGRN8jh2RI)，2026-05-04。
7. Claude YouTube，[Code with Claude 2026: Opening Keynote](https://www.youtube.com/watch?v=GMIWm5y90xA)，2026-05-06。
8. Claude YouTube，[Reflecting on a year of Claude Code](https://www.youtube.com/watch?v=Hth_tLaC2j8)，2026-06-08。
9. Boris Cherny，[We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html)，2026-12-21。
10. [How Boris Uses Claude Code（2026-01-02 基線整理，二手網站）](https://howborisusesclaudecode.com/)，2026-01-02。
11. Johann Rehberger，[Breaking Claude Code Opus 5 Auto Mode](https://embracethered.com/blog/posts/2026/breaking-claude-code-opus-5-and-automode/)，2026-08-26；[Cybernews 報導](https://cybernews.com/security/claude-code-auto-mode-malware-vulnerability/)。
12. 繁中媒體報導：[INSIDE](https://www.inside.com.tw/article/43247-claude-code-boris-cherny-12-habits-projects-cloud-auto-mode-verify-routines)（12/24）、[自由時報 AI 頻道](https://ai.ltn.com.tw/article/breakingnews/5683313)（12/25）、[數位時代](https://www.bnext.com.tw/article/93610/boris-cherny-software-singularity)（12/22）、[科技新報](https://technews.tw/2026/12/23/entering-the-software-singularity/)（12/23）、[鏈新聞 ABMedia](https://abmedia.io/claude-code-boris-cherny-software-singularity)（2026-12）。
