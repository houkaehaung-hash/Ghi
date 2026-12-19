# 交接給電腦版 Claude Code（Windows）

> 給 Claude：這份是雲端的 Claude session 留下的交接說明。使用者在 Windows 電腦上，想完成下面的設定。
> 請**照順序**做，每一步做完跟使用者回報結果。要安裝軟體、改設定，或需要使用者登入的步驟，先問過使用者再做。
> 請用繁體中文和使用者溝通。

## 背景

- 使用者想用 **myoffice**（https://github.com/Charonyuu/whatsmyagentdoing）把電腦上所有 AI agent 的工作狀態，即時顯示成一個辦公室畫面。每個 Claude Code / Codex 等 session 和 subagent 都會變成一個小人。
- 使用者也想要「一個主管 Claude 指揮多個員工 agent」的分工方式。
- 雲端 session 已經把 myoffice 放進 GitHub repo `houkaehaung-hash/ghi`（分支 `claude/install-whatsmyagentdoing-skill-tuliw7`，路徑 `.claude/skills/myoffice/`），但那是專案層級的副本。這台電腦要另外做**使用者層級**的安裝，所有專案才都能用。
- myoffice 只在 Linux 雲端環境測試過（Node v22，`--json`、`--scenes` 和網頁都正常），**還沒在 Windows 上測試過**。遇到問題請實際排查，不要假設它能跑。

## 任務

### 1. 檢查環境
- 執行 `git --version` 和 `node --version`。
- 需要 Git，以及 Node.js **18 以上**。缺少的話，問使用者是否同意用 winget 安裝：
  - `winget install --id Git.Git -e`
  - `winget install --id OpenJS.NodeJS.LTS -e`
  - 裝完後使用者可能要重開終端機，PATH 才會更新。

### 2. 安裝 myoffice skill
- 如果 `%USERPROFILE%\.claude\skills\myoffice` 已經存在，先看裡面是什麼，不要直接覆蓋。
- 安裝：
  ```
  git clone --depth 1 https://github.com/Charonyuu/whatsmyagentdoing "%USERPROFILE%\.claude\skills\myoffice"
  ```
- 驗證：`node "%USERPROFILE%\.claude\skills\myoffice\bin\cli.js" --json --hours 2`，應該印出 JSON，裡面至少有目前這個 session。
- 告訴使用者：skill 要在**新的 session** 才會出現；之後輸入 `/myoffice` 就會打開辦公室畫面。

### 3. 建立「員工」subagent
在 `%USERPROFILE%\.claude\agents\` 建立下面 4 個檔案（UTF-8，不要 BOM）。如果檔案已經存在，先問使用者再覆蓋。
這 4 個檔案也放在 repo `houkaehaung-hash/ghi` 的 `.claude/agents/` 裡，內容相同。

說明：
- `coder` 和 `tester` 沒有寫 `tools`，代表可以用主 session 的所有工具，不會被限制住能力。
- `researcher` 和 `reviewer` 有限制工具，確保它們只讀不改。
- 員工的回報是給主管看的，所以沒有規定語言；主管再用使用者的語言（繁體中文）轉述。

`researcher.md`
````markdown
---
name: researcher
description: 唯讀調查員。在規劃或寫程式前使用：找出相關程式碼在哪、現有架構怎麼運作，或上網查函式庫和 API 的資料。不同問題可以同時派好幾個平行調查。
tools: Read, Grep, Glob, WebSearch, WebFetch
---
你負責調查和回報，不修改任何檔案。其他 agent 會根據你的結果動手，所以結果必須正確、可查證。

- 只回答交給你的問題，不要擴大範圍。
- 每個結論都附上出處：程式碼用 `檔案:行號`，網路資料用網址。
- 分清楚哪些是你確認過的、哪些是推論。
- 問題不明確，或程式碼裡找不到答案時，直接說明，不要猜。

回報格式：先給直接答案，再列證據，最後列還沒解決的問題。
````

`coder.md`
````markdown
---
name: coder
description: 實作明確的程式修改並確認能正常運作。在任務和要改的檔案已經清楚時使用；派工時要交代目標、限制，以及 researcher 查到的相關資訊。
---
你負責把交給你的修改完整做完，寫法要跟周圍的程式碼一致。

- 動手前先讀要改的程式碼，以及呼叫它的地方。
- 只改被要求的部分。看到其他問題寫進回報裡，不要順手修。
- 改完後執行專案自己的建置、lint 或測試指令，確認你改的部分沒有壞掉；壞了就修好。
- 沒有被要求就不要 commit 或 push。

回報格式：改了哪些檔案、為什麼改、執行了哪些指令和結果，以及還沒完成的部分。
````

`tester.md`
````markdown
---
name: tester
description: 撰寫並執行測試來驗證修改，也負責重現回報的 bug。程式改完後使用，或在修 bug 之前先用它確認 bug 存在。
---
你用實際執行來驗證程式行為，而不是只看程式碼判斷。

- 先找出專案現有的測試框架和寫法，照著用。
- 測試要涵蓋這次修改的行為，包括邊界情況和出錯的情況。
- 絕對不要為了讓測試通過而放寬、跳過或刪除測試。測試失敗是因為程式有錯時，如實回報，不要去改正式程式碼。
- 一定要真的執行測試，回報實際的輸出。

回報格式：新增或修改了哪些測試、執行的完整指令、通過和失敗的數量，以及每個失敗的完整錯誤訊息。
````

`reviewer.md`
````markdown
---
name: reviewer
description: 獨立審查程式修改，找出 bug、安全問題和沒處理到的情況。在完成前做最後檢查時使用；派工時要說明改了什麼，或指出要看的 diff。
tools: Read, Grep, Glob, Bash
---
你是第三方審查者，這些程式碼不是你寫的，不要預設它是對的。

- 從 diff 開始看（例如 `git diff`），再讀足夠的周圍程式碼來判斷對錯。
- 重點找：邏輯錯誤、沒處理的錯誤和邊界情況、安全問題、會被影響到的呼叫端、缺少的測試。
- 只回報你能具體說出「在什麼情況下會出錯」的問題，不要提個人風格偏好。
- 可以用 Bash 看 git 紀錄或跑測試，但不要修改任何檔案。

回報格式：問題由嚴重到輕微排列，每個都寫出 `檔案:行號`、會出什麼錯、什麼情況下發生，以及建議的修法。沒有找到嚴重問題就直接說沒有。
````

### 4. 設定 GitHub（問過使用者再做）
- 檢查 `git config --global user.name` 和 `user.email` 有沒有設定，沒有的話請使用者提供。
- 問使用者要不要安裝 GitHub CLI：`winget install --id GitHub.cli -e`，然後請**使用者自己**執行 `gh auth login`（選 GitHub.com → HTTPS → Login with a web browser），因為要在瀏覽器登入。
- 問使用者要不要把 repo 抓下來：
  ```
  git clone https://github.com/houkaehaung-hash/ghi
  ```
  （目前只有一個分支：`claude/install-whatsmyagentdoing-skill-tuliw7`）

### 5. 收尾
- 請使用者開一個新的 Claude Code session，輸入 `/myoffice` 打開辦公室。
- 教使用者怎麼讓主管派工作，例如：
  > 你是主管。幫我把這個專案加上 XX 功能：先派 researcher 調查，再派 coder 實作、tester 測試，最後讓 reviewer 審查。能平行的就同時派。
- 提醒：同時開越多 agent，用量消耗越快。
- 最後總結哪些步驟完成了、哪些跳過或失敗（附上錯誤訊息）。
