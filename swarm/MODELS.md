# 誰適合做什麼（PM 分工時看這張）

原則：**每個模型做它擅長的事，額度緊的留給只有它能做的事。**

| 工具 | `--agent` | `--model` | 官方說它適合 | 在這個團隊裡 |
|---|---|---|---|---|
| Claude Code | `claude` | `fable`（Fable 5.2） | 最高能力；跑好幾小時的 agent、多步驟的研究和分析 | 只給 PM：規劃、分工、判斷、驗收 |
| Claude Code | `claude` | `opus`（Opus 5.5） | 複雜的 agentic coding：長時間自主寫程式、大型重構、複雜的系統工程 | 難的、量大的程式都給它 |
| Claude Code | `claude` | `sonnet`（Sonnet 5.5） | 日常寫程式、資料分析、內容製作，速度和能力兼顧 | 一般的程式和介面 |
| Claude Code | `claude` | `haiku`（Haiku 5.5） | 最低的延遲和價格；大量、直接的工作，subagent 工作 | 量大但單純的：資料表、文字、檢查腳本 |
| Codex | `codex` | 預設（GPT-6.1 Sol） | agentic coding、操作電腦、讀文件 | **只產圖**（Codex 內建產圖工具），額度留給圖 |
| Antigravity | `agy` | 預設（Gemini 4 Neon） | 內建瀏覽器：實際操作網頁、看 console 和 network 錯誤、截圖、量效能、錄影 | **只做實機測試**，額度留給測試 |
| Grok | `grok` | 預設，或 `-m` 指定（例如 `grok-4.7`） | （本機實測，非官方說法）2026-12-12 舊案重審：實際跑程式時抓到別家沒抓到的 Node 測試失敗，但最慢（一件約 17 分）、按用量計費（約 US$0.9／件） | 第二位驗收者、找別家漏掉的錯；老闆指定才開 |
| Cursor | `cursor` | `auto` | （本機規則）只接小任務 | **暫停：老闆目前沒有訂閱，不能用（2026-12-16）**，老闆說有訂閱了才開。之後：小而獨立的雜事 |
| OpenCode | `opencode` | 預設是 opencode 自己設定的模型；`-m provider/model` 指定 | 這台電腦預設是中國大陸的雲端模型（GLM） | **老闆指定才開**，而且不給它看學生或任何個資。2026-12-17 起預設是 Z.AI 的 `zai-coding-plan/glm-5.4`（老闆的 GLM Coding Plan），已實測可用 |
| Pi | `pi` | 預設是 Pi 設定裡的模型（目前 `openai-codex/gpt-6-astra`）；`--model provider/id` 指定 | 會用 OpenAI 的額度，跟 Codex 同一份 | 老闆指定才開 |

- Claude 這邊的額度最寬，**程式一律交給 Claude 的成員**；Codex 和 Antigravity 的額度比較緊，不要叫它們寫程式或做別人也能做的事。
- Claude 要開幾個人看工作量：小案子一個 `opus` 就夠；程式分得開（例如核心和介面）再加一個 `sonnet`；有大量資料或文字再加一個 `haiku`。每多一個人就多一份溝通，不要為了湊人數而加。
- `--model` 填的是那一家自己的模型名稱；不填就用那一家的預設。
- Grok、Cursor、OpenCode、Pi 是這台電腦加上的（2026-12-16），沒有在原作者的範例跑過：Grok 會讀到老闆其他工具的連線設定。第一次用時 PM 要看它貼不貼得上看板，貼不上就 `@pm [blocked]` 回報老闆。
- 所有成員都用「不問同意」的模式開（Claude `bypassPermissions`、Codex yolo、Antigravity `--dangerously-skip-permissions`、Grok `bypassPermissions`、Cursor `--force`、OpenCode `--auto`、Pi 本來就不問）。它們做事不會停下來等人按確認，所以 `RULES.md` 的「花錢、刪東西、裝套件、推 GitHub 要經老闆同意」更要照做。
- 還是會停下來的：Antigravity 在新資料夾第一次開時會問要不要信任這個資料夾，要老闆按。Claude 不會問，因為上層的 `~/Cyclone-System` 已經信任過。

來源（2026-12-07 讀）：

- Claude：<https://platform.claude.com/docs/en/about-claude/models/choosing-a-model>
- GPT-6.1 Sol：<https://openai.com/index/introducing-gpt-6-1-sol/>（這一頁沒有提產圖；產圖是 Codex 工具的功能）
- Antigravity CLI：<https://antigravity.google/docs/features?tab=cli>
