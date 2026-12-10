---
title: Claude Code CLI 安裝與常用指令（Windows、macOS、Linux）
date: 2026-10-22
updated: 2026-12-10
category: 技術
tags: [claude-code, cli, AI, windows, macos, linux]
summary: 在 Windows、macOS 或 Linux 原生安裝 Claude Code，從登入、常用指令到第一次修改部落格。
---
![Claude Code CLI 安裝與常用指令（Windows、macOS、Linux）](banner.svg)

朋友問我怎麼安裝 Claude Code，我才發現當初沒把步驟記下來。原本這篇是用 npm 安裝，這次改用 Anthropic 推薦的原生安裝方式，並比照 [Codex CLI 那篇](#/2026-12-10)，用這個部落格示範如何讀專案、改檔和檢查變更。

## 1. 安裝 Claude Code CLI

選擇你的作業系統，執行對應的官方原生安裝指令。原生版不需要 Node.js 或 npm，預設會在背景自動更新。 [Anthropic 官方安裝說明](https://code.claude.com/docs/en/overview)

### Windows（PowerShell）

```powershell
irm https://claude.ai/install.ps1 | iex
```

這行會下載並執行 Anthropic 的官方安裝腳本。Windows 原生環境建議安裝 [Git for Windows](https://git-scm.com/download/win)，讓 Claude Code 可以使用 Bash 工具。也可以用 `winget install Anthropic.ClaudeCode` 安裝，之後預設要用 `winget upgrade Anthropic.ClaudeCode` 更新。 [Windows 安裝說明](https://code.claude.com/docs/en/overview)

### macOS、Linux 或 WSL

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### 確認安裝與從 npm 切換

安裝完成後，開一個新的終端機視窗，執行以下指令。

```bash
claude --version
```

如果找不到 `claude`，先確認使用者家目錄下的 `.local/bin` 有加入 `PATH`。Windows 的預設路徑是 `%USERPROFILE%\.local\bin`。原生版想手動更新時，可以執行 `claude update`。 [安裝疑難排解](https://code.claude.com/docs/en/troubleshoot-install#verify-your-path) · [手動更新方式](https://code.claude.com/docs/en/setup#update-manually)

npm 全域安裝仍可使用。如果是從 npm 版切換，先確認原生版已安裝且可執行，再用 `npm uninstall -g @anthropic-ai/claude-code` 移除 npm 版。在 Windows PowerShell 也可以用 `npm.cmd` 執行。移除後再跑一次 `claude --version`，需要確認實際執行的路徑時，PowerShell 用 `Get-Command claude -All`，macOS 或 Linux 用 `command -v claude`。 [檢查重複安裝](https://code.claude.com/docs/en/troubleshoot-install#check-for-conflicting-installations)

## 2. 登入並開啟第一個專案

第一次執行 `claude` 時，依提示在瀏覽器登入支援 Claude Code 的 Claude 帳號或 Anthropic Console 帳號。也可以在終端機先登入，再確認狀態。

```bash
claude auth login
claude auth status
```

如果是在沒有瀏覽器的 Linux 主機上，可以把終端機顯示的登入網址複製到另一台裝置的瀏覽器。若登入後網頁顯示一次性代碼，依畫面提示貼回終端機。使用 Anthropic Console 計費時，也可以用 `claude auth login --console`，或依官方說明設定 `ANTHROPIC_API_KEY`。 [官方登入說明](https://code.claude.com/docs/en/authentication#log-in-to-claude-code)

接著進到要查看的專案根目錄。以下以部落格為例，請把路徑換成實際存放的位置。`plan` 模式適合先探索專案、討論修改。

```bash
cd "path/to/vikhung.github.io"
git status --short
claude --permission-mode plan
```

進入互動畫面後，可以先貼這段提示詞。

```text
請說明這個部落格的目錄結構、文章怎麼載入，以及新增文章後如何更新索引。請指出對應的檔案路徑，這次只讀取檔案。
```

## 3. 常用終端機指令

這些指令在 PowerShell 或一般終端機執行。用 `claude --help` 可以查目前版本提供的選項。 [官方 CLI 指令參考](https://code.claude.com/docs/en/cli-reference)

| 指令 | 用途 | 範例 |
| --- | --- | --- |
| `claude` | 開啟互動畫面，可以附上第一個任務 | `claude "用繁體中文說明此專案的入口檔"` |
| `claude --continue` | 接續目前目錄最近的對話 | `claude --continue` |
| `claude --resume` | 選擇要接續的對話，也可帶入對話名稱或 ID | `claude --resume` |
| `claude -p` | 執行單次任務，輸出回覆後離開 | `claude -p "列出此專案的本機預覽方式"` |
| `claude doctor` | 檢查安裝和設定 | `claude doctor` |

例如，要從腳本整理目前專案的用途與啟動方式，可以用 `-p` 執行，並用 `--tools` 將內建工具限制在讀取與搜尋。

```bash
claude -p "用繁體中文整理專案用途、啟動方式和主要目錄。" --tools "Read,Glob,Grep"
```

## 4. 互動畫面中的斜線指令

開啟 `claude` 後，在輸入欄打 `/` 可以查看可用指令。 [官方斜線指令參考](https://code.claude.com/docs/en/commands)

| 指令 | 用途與使用時機 |
| --- | --- |
| `/status` | 查看版本、模型、帳號和連線狀態。 |
| `/permissions` | 查看與調整工具的允許、詢問及拒絕規則。工作階段的權限模式可用 `Shift+Tab` 切換。 |
| `/model` | 切換目前對話使用的模型。 |
| `/plan` | 先探索專案，再提出實作計畫。可輸入 `/plan 規劃如何讓文章搜尋支援多個關鍵字`。 |
| `/diff` | 查看工作目錄的 Git 變更，方便逐檔確認。 |
| `/review` | 審查目前的 Git 差異，找出可能的問題。 |
| `/init` | 產生 `CLAUDE.md` 草稿，可補上專案慣例，例如本機預覽指令和何時要重建文章索引。 |

## 5. 練習一次小修改

在部落格的 Git 目錄執行 `claude --permission-mode default`，使用需要手動確認的權限模式，再貼以下提示詞。

```text
請在 README.md 的發文流程補上 PowerShell 的本機預覽範例，使用 npm.cmd start。
這次只修改 README.md，完成後簡述修改位置，並用 git diff --check 檢查格式。
```

看過 Claude Code 提出的改動後，再依提示允許修改。完成後用 `/diff` 確認這次改了哪些檔案，也可以用 `/review` 檢查目前的差異。下次要接續同一個工作，回到同一個目錄執行 `claude --continue`。

如果手邊還沒有專案，也可以像原本的例子一樣，新建一個空資料夾，在裡面啟動 `claude`，請它「用 HTML 和 CSS 做一個簡單的個人網頁」。確認它建立了 `index.html` 後，用瀏覽器開啟就能看成果。
