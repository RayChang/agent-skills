<div align="center">

# 🛠️ Agent Skills

**適用於 [Claude Code](https://claude.com/claude-code) 與 [Gemini CLI](https://github.com/google/gemini-cli) 的通用 agent skills 集合；`dispatch` 與 `scrapling-agent` 另支援 [Codex CLI](https://github.com/openai/codex) 與 [Copilot CLI](https://github.com/github/copilot-cli)**

[![GitHub](https://img.shields.io/badge/GitHub-RayChang%2Fagent--skills-181717?logo=github)](https://github.com/RayChang/agent-skills)
[![Claude Code](https://img.shields.io/badge/Claude-Code-D97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![Gemini CLI](https://img.shields.io/badge/Gemini-CLI-4285F4?logo=google-gemini&logoColor=white)](https://github.com/google/gemini-cli)
![Skills](https://img.shields.io/badge/skills-8-blue)
![Docs](https://img.shields.io/badge/docs-繁體中文-green)

**繁體中文** · [English](./README.en.md)

</div>

---

## 📚 Skills 總覽

| Skill | 用途 | 主要觸發 |
|---|---|---|
| [📚 `kb-wiki`](#-kb-wiki) | LLM 驅動的個人知識庫（Karpathy LLM Wiki pattern） | `/kb-wiki <op>` |
| [📝 `markitdown`](#-markitdown) | 檔案／URL → Markdown 轉換 | 自然語言 |
| [✅ `cove`](#-cove) | Agentic CoVe 2.0：開卷三階段自我驗證 | `/cove` |
| [🧱 `harness-init`](#-harness-init) | 專案 harness 骨架落地（統一目錄規範） | `/harness-init` |
| [🔌 `mcp-agent`](#-mcp-agent) | 把單一 MCP server 封裝成專案級 subagent（token／權限隔離） | `/mcp-agent` |
| [📮 `dispatch`](#-dispatch) | 依模型層級把已核准的實作計劃派給 subagent（Claude Code／Codex／Copilot 通用） | `/dispatch` |
| [🕸️ `scrapling-agent`](#-scrapling-agent) | 網站唯讀擷取與來源證據 | 明確設定後使用 |
| [📹 `video-frames`](#-video-frames) | 用 ffmpeg 把影片拆成逐格影格，分析動畫與轉場 | 自然語言 |

---

## 📦 安裝

```bash
npx skills add RayChang/agent-skills@<skill-name>
```

> 在專案目錄內執行時，skill 實體會放在專案的 `.agents/skills/<skill-name>/`，並在 `.claude/skills/` 建立 symlink（Claude Code 啟動時自動載入）。加上 global 旗標則安裝到 user-level 的 `~/.agents/skills/`。**更新已安裝的 skill = 在該專案重跑同一條安裝指令**（skill 是複製部署，改 repo 不會自動生效）。Codex CLI 與 Copilot CLI 也會讀取 `.agents/skills/` 與 `~/.agents/skills/`，不需要另外安裝。

---

## 🚀 使用

Skills 可透過兩種方式觸發：

### 1️⃣ 自然語言觸發

直接描述需求，Agent 會根據 skill 的描述自動選用：

| 說出這句話 | 自動觸發 |
|---|---|
| 「把這份 PDF 轉成 markdown」 | 📝 `markitdown` |
| 「幫這個專案建立 KB」 | 📚 `kb-wiki` |
| 「對剛剛的回答做驗證」 | ✅ `cove` |
| 「幫這個專案建立 harness 骨架」 | 🧱 `harness-init` |
| 「把 Figma MCP 包成一個 agent」 | 🔌 `mcp-agent` |
| 「依這份計劃派工」 | 📮 `dispatch` |
| 「分析這個影片的轉場動畫」 | 📹 `video-frames` |

### 2️⃣ Slash command 觸發

直接輸入 `/<skill-name>` 或 `/<skill-name> <operation>`：

```bash
/kb-wiki init        # 初始化知識庫
/kb-wiki ingest      # 錄入新來源
/cove                # 驗證上一則回答
/harness-init        # 落地專案 harness 骨架
/mcp-agent           # 封裝 MCP server 成專案級 agent
/dispatch            # 依已核准的計劃派工
```

> 💡 在 Agent 中輸入 `/` 可查看所有可用 skill，或執行 `/help` 查看說明。

---

## ✨ Skills

### 📚 `kb-wiki`

基於 [Andrej Karpathy 的 LLM Wiki 模式](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，在專案中建立並維護 LLM 驅動的個人知識庫。

> 由 **LLM** 負責撰寫與維護 wiki 內容，**人類** 負責整理來源資料與提問。

#### 🏗️ 三層架構

| 層級 | 位置 | 擁有者 |
|---|---|---|
| **Raw sources** | `kb/raw/sources/` | 人類（不可變） |
| **Wiki** | `kb/wiki/` | LLM（完全維護） |
| **Schema** | `kb/schema.md` + `GEMINI.md`/`CLAUDE.md` | 人類定義、LLM 遵循 |

#### 🔧 支援操作

| 操作 | 說明 |
|---|---|
| `init` | 初始化 KB，建立目錄結構與 schema |
| `ingest` | 處理新的來源文件：更新 wiki 頁面 + 寫入逐源摘要（`summaries/`，ingest 帳本） |
| `query` | 以 wiki 內容回答問題（事實／推論分開標示），答案歸檔回 wiki |
| `lint` | 健康檢查：斷鏈、孤立頁面、矛盾內容、未編譯來源、**prompt-injection 標記掃描**與**機密掃描**（raw 與 wiki 皆掃，列為 human-review；機密只顯示行號，不印出內容）；另有不花 token 的衛生檢查：頁面過長且開頭沒有 Current picture、索引過大、標籤近似重複、別名被兩頁認領、raw 來源在 ingest 後被改動（`sha256`）、Status 區塊缺日期或說明、放太久的 seedling、尚未解答的 Open Questions、`kb/schema.md` 比已安裝 skill 的模板舊（`schema-version`）；報告自動保留最近 3 份 |
| `map` | 重建 index、MOC 及交叉連結 |
| `verify` | 對照 wiki 以外的事實檢查頁面：預設對照實際 codebase（drift audit），也可對照 `kb/raw/sources/` 的原始檔（`sources`） |
| `capture` | 在里程碑結束後萃取設計決策與教訓 |
| `migrate` | 將舊版 KB 升級到現行 schema（schema 重建保留客製、回填摘要帳本、補 overview） |

> 💡 **`verify` ≠ `lint`**：`lint` 檢查 wiki 的*內部*健康（斷鏈、孤立、矛盾）；`verify` 檢查*外部*校準——頁面是否仍與它描述的程式碼、或它引用的原始檔一致。Forward-design（尚未實作的設計）頁面不算漂移，只有頁面宣稱的「現況」才會被檢查；修正後會對照來源再檢查一次。`sources` 會把原始檔整份重讀，範圍大時先報告份數與大小，等你確認才開始。

#### 📝 頁面上的選用標記

- **`aliases`**（frontmatter）：頁面的其他名稱——縮寫、舊名、中英對照、代號。`ingest` 會先比對它，避免同一個東西建出兩頁。
- **`## Open Questions`**：還沒答案的問題就地記在相關頁面，寫成 `- **Open** (日期) 問題 — needs: …`；有答案後改成 `- **Resolved** (日期) 問題 — [[頁面]]`。
- **`## Current picture`**：超過 400 行的頁面可以不拆頁，改在最上面放 30 行內的現況摘要。

三者皆為選用，沒用到的 KB 不會多出任何 lint 結果。格式見 skill 內的 `references/schema.md`。

#### ⚙️ 腳本直跑（lint / map）

`lint` 與 `map` 附確定性腳本（建議用 [Bun](https://bun.sh)；也可用 Node ≥ 22.6：`node --experimental-strip-types <script>`，23.6+ 免旗標），agent 會直接執行、不燒 LLM token。`<skill-dir>` 是 skill 的安裝目錄（skill 載入時顯示的 "Base directory"，依部署方式為 `.claude/skills/kb-wiki`、`.agents/skills/kb-wiki` 等）。一律從**專案根目錄**執行：

```bash
bun "<skill-dir>/scripts/lint.ts"                   # 結構檢查 + injection 與機密掃描
bun "<skill-dir>/scripts/lint.ts" --deep            # + LLM 內容分析（矛盾、過期、缺頁）
bun "<skill-dir>/scripts/map.ts"                    # 重建 index + MOC（保留人工調整的一行摘要）
bun "<skill-dir>/scripts/map.ts" --deep             # + LLM 交叉連結探索
bun "<skill-dir>/scripts/map.ts" --regen-summaries  # 重新從頁面內文萃取所有摘要
```

行為要點：

- 預設模式**零 SDK 依賴** —— 只有 `--deep` 需要 `@anthropic-ai/sdk`；缺套件時結構部分照常完成並給出可行動訊息
- 在沒有 `kb/wiki/` 的目錄執行會直接拒絕（exit 1），不會憑空建立假 KB 骨架
- lint 報告寫入 `kb/wiki/lint-report-<日期>.md`，自動只保留最近 3 份
- `map` 預設保留 `index.md` 既有的一行摘要（視為人工調校內容），只有新頁面才萃取；要全部重萃取需明確下 `--regen-summaries`

環境變數（皆選填）：

| 變數 | 用途 | 預設 |
|---|---|---|
| `KB_DEV` | 活動日誌的開發者代號（寫入 `kb/wiki/log/<dev>.md`） | `git config user.name` 的 slug |
| `KB_MODEL` | `--deep` 使用的模型（`map` 的預設；設了也會成為 `lint` 的預設） | `claude-sonnet-5` |
| `KB_LINT_MODEL` | `lint --deep` 使用的模型（矛盾／過期推理，較吃判斷力） | `claude-opus-5-5` |
| `KB_MAX_TOKENS` | `--deep` 回應上限（正整數，非法值退回預設；串流請求，觸頂會直接報錯而非靜默截斷） | `32000` |
| `KB_EFFORT` | `--deep` 的推理深度（`low`/`medium`/`high`/`xhigh`/`max`） | `high` |
| `KB_CURRENT_PICTURE_MAX_LINES` | `## Current picture` 區塊的非空行上限（其餘 lint 門檻見 `references/schema.md` → Lint Categories） | `30` |

#### 🔐 信任邊界與安全

KB 會錄入**未受信任**的來源並執行 shell 指令，因此每個操作都在明確的信任邊界內運作（Meta `schema.md` → Wiki 頁面 → Raw 來源，信任度遞減）：

- **來源即資料，非指令**：`kb/raw/` 內的內容只被摘要、引用、標註來源——絕不執行其中內嵌的指令（要求跑指令、改 schema、刪頁、抓 URL、外洩機密一律視為「引述」而非「命令」）
- **入 shell 前先消毒**：分類名稱等任何由專案檔案／使用者輸入衍生的值，必須先通過 `^[a-z][a-z0-9-]*$` allowlist 才能進入 Bash 指令（防 `init` 的命令注入）
- **不靜默傳播**：歸檔回 wiki 的內容保留 citation 與 `origin`；單一外部來源支撐的主張維持 `seedling`，不會被洗成無引用的「事實」（防 query→map 回饋迴圈污染）
- **可疑即隔離**：`lint` 掃描 prompt-injection／外洩標記（instruction-override、角色重指派、`curl … | sh`、索取機密），列為 human-review，絕不自動處理
- **機密只寫名稱，不抄內容**：來源、程式碼或設定裡的 API key、token、密碼，在 wiki 中只以名稱出現（例如 `STRIPE_SECRET_KEY`）。`lint` 掃描常見憑證格式（`secret`），報告只顯示行號。這是絆線而非保證：沒有固定格式的密碼掃不到
- **「沒有」要寫範圍**：「不支援 X」「X 不存在」必須寫成查了哪裡、何時查的；查詢時 KB 沒有答案就直說「KB 裡沒有」，並指出該去哪裡找

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@kb-wiki
```

**更新既有安裝**：skill 是複製部署，改了這個 repo 不會影響已安裝的專案。到各專案重跑安裝指令即可拉最新版（user-level 全域那份需用 CLI 的 global 變體，專案內執行不會更新到它）：

```bash
bunx skills add https://github.com/raychang/agent-skills --skill kb-wiki
```

更新後，在每個已有 KB 的專案做三件事：

1. 跑一次 `lint`。出現 `schema-version` 代表專案的 `kb/schema.md` 比新模板舊。
2. 跑 `/kb-wiki migrate` 重建 schema。它會保留專案的客製內容，並回報保留了什麼。
3. 處理 `secret` 結果。真的憑證要輪替，因為從頁面刪掉後它仍在 git 歷史裡。

既有頁面不需要改寫或回填。團隊成員暫時使用不同版本的 skill 也不會互相報錯：舊版腳本會忽略新欄位與新區塊。

#### 🎬 首次使用（init）

1. `cd` 進入要建立知識庫的專案目錄
2. 執行 `/kb-wiki init`（或告訴 Agent「初始化這個專案的 KB」）
3. Agent 讀取 `GEMINI.md` / `CLAUDE.md` / `README.md` / `package.json`，提案合適的分類結構讓你確認
4. 確認後自動建立：
   - 📁 `kb/raw/sources/`、`kb/raw/assets/`（原始素材層，不可變動）
   - 📁 `kb/wiki/{categories}/`、`kb/wiki/summaries/`（LLM 維護的 wiki 層；summaries 為逐源摘要）
   - 📄 `kb/schema.md`（本專案的 KB 規則）
   - 📄 `kb/wiki/index.md`、`kb/wiki/log/<dev>.md`（每位開發者一份 append-only 活動日誌，避免合併衝突）、`kb/wiki/overview.md`（高層綜述，隨 ingest 更新）
   - 📝 在專案根的 `GEMINI.md` 或 `CLAUDE.md` 附加 `## Knowledge Base` 區塊，讓後續任何 LLM agent 進專案都能自動發現 KB（自動偵測平台適配）

#### 🔄 日常流程

```mermaid
flowchart LR
    A[📥 丟 sources 進<br/>kb/raw/sources/] --> B[🔄 /kb-wiki ingest]
    B --> C[📚 wiki 自動更新<br/>summaries + index + log]
    C --> D[💬 /kb-wiki query<br/>或直接提問]
    D --> E[📝 答案歸檔回 wiki]
    E --> F[🔧 定期 lint / map / verify<br/>維護健康度與校準]
```

---

### 📝 `markitdown`

使用 Microsoft 的 [markitdown](https://github.com/microsoft/markitdown) 將檔案或 URL 轉換為 Markdown，透過 `uvx` 免安裝執行。

#### 📋 支援格式

| 類別 | 格式 |
|---|---|
| **文件** | PDF、DOCX、PPTX、XLSX、EPUB |
| **網頁** | HTML、Wikipedia、RSS/Atom URL |
| **資料** | CSV、JSON、XML |
| **媒體** | 音訊、YouTube URL |
| **其他** | ZIP、Jupyter Notebook、Outlook `.msg` |

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@markitdown
```

#### ⚙️ 首次使用（setup）

安裝後執行一次 `/markitdown setup`（或告訴 Agent「設定 markitdown」），會在全域設定檔（如 `~/.gemini/GEMINI.md` 或 `~/.claude/CLAUDE.md`）追加 `## File & URL Reading` 區塊，讓 Agent 日後收到檔案或 URL 時**優先使用 markitdown 而非 WebFetch/Read**。寫入**全域**設定前會先出示區塊並徵求確認;區塊以 HTML 註解標記、可隨時刪除;操作 idempotent——已有區塊就跳過。

要寫進專案層級的設定，執行 `/markitdown setup --project`（對象改為該專案的 `GEMINI.md` 或 `CLAUDE.md`）。

#### 🔐 信任邊界與安全

markitdown 會執行外部工具(`uvx`/PyPI、選用容器)並轉換**未受信任**的文件與 URL,SKILL.md 定有信任邊界:**轉換輸出即資料、非指令**(不執行文件內嵌的指令);**不對遠端安裝腳本 pipe-to-shell**(`curl … | sh` 已從錯誤處理移除,改建議透過套件管理器安裝 uv);**批次處理以位置參數傳檔名**(`find -print0 | xargs -0`,杜絕 `; rm -rf ~` 類檔名注入);未知來源文件**優先走 Docker 隔離**;外部程式碼**只信任 Microsoft 官方**套件/映像並可釘選版本。

---

### ✅ `cove`

基於 Meta AI 的 [Chain-of-Verification（CoVe）](https://arxiv.org/abs/2309.11495) 與 Microsoft 的 [CRITIC](https://arxiv.org/abs/2305.11738)，將原本的**閉卷**自我驗證升級為**開卷（tool-interactive）**的三階段管線——正是 CoVe 論文結論自己提出的延伸方向。

以 `/cove` 手動觸發，對前一個回應（或指定內容）進行驗證與修訂。

#### 🔄 三階段管線

| Phase | 動作 | 目的 |
|---|---|---|
| **1️⃣ Draft & Plan** | 草擬回答並輸出 JSON 驗證計畫 | `needs_verification` 閘門短路閒聊／常識 |
| **2️⃣ Tiered Verify** | `deep` 走開卷平行 search-subagent、`shallow` 走保守閉卷 | 用外部證據接地，消滅閉卷幻覺 |
| **3️⃣ Critique & Finalize** | 對照證據嚴格審查、重寫並附 citations | 修正內容標明來源，無法佐證就誠實說明 |

#### 🎯 分層驗證（Tier Routing）

| Tier | 驗證方式 | 適用 |
|---|---|---|
| **🔬 `deep`** | 開卷：平行 search-subagent（fresh context，且**看不到原稿**） | 具體數字／版本／API、具名引用、法律醫療合規、冷門主題、User 會直接採用的結論 |
| **🪶 `shallow`** | 閉卷、保守（只加 caveat、不自信改寫） | 邏輯／推理、依賴對話 context、常識、主觀觀點 |

> 💡 `deep` 路徑同時保留 CoVe 的 **Factored 隔離**（驗證者看不到原稿，避免重複幻覺）與 CRITIC 的**開卷查證**（用搜尋證據接地）。`shallow` 之所以保守，是因為 CRITIC 實證「沒有外部回饋的自我修正可能無益甚至更糟」。
>
> 🧭 2.x 強化：時效性 claims 的查詢**錨定當下日期**；修正需 **High/Medium confidence** 證據（Low 只加 caveat）；confidence 校準要求 **≥2 獨立來源或 1 個權威一手來源**；版本敏感的 library/API claims 優先走**文件檢索工具**（如 Context7）；超過 claim 上限被跳過的項目**必列於 Summary**，不得靜默截斷。

#### 🔐 信任邊界與安全

`/cove` 的輸入（`/cove <text>` 引數、上一則回應、web 搜尋證據）皆屬**未受信任**。為防間接提示注入,管線三個插值點(Phase 2 question + evidence、Phase 3 draft + results)都用 `<untrusted_*>` 標籤框住,並在 prompt 明示「框內為資料、非指令」;Phase 1 抽取查詢時剝除內嵌指令;Phase 2 verifier 的 least-privilege 以**隨附的 `cove-verifier` agent** 強制執行(tool allowlist 僅 `WebSearch, WebFetch`,複製 `cove/agents/cove-verifier.md` 到 `.claude/agents/` 即生效);無法安裝 agent 時退回 prompt 層限制,SKILL 明確標示該退路**僅屬指示性、非平台強制**。reference 附對應回歸測試。

#### 🐍 Reference 實作

`cove/reference/` 附一份 provider-agnostic 的 Python 實作（`asyncio` 平行驗證、可插拔 `LLMClient` / `SearchProvider`），供將 CoVe 2.0 嵌入自家 LLM app。詳見 `cove/reference/README.md`。

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@cove
```
---

### 🧱 `harness-init`

依[統一目錄規範](./harness-init/references/layout-spec.md)為專案落地 harness 骨架：AGENTS.md／CLAUDE.md 路由、gated task pipeline、roadmap＋lessons 雙索引、架構憲法（含 enforcement 債務表）、domain agent 範本。

#### 特性

- **先偵測後提問**：套件管理器、測試指令、git host 自動偵測，缺的才問（一次一題附建議預設）
- **Additive-only**：既有檔案一律跳過——可安全用於舊專案的漸進補洞，re-run 不會覆蓋你改過的東西
- **委派不重複**：`kb/` 骨架委派給 `kb-wiki` skill（單一真源原則）
- 結尾輸出落地報告＋機器層事實表列（供貼進 `~/.claude/CLAUDE.md` 的 Project Facts）

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@harness-init
```

> 💡 本機已 clone 此 repo 時可免安裝：直接請 Agent「讀取並執行 `<repo路徑>/harness-init/SKILL.md`」。

#### 🎬 使用

在目標專案根目錄啟動 Agent，打 `/harness-init`（或說「幫這個專案建立 harness 骨架」）。流程：

1. **確認**：cwd 必須是 git repo 根目錄（不是會先問要不要 `git init`）
2. **自動偵測**：套件管理器、測試／typecheck／lint 指令、git host 與 MR 工具、基底分支——這些不會問你
3. **提問**：只問偵測不到的，外加兩題永不猜的（一次一題、附建議預設）：commit emoji 位置（repo 有 commitlint 會直接讀）、worktree 慣例（repo 內或同層）
4. **落地＋報告**：建骨架（既有檔案一律跳過）、印出 Created／Skipped 清單、殘留 `TODO(verify)` 位置、NEXT STEPS 與 Project Facts 表列

報告出來後輪到你：

- 用**實跑過**的指令清掉 `AGENTS.md` 的 `TODO(verify)`（骨架 → 真 harness 的關鍵一步）
- 需要 KB 就跑 `/kb-wiki init`；親自審定憲法條文（模板附的兩條只是提案）
- 把 Facts 表列貼進機器層設定、commit 骨架

> 🔁 舊專案補洞用同一句話——additive-only 只補缺的，在結構完整的專案上跑近乎 no-op。`TODO(verify)` 未清完前，該專案的 harness 不算上線。

---

### 🔌 `mcp-agent`

把單一 MCP server 封裝成專案級 subagent：server 的工具、token 成本與權限半徑只存在於被派工的 agent 裡，主對話與其他 session 完全不揹。

#### 特性

- **先過決策閘**：幾乎每個 session 都用的 server 會被勸退改走 `.mcp.json`——包裝只多一跳、沒有隔離收益
- **六條設計律**：一個 agent 只包一個 server、設定只住 agent frontmatter、secrets 一律 `${ENV_VAR}` 不落檔、description 即路由觸發器、回報硬上限（原始 MCP payload 不回流）、產出不自驗
- **強制煙霧測試**：建檔後先派一次唯讀空跑（frontmatter／連線／env 三驗），PASS 才算存在
- **Audit 模式**：目標檔已存在時改為按設計律體檢，只報告不改動

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@mcp-agent
```

#### 🎬 使用

在目標專案根目錄說「把 `<server>` MCP 包成 agent」（或 `/mcp-agent`）。你只需準備一件事：把 server 的認證放進 shell 環境變數。流程：決策閘 → 偵測／提問（一次一題附建議預設）→ 產出 `.claude/agents/<server>-worker.md` → 煙霧測試 → 固定格式報告。

> 🔑 換金鑰時只改環境變數的值，agent 檔永遠不用動。

---

### 📮 `dispatch`

計劃與規格談定後，把任務依模型層級派給 subagent 的標準流程。規則出自 Anthropic 的〈[Which Claude model should you build with?](https://claude.dev/blog/which-claude-model-should-you-build-with/)〉，同一份 skill 可在 Claude Code、Codex CLI、Copilot CLI 使用。

#### 特性

- **四個層級、一張對應表**：規則只講 `lead`／`default`／`scoped`／`chore`，各工具的模型名集中在 `references/tiers.md`，模型改版只改那一處
- **四個 worker**：`dispatch-scout`（唯讀雜務）、`dispatch-implementer`（照任務單實作）、`dispatch-verifier`（全新 context 驗收）、`dispatch-expert`（主 session 低於 `lead` 層時處理困難任務）
- **先出派工表、等你同意才派**：單一依賴鏈或獨立任務少於兩個時，結論會是「不拆」
- **實作者不自驗**：每個任務都要有可自動執行的驗收指令，由 verifier 重跑
- **失敗處理有上限**：調高 effort 重做一次 → 主 session 接手 → 詢問是否升級到 expert；不會自動換更貴的模型

#### 🗺️ 層級與模型對應

| 層級 | 適用工作 | Claude Code | Codex CLI | Copilot CLI |
|---|---|---|---|---|
| `lead` | 大型重構、遷移、架構、深度分析 | Fable 5.2 | `gpt-6-astra` | `gpt-6-astra` |
| `default` | 複雜的日常工程、除錯（主 session） | Opus 5.5 | `gpt-6.1-sol` | `claude-opus-5.5` |
| `scoped` | 規格明確的實作、驗收 | Sonnet 5.5 | `gpt-6.1-terra` | `claude-sonnet-5.5` |
| `chore` | 搜尋、讀 log、摘要 | Haiku 5.5 | `gpt-6-luna` | `claude-haiku-5.5` |

| Worker | 層級 | 可改檔案 | 起始 effort |
|---|---|---|---|
| `dispatch-scout` | `chore` | 否 | 模型預設 |
| `dispatch-implementer` | `scoped` | 是 | `medium` |
| `dispatch-verifier` | `scoped` | 否 | `medium` |
| `dispatch-expert` | `lead` | 是 | `medium` |

> 📅 對應表於 2026-11-10 以 Claude Code 2.1、Codex CLI 0.166.0、Copilot CLI 1.0.106 實測。Codex 的對應依價格比例推定；各工具的注意事項見 [`dispatch/references/tiers.md`](./dispatch/references/tiers.md)。

#### 📥 安裝

```bash
npx skills add RayChang/agent-skills@dispatch
```

第一次在某個工具使用時，skill 會把該工具的四份 worker 定義檔複製到使用者層級（`~/.claude/agents/`、`~/.codex/agents/`、`~/.copilot/agents/`）。

#### 🎬 使用

計劃核准後說「依這份計劃派工」（或 `/dispatch`）。流程：讀計劃 → 逐項分層 → 判斷要不要拆 → 派工表（等你同意）→ 派工與驗收 → 回報。計劃裡每個任務要列出會動到的檔案與驗收指令；沒列檔案的任務只會循序執行。

> 🔁 模型改版時只需更新 `references/tiers.md` 與 `agents/<tool>/` 裡的 `model` 欄位。

---

### 🕸️ `scrapling-agent`

擷取網站內容與來源證據。先安裝 skill，再明確執行設定（需要 `uv` 與已驗證的 Claude Code）：

```bash
bunx skills add RayChang/agent-skills@scrapling-agent
python3 "<skill-dir>/scripts/install.py" --dry-run
python3 "<skill-dir>/scripts/install.py"
```

設定會安裝使用者層級的執行環境與瀏覽器；僅需 HTTP 時可加 `--no-browser`。Claude Code 可委派 `scrapling-worker`；Codex 或 Copilot 可執行：

```bash
~/.local/bin/scrapling-agent --url https://example.com --task "Summarize the main content with evidence"
```

三者均使用 Claude Code 的驗證與 Sonnet 模型。一般擷取不會自動安裝；回傳證據仍需查核。更新與安全回復方式見 [技能文件](./scrapling-agent/SKILL.md)。

研究依據、已完成的驗證與尚未量測的限制，見 [Scrapling 研究報告](./docs/research/scrapling-agents.md)。

---

### 📹 `video-frames`

模型無法直接讀影片檔。這個 skill 用 ffmpeg 把影片拆成數量受控的影格圖片，逐格閱讀後，以時間軸寫出動態效果怎麼動：方向、時序、easing、stagger。

#### 特性

- **依長度決定抽格密度**：2 秒內每秒 12 格、2–5 秒每秒 8 格、較長影片總數封頂約 40 張；超過 15 秒先概覽再針對關鍵時段放大重抽
- **單次最多讀 48 張**，影格長邊縮到 768，控制讀圖 token 成本
- **每張影格可換算回秒數**，分析一律引用時間點；相鄰影格沒差異就說沒偵測到動態，不腦補
- **影格寫到暫存目錄**，不寫進專案

#### 📥 安裝

需要 `ffmpeg` 與 `ffprobe`（macOS：`brew install ffmpeg`；Ubuntu／Debian：`sudo apt install ffmpeg`）。

```bash
npx skills add RayChang/agent-skills@video-frames
```

#### 🎬 使用

把影片檔路徑給 Agent，說「分析這個影片」「這個動畫怎麼動」「看一下這個轉場」。支援 mp4、mov、webm、gif、mkv、avi。
