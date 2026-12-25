# LINE 分享文（5 則純文字，亮點優先）

## 第 1 則：整體反轉（為什麼不再開終端機分頁）

Claude Code 創作者 Boris Cherny 去年還在教你開 5 個終端機分頁平行跑，2026 年 12 月 23 日他直接發文說：「我現在 95% 的工作都在雲端 Projects，幾乎不開 CLI 了。」

這篇深度導讀把他的 12 個最新習慣拆開，對照他過去一年半的 4 支官方演講，也把 Auto Mode 到底擋了多少風險、小團隊該從哪一條開始抄，一次整理成手機好讀的網頁（還附 12 習慣互動檢核器）。

導讀：https://lushinshang.github.io/bcherny-claude-code-2026/
原報告／原文：https://x.com/bcherny/status/2135821781680509089

## 第 2 則：Auto Mode 的紮心數據

你平常跑 AI coding 工具會一直按 yes 嗎？Anthropic 公開數據發現，手動權限提示有 97% 會被人類反射性放行（但審核實作計畫時拒絕率卻有 39%）。

改用 Auto Mode 後，生產環境等級（7+）的非預期傷害從 6.3% 降到 2.4%，團隊 PR 產出還多約 25%。但資安社群也點出關鍵提醒：它只是機率性控制，不是安全邊界，沙箱與最小權限還是不能省。

導讀：https://lushinshang.github.io/bcherny-claude-code-2026/
原報告／原文：https://x.com/bcherny/status/2135821781680509089

## 第 3 則：12 條裡唯一不變的鐵律 — verify

如果明天只能從 Boris Cherny 的 12 個習慣裡學一條，答案是第 4 條：給 AI 一套端對端驗證自己的方法（`.claude/skills/verify/SKILL.md`）。

他直接公開了自家 CLI 的真實驗證檔，核心只有三步：build、刻意用極端輸入與中途中斷試著搞壞它、老實回報結果。有了這層驗證，Routines、效能優化與大任務委派才轉得起來。

導讀：https://lushinshang.github.io/bcherny-claude-code-2026/
原報告／原文：https://x.com/bcherny/status/2135821781680509089

## 第 4 則：別誤讀「PR 大多由 Claude 核准」

很多人轉傳「Anthropic 大多數 PR 由 Claude 核准」，卻漏看了官方工程部落格的關鍵前提：Agent 的核准永遠不算人類核准，CI workflow 與敏感路徑強制要真人把關，而且超過 3 輪沒過就要作者停下來重想。

我們把這 12 條的隱藏前提和台灣 2–15 人中小型團隊的四階段導入順序都整理出來了，免得盲目照搬反而踩雷。

導讀：https://lushinshang.github.io/bcherny-claude-code-2026/
原報告／原文：https://x.com/bcherny/status/2135821781680509089

## 第 5 則：19 個月演進軸＋互動檢核表

把 Boris Cherny 2025 年 5 月的本機 CLI 教學、2026 年 1 月的多開分頁串文、5–6 月的演講，排到 12 月 23 日的雲端 Projects 新工作流，才看得出來工具演化得有多快。

導讀頁內建 13 則串文完整繁中譯本、一年半演進圖，還有可以自己打勾存進瀏覽器的「12 習慣互動檢核器」，點進去測測看你的團隊走到第幾條。

導讀：https://lushinshang.github.io/bcherny-claude-code-2026/
原報告／原文：https://x.com/bcherny/status/2135821781680509089
