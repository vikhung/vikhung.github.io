---
title: OpenAI Codex CLI 安裝與常用指令（Windows、macOS、Linux）
date: 2026-12-10
category: 技術
tags: [openai, codex, cli, AI, windows, macos, linux]
summary: 從安裝、登入到第一次跑任務，用部落格當範例練習讀專案、改檔、審查與自動化。
---
![OpenAI Codex CLI 安裝與常用指令（Windows、macOS、Linux）](banner.svg)


Codex CLI 是 OpenAI 的終端機版程式開發助理。進到專案目錄後，你可以用中文請它解釋程式、修改檔案、執行測試或審查 Git 變更。這篇用這個部落格當範例，從安裝一路走到檢查第一次修改。

## 1. 安裝 Codex CLI

以下選一種方式即可。Windows、macOS 與 Linux 都有官方獨立安裝程式。使用 npm 的方式需要先裝好 Node.js 與 npm。[OpenAI Codex 官方安裝說明](https://github.com/openai/codex#installing-and-running-codex-cli)

### Windows（PowerShell）

```powershell
powershell -ExecutionPolicy Bypass -Command "irm https://chatgpt.com/codex/install.ps1 | iex"
```

這行會下載並執行 OpenAI 的官方安裝腳本。`-ExecutionPolicy Bypass` 套用於這次啟動的 PowerShell 程序。

### macOS 或 Linux

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

macOS 如果已經有 Homebrew，也可以用 `brew install --cask codex` 安裝，之後用 `brew upgrade --cask codex` 更新。

### 已有 Node.js 的人可以用 npm

```bash
node --version
npm --version
npm install -g @openai/codex
```

日後更新 npm 版可執行 `npm install -g @openai/codex@latest`。安裝完成後，開一個新的終端機視窗，執行 `codex --version` 確認能顯示版本。若找不到指令，先確認安裝位置有加到 `PATH`。

## 2. 登入並開啟第一個專案

在終端機執行以下指令，依瀏覽器畫面登入 ChatGPT 帳號。

```bash
codex login
codex login status
```

如果 CLI 跑在沒有瀏覽器的遠端主機，且帳號或工作區已啟用裝置碼登入，可以執行 `codex login --device-auth`，再用另一台裝置開啟畫面顯示的網址、輸入一次性代碼。需要登出時執行 `codex logout`。[官方登入說明](https://learn.chatgpt.com/docs/auth?surface=cli)

接著切到你電腦上的專案根目錄。以下以部落格為例，請把路徑換成你實際存放的位置。

```bash
cd "path/to/vikhung.github.io"
git status --short
codex --sandbox read-only
```

畫面打開後，可以先貼這段提示詞。第一次接觸專案時，先請 Codex 找到入口與資料來源，後續比較容易下達具體的修改需求。

```text
請說明這個部落格的目錄結構、文章如何載入，以及新增文章後如何更新索引。請指出對應的檔案路徑。這次只讀取檔案。
```

## 3. 常用終端機指令

這些指令在 PowerShell 或一般終端機執行。要查目前安裝的版本支援哪些選項，可以用 `codex --help` 或 `codex exec --help`。[官方 CLI 指令參考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

| 指令 | 用途 | 範例 |
|---|---|---|
| `codex` | 開啟互動介面，可附上第一個任務 | `codex "用繁體中文說明此專案的入口檔"` |
| `codex -C` | 直接指定工作目錄 | `codex -C "path/to/vikhung.github.io"` |
| `codex resume` | 從先前的互動工作接續 | `codex resume --last` 恢復目前目錄最近的互動工作 |
| `codex review` | 從終端機發起程式碼審查 | `codex review --uncommitted` 審查目前未提交的變更 |
| `codex exec` | 執行單次任務，適合寫進腳本 | `codex exec --sandbox read-only "列出此專案的本機預覽方式"` |

例如，要將單次任務的最後回覆存成 Markdown，可在 Git 專案根目錄執行下列指令。`-o` 指定輸出檔，`read-only` 限制模型產生的命令對專案檔案的寫入，CLI 仍會把最後一則回覆寫到 `summary.md`。[官方非互動指令參考](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-exec)

```bash
codex exec --sandbox read-only -o summary.md "用繁體中文整理專案用途、啟動方式和主要目錄。"
```

## 4. 互動畫面中的斜線指令

開啟 `codex` 後，在輸入欄打 `/` 就能查看可用選項。下表的指令直接輸入在 Codex 畫面內。[官方斜線指令參考](https://developers.openai.com/codex/cli/slash-commands)

| 指令 | 用途與使用時機 |
|---|---|
| `/status` | 查看目前工作目錄、模型和權限等設定。開始修改前可以先用它確認目錄。 |
| `/permissions` | 選擇這次工作的權限。只想讀程式時可選 `Read Only`，需要修改時再選允許寫入工作區的設定。 |
| `/model` | 選擇可用模型與推理強度。遇到要跨多個檔案追查的問題，可以依選單提高推理強度。 |
| `/plan` | 先討論實作步驟。例：`/plan 規劃如何讓文章列表的搜尋支援多個關鍵字`。 |
| `/diff` | 查看目前的 Git 差異。完成修改後可以逐檔確認實際變動。 |
| `/review` | 審查 Git 變更。例：輸入後選擇審查尚未提交的變更，讓 Codex 找可能的問題。 |
| `/init` | 產生 `AGENTS.md` 草稿。可在裡面補上專案慣例，例如本機預覽指令與何時要重建文章索引。 |

## 5. 練習一次小修改

在部落格的 Git 目錄中開啟 Codex，透過 `/permissions` 選擇允許寫入工作區的設定，再貼以下提示詞。

```text
請在 README.md 的發文流程補上 PowerShell 的本機預覽範例，使用 npm.cmd start。
這次只修改 README.md，完成後簡述修改位置，並用 git diff --check 檢查格式。
```

完成後先輸入 `/diff`，確認只改了 `README.md`。想再檢查有沒有忽略的細節，可接著執行 `/review`，選擇審查未提交的變更。下次想接續同一個工作，回到同一個目錄執行 `codex resume --last`。
