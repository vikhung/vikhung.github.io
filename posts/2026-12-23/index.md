---
title: Gemini CLI 與 Antigravity CLI 安裝與常用指令（Windows、macOS、Linux）
date: 2026-12-23
category: 技術
tags: [gemini, antigravity, agy, cli, AI, windows, macos, linux]
summary: 分別說明 Google 的 Gemini CLI 與 Antigravity CLI（agy）的差異、安裝、登入與常用指令，並用部落格當範例練習讀專案與改檔。
---
![Gemini CLI 與 Antigravity CLI 安裝與常用指令（Windows、macOS、Linux）](banner.svg)

延續前面整理過的 [Claude Code CLI](#/2026-10-22) 與 [OpenAI Codex CLI](#/2026-12-10)，這篇記錄 Google 生態系裡的兩個終端機 AI 開發助理：**Gemini CLI**（`gemini`）與 **Antigravity CLI**（`agy`）。

在開始安裝前，先釐清兩者的適用對象（2026 年 6 月 18 日調整後）：

- **個人／一般 Google 帳號（含免費版、Google AI Pro / Ultra）**：請改用 **Antigravity CLI（`agy`）**。Google 已將個人端的使用者導向 Antigravity 生態系（底層為 Go，效能與非同步子代理體驗更好，並與 Antigravity App / IDE 共用設定）。
- **企業授權或自行帶 API Key**：**Gemini CLI（`gemini`）**（Node.js 撰寫的開源工具）仍適用於 **Gemini Code Assist Standard / Enterprise** 授權，或使用 **Gemini API Key / Vertex AI** 計費的開發者。

以下比照前一篇 Codex 的結構，分別整理 **Gemini CLI** 與 **Antigravity CLI** 的安裝、登入、常用指令與實作練習。

---

## 一、Gemini CLI（`gemini`）

適合持有 **Gemini API Key**、**Vertex AI** 或 **Gemini Code Assist 企業授權** 的使用者。[Gemini CLI 官方 GitHub](https://github.com/google-gemini/gemini-cli) · [官方文件](https://geminicli.com/docs/)

### 1. 安裝 Gemini CLI

Gemini CLI 需要先安裝 **Node.js 20.0.0 以上版本** 與 `npm`。Windows、macOS 與 Linux 皆可透過以下其中一種方式安裝。

#### npm 全域安裝（Windows、macOS、Linux 通用）

```bash
node --version
npm --version
npm install -g @google/gemini-cli
```

Windows PowerShell 若遇到執行原則限制，可改用 `npm.cmd install -g @google/gemini-cli`。日後更新執行 `npm install -g @google/gemini-cli@latest`。

#### Homebrew（macOS 或 Linux）

```bash
brew install gemini-cli
```

macOS 也可使用 MacPorts：`sudo port install gemini-cli`。

#### 不想全域安裝，直接用 npx 試跑

```bash
npx @google/gemini-cli
```

安裝完成後，開一個新的終端機視窗，執行 `gemini --version` 確認能顯示版本。

### 2. 登入並開啟第一個專案

首次執行 `gemini` 時，會進入互動式驗證流程，依你的計費與帳號類型選擇：

- **Gemini API Key**（Google AI Studio）：先設定環境變數再啟動。
- **Vertex AI**：設定 Google Cloud 專案 ID（`GOOGLE_CLOUD_PROJECT`）後啟動。
- **Sign in with Google**（企業 Gemini Code Assist Standard / Enterprise 授權）：啟動後會開啟瀏覽器完成 OAuth 登入，憑證會快取在 `~/.gemini/`。

```bash
# 範例：使用 Gemini API Key（Linux / macOS）
export GEMINI_API_KEY="你的_API_KEY"

# 範例：使用 Gemini API Key（Windows PowerShell）
$env:GEMINI_API_KEY="你的_API_KEY"
```

接著切到部落格專案根目錄（請換成實際路徑）：

```bash
cd "path/to/vikhung.github.io"
git status --short
gemini
```

進入畫面後，可以先貼這段提示詞，請它只讀取檔案並說明專案結構：

```text
請說明這個部落格的目錄結構、文章如何載入，以及新增文章後如何更新索引。請指出對應的檔案路徑。這次只讀取檔案。
```

提示詞內也支援兩種實用前綴：用 `@檔案路徑` 直接把檔案帶進對話，或用 `!指令` 在不離開介面下執行本機 shell 指令（例如 `!git status`）。

### 3. Gemini CLI 常用終端機指令

| 指令 | 用途 | 範例 |
|---|---|---|
| `gemini` | 開啟互動介面 | `gemini` |
| `gemini -p` | 單次非互動模式（Headless），輸出後離開 | `gemini -p "列出此專案的本機預覽方式"` |
| `gemini -p ... --output-format json` | 以 JSON 格式輸出結果，適合腳本整合 | `gemini -p "整理專案目錄" --output-format json` |
| `gemini --resume` | 接續先前的對話紀錄（也可加編號或 UUID） | `gemini --resume` |
| `gemini --version` | 確認目前安裝的版本 | `gemini --version` |

### 4. Gemini CLI 互動畫面斜線指令

開啟 `gemini` 後，在輸入欄打 `/` 即可查看可用指令：

| 指令 | 用途與使用時機 |
|---|---|
| `/help` | 顯示所有可用指令與說明。 |
| `/auth` | 切換或重新設定驗證方式（API Key / Vertex AI / Google 帳號）。 |
| `/model` | 查看或切換目前使用的 Gemini 模型。 |
| `/init` | 分析目前目錄並自動產生 `GEMINI.md` 專案指示檔，可補上專案慣例與指令。 |
| `/memory` | 管理 `GEMINI.md` 的上下文記憶（支援 `show`、`add`、`refresh`）。 |
| `/chat` | 管理對話存檔（如 `/chat save <名稱>`、`/chat list`、`/chat resume <名稱>`）。 |
| `/compress` | 壓縮目前的對話紀錄，釋放上下文視窗空間。 |
| `/stats` | 查看目前工作階段的 token 使用量、延遲與統計資訊。 |
| `/mcp` | 查看已連線的 MCP（Model Context Protocol）伺服器與工具。 |
| `/tools` | 列出目前可用的內建工具。 |
| `/clear` / `/quit` | 清除畫面對話紀錄，或離開 Gemini CLI（也可用兩次 `Ctrl+C`）。 |

---

## 二、Antigravity CLI（`agy`）

Antigravity CLI（指令為 `agy`）是 Google Antigravity 平台提供的輕量級終端機介面，不需要 Node.js，安裝後即可直接執行，並支援子代理（Subagents）、終端機沙盒與與桌面 App／IDE 一致的權限與設定系統。[Antigravity 官方網站](https://antigravity.google) · [CLI 指令參考](https://antigravity.google/docs/cli/reference)

### 1. 安裝 Antigravity CLI

以下依作業系統選擇官方安裝腳本。

#### Windows（PowerShell）

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

#### Windows（命令提示字元 CMD）

```cmd
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
```

#### macOS 或 Linux

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Unix-like 系統預設會將 `agy` 安裝到 `~/.local/bin/agy`。安裝完成後，開一個新的終端機視窗，執行 `agy --version` 確認版本；若找不到指令，請確認安裝目錄已加入 `PATH`。

### 2. 登入並開啟第一個專案

切到專案根目錄後直接執行 `agy`：

```bash
cd "path/to/vikhung.github.io"
git status --short
agy
```

第一次啟動時會引導你完成登入與初始設定：

- 選擇 **Continue with Google**（個人 Google 帳號或 Google Workspace 帳號）。
- 企業環境也可選擇 **Use enterprise SSO** 或連結 Google Cloud 專案。
- 若是在沒有瀏覽器的遠端／SSH 主機上執行，CLI 會自動偵測並印出授權網址，讓你在本機瀏覽器完成登入。

需要登出時，在 `agy` 介面內輸入 `/logout` 即可清除已儲存的憑證。

進入互動畫面後，同樣可以先貼這段只讀探索提示詞：

```text
請說明這個部落格的目錄結構、文章如何載入，以及新增文章後如何更新索引。請指出對應的檔案路徑。這次只讀取檔案。
```

### 3. Antigravity CLI 常用終端機指令

在終端機執行 `agy --help` 可查詢目前安裝版本支援的所有參數。

| 指令 | 用途 | 範例 |
|---|---|---|
| `agy` | 開啟互動式 TUI 介面 | `agy` |
| `agy -p` / `--print` | 單次非互動模式，直接輸出結果後離開 | `agy -p "列出此專案的本機預覽方式"` |
| `agy --mode` | 指定此次執行的代理模式（`default`、`accept-edits`、`auto`、`plan`） | `agy --mode plan` |
| `agy --model` | 啟動時指定模型 | `agy --model <model-id>` |
| `agy --sandbox` | 強制啟用終端機沙盒隔離 | `agy --sandbox` |
| `agy --version` | 確認目前安裝的版本 | `agy --version` |

### 4. Antigravity CLI 互動畫面斜線指令

開啟 `agy` 後，輸入 `/` 即可開啟指令選單（完整說明可隨時輸入 `/help` 查看）：

| 指令 | 用途與使用時機 |
|---|---|
| `/plan` | 先研究專案並提出分步實作計畫，確認後再動手修改。例：`/plan 規劃如何讓文章列表的搜尋支援多個關鍵字`。 |
| `/model` | 開啟互動選單切換模型與推理強度。 |
| `/permissions` / `/config` | 調整工具執行權限、沙盒與個人偏好設定（設定檔位於 `~/.gemini/antigravity-cli/settings.json`）。 |
| `/diff` | 在互動介面內檢視工作區與 Git 變更，逐檔確認修改內容。 |
| `/agents` | 開啟子代理面板，監控平行執行的背景任務狀態。 |
| `/resume` | 列出並接續先前的對話紀錄。 |
| `/fork` / `/rewind` | 從目前狀態分叉對話，或回溯先前步驟與檔案變更。 |
| `/usage` | 查看目前的方案配額與用量摘要。 |
| `/clear` | 清除畫面並開啟新對話。 |
| `/logout` | 登出目前帳號並清除憑證。 |
| `/help` / `/exit` | 顯示說明，或離開 CLI（也可用 `/quit` 或連按兩次 `Ctrl+D`）。 |

---

## 三、練習一次小修改

無論你使用 **Gemini CLI** 或 **Antigravity CLI**，都可以回到部落格的 Git 目錄，貼上同一段提示詞練習一次安全的小修改：

```text
請在 README.md 的發文流程補上 PowerShell 的本機預覽範例，使用 npm.cmd start。
這次只修改 README.md，完成後簡述修改位置，並用 git diff --check 檢查格式。
```

- 在 **Antigravity CLI（`agy`）**：確認修改後輸入 `/diff` 逐檔檢查；下次想接續對話，回到同目錄啟動 `agy` 後執行 `/resume`。
- 在 **Gemini CLI（`gemini`）**：可在提示詞後用 `!git diff` 確認實際變更；下次想接續工作，在同目錄執行 `gemini --resume`。

---

## 參考連結

- [Gemini CLI 官方 GitHub](https://github.com/google-gemini/gemini-cli)
- [Gemini CLI 官方文件](https://geminicli.com/docs/)
- [Antigravity 官方網站](https://antigravity.google)
- [Antigravity CLI 指令參考](https://antigravity.google/docs/cli/reference)
