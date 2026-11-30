---
name: commit-generate
description: Generate bilingual (English + Traditional Chinese) commit message from git changes.
---

# Commit Message Generator

從 git diff 產生雙語 commit message（英文 subject + 繁體中文 body）。

## Input

僅處理 staged 變更。若無 staged 檔案，直接報錯並停止，不 fallback 到工作區 diff。

## Steps

1. 同一輪並行取得四份資料（彼此無依賴）：
   - `git diff --cached` — 本次要描述的變更，唯一的內容來源
   - `git status --short` — 找出與 staged 檔案相關但未 stage 的檔案
   - `git log --oneline -10` — 本 repo 實際在用的 tag、scope 詞彙與描述顆粒度
   - `git branch --show-current` — 分支名常帶意圖（`fix/token-expiry`）
2. 若 `git diff --cached` 為空，回應：「目前沒有 staged 變更，請先執行 `git add` 選擇要提交的檔案。」並停止
3. 判斷是否為跨主題變更（見 **Multi-Topic Detection**）
4. 依 **Tag Upgrade Signals** 由上而下掃描訊號，命中即強制升級 Tag，未命中才可依意圖選 lower tag
5. 套用下方規則產生 commit message
6. 若命中跨主題：先輸出拆分建議，再輸出單一概括 message；否則直接輸出 message
7. 輸出為純文字，不加額外說明

**四份資料的權重：** `git diff --cached` 決定寫什麼——message 只描述 staged 的內容，未 stage 的改動不寫進去。`git log` 與分支名只影響**用詞**（同一個模組在既有 log 裡叫什麼、慣用哪個 tag／scope），不影響 Tag 的選擇；**Tag Upgrade Signals** 與 **Output Format** 蓋過 log 裡的任何既有寫法，既有 log 與本規範衝突時以本規範為準。

**未 stage 的相關檔案：** `git status --short` 顯示與 staged 檔案同模組、卻停在 ` M` 的檔案時，在 message 之前加一行提醒並列出檔名。不改變「只描述 staged 內容」的規則——提醒的是使用者可能漏 `git add`，判斷權在他。

## Multi-Topic Detection

**偵測條件（任一命中即視為跨主題）：**

- diff 同時觸及 2 個以上 primary tag 類別（`feat` / `fix` / `refactor` / `breaking` / `security`）
- 變更檔案橫跨 2 個以上語意無關的模組（以一級目錄或套件邊界判斷）
- 單次 commit 包含 3 個以上彼此無關的主題

**無法解耦即不算跨主題：** 命中上述條件後，再檢查各主題能否各自單獨 commit 且每次都能 build、行為完整；任一主題拆開就編譯失敗或功能不完整（共用同一段新程式碼、一方依賴另一方新增的型別或函式、同一 hunk 混著兩個主題），就不算跨主題，不輸出拆分建議，依主要意圖產生單一 message。

| staged 內容 | 判定 |
|---|---|
| 新 API 參數依賴同次新增的權限型別；前端改送新參數 | 無法解耦，單一 commit |
| 欄位改名的 hunk 與新功能落在同一段程式碼 | 無法解耦，單一 commit |
| 新功能與另一模組獨立的 bug 修正，各自都能單獨 build | 可解耦，建議拆分 |

**命中時輸出格式：**

```
⚠️ 偵測到跨主題變更，建議拆分為多次 commit：
- {主題 A 簡述}：{檔案清單}
- {主題 B 簡述}：{檔案清單}

若仍要合併，以下為概括描述：
tag(Scope): English description
tag(Scope): 繁體中文描述
```
（跨多個無法歸納的領域或全域調整時省略 scope，寫為 `tag: ...`。）

**理由：** 單次 commit 應呈現單一意圖。混合主題使 `git log` 難以追溯、`git revert` 無法精準還原、code review 無法聚焦。格式化、純註解補充、依賴升級等輔助性改動可併入主 commit，不視為跨主題。

## Tag Upgrade Signals

**強制升級規則：** 依下列順序由上而下掃描訊號，命中即強制採用對應 Tag；即使其他部分看起來像 feat / update / chore，也不得降級。訊號依判準判斷影響對象，不依 diff 表面形式（「刪了 exported 符號」本身不構成命中）。

### Breaking Signals（命中 → `breaking`）

**判準：** 升級後，repo 以外的使用者或程式照舊方式使用會失敗，且沒有任何相容路徑。只要舊用法仍可用（相容別名、deprecated 但保留、fallback、自動遷移），就不算。本次 diff 內就改完的呼叫端不算；使用者只感受到行為變好或沒感覺的也不算。

「對外」指設計給 repo 以外的人或程式呼叫的契約。只有本 repo 自己的前端、CLI、daemon 互相呼叫的 API 屬內部介面：即使是 HTTP endpoint，只要本次 diff 同步改完所有呼叫端、使用者操作與結果無感，就不算 breaking。移除沒有任何呼叫端讀取的 response 欄位也不算。

對外介面（舊用法完全失效才命中）：

- HTTP API：endpoint 刪除、URL 路徑改、request 必填參數新增、response 欄位移除或型別變、status code 語意變更
- CLI：旗標或子命令刪除、新增必填位置參數、既有旗標語意變更
- 使用者設定與環境變數：刪除既有鍵、新增必填鍵、既有鍵型別／格式變更
- 使用者資料：DB schema、儲存檔案格式改變，既有資料無法讀取
- 函式庫的公開 API（僅限設計給外部 import 的 package）：exported 符號刪除、簽章變更、import path 變更

**不算 breaking：**

- 應用程式內部程式碼：Go `internal/`、未對外發佈的 package、只被本 repo 使用的 exported 符號，即使刪除或改名
- 只供本 repo 內部呼叫的 API（例如 dashboard 呼叫 daemon 的 endpoint），呼叫端在本次 diff 同步更新
- 內部機制重構：使用者照原方式操作、結果相同或更好（例如工具載入方式改變、prompt 結構調整）
- 本次 diff 已同步更新所有呼叫端的簽章變更
- 新介面上線、舊介面仍保留或相容（別名、deprecated、fallback、自動遷移）；之後真正移除舊介面的那次 commit 才算 breaking

不算 breaking 的變更依使用者感受到的方向歸類：

| 方向 | Tag |
|---|---|
| 使用者得到新能力或新體驗（新參數、新模式、新選項） | `feat` |
| 修正錯誤行為（原本壞掉、結果不對、漏洞） | `fix`（安全類命中 Security Signals 用 `security`） |
| 使用者無感：改名、欄位整理、內部 API 調整、相容性替換 | `refactor` |

**範例：**

| diff | 判定 |
|---|---|
| 刪除 `internal/` 下的 exported 函式與欄位，本 repo 呼叫端同步移除 | `remove` 或 `refactor`，非 breaking |
| 內部載入機制改寫，使用者操作與結果不變 | `update` 或 `perf`，非 breaking |
| 新增 `/v2/send`，`/v1/send` 保留並轉呼叫新版 | `feat`，非 breaking |
| 設定鍵改名，讀取時仍接受舊鍵名 | `update`，非 breaking |
| API 新增參數，舊參數改名但仍接受（標為 deprecated） | `feat`，非 breaking |
| 移除 response 中沒有任何呼叫端讀取的欄位 | `refactor`，非 breaking |
| 內部結構欄位改名，本 repo 呼叫端同步改完 | `refactor`，非 breaking |
| 移除對外 HTTP endpoint 且無替代路徑，外部 client 呼叫會 404 | `breaking` |
| 函式庫公開函式回傳型別由 `float64` 改為 struct | `breaking` |

### Security Signals（命中 → `security`，除非同時命中 Breaking）

- 修補注入類漏洞：SQL / XSS / Command / LDAP / Template injection
- 驗證 / 授權邏輯修補：missing auth check、privilege escalation、JWT 驗證缺失
- 敏感資料洩漏：log / response / error message 移除密鑰、token、PII
- 硬編碼密鑰 / token / 預設密碼移除
- CSRF / CORS / CSP / HSTS 相關修補
- 相依套件 CVE 修補（從 `chore: upgrade` 升級為 `security`）

### 未命中時

依 Tag 優先序 `BREAKING` > `FEAT` > `FIX` > `SECURITY` > `UPDATE` > `REFACTOR` > `PERF` > others 中擇一，匹配 diff 的核心意圖。

## Classification Tags

| Tag | 適用情境 |
|-----|----------|
| `feat` | 新功能、新 endpoint、新元件 |
| `fix` | Bug 修正、錯誤處理、nil check |
| `update` | 修改既有行為、參數調整 |
| `add` | 新增檔案/資源（非功能） |
| `remove` | 刪除程式碼或檔案 |
| `refactor` | 重構（行為不變） |
| `perf` | 效能優化 |
| `style` | 格式化、排版 |
| `doc` | 文件、註解 |
| `test` | 測試相關 |
| `chore` | CI/CD、工具、依賴管理 |
| `security` | 安全性修補 |
| `breaking` | 破壞性變更 |

## Output Format
```
tag(Scope): English one-line description
tag(Scope): 繁體中文一句話描述
```
跨多個領域或全域調整（如根目錄設定、依賴升級、CI）時省略 scope，寫為 `tag: ...`。

## Rules

1. **單一 Tag** — 選擇最能代表本次變更核心意圖的 Tag
2. **Tag 優先序** — `BREAKING` > `FEAT` > `FIX` > `SECURITY` > `UPDATE` > `REFACTOR` > `PERF` > others
3. **Scope（大主題）** — 標示主要變更模組或領域，縮寫全大寫、一般詞首字大寫（如 `TUI`、`WebUI`、`CLI`、`MCP`、`API`、`Daemon`、`Agent`、`Tools`、`Hooks`、`Session`、`Config`、`Auth`、`DB`）；優先沿用本 repo 既有 log 的模組名；跨模組或全域調整時省略 scope，且描述內不重複已寫在 scope 的字眼
4. **英文 subject** — imperative mood，不超過 72 字元（Add / Fix / Refactor / Remove / Update）
5. **繁體中文 body** — 不超過 50 字，動詞開頭（新增、修正、重構、移除、優化）
6. **合併相關變更** — 多個小改動歸納為單一描述
7. **單一主題優先** — 一次 commit 表達一個意圖；偵測到跨主題時先警示使用者拆分，再給概括 message

## Examples
```
feat(Runtime): Add Docker environment auto-detection and database path switching
feat(Runtime): 新增 Docker 環境自動偵測與資料庫路徑切換機制

fix(Auth): Fix token expiration not handled correctly during login
fix(Auth): 修正登入時 token 過期未正確處理的問題

refactor(Order): Extract shared validation logic
refactor(Order): 重構訂單模組並抽離共用驗證邏輯

update(API): Set timeout to 30s and pass context through call chain
update(API): 調整 timeout 為 30 秒並加入 context 傳遞

chore: Upgrade Go to 1.22 and update dependencies
chore: 升級 Go 版本至 1.22 並更新相依套件

breaking(API): Remove legacy v1 endpoints, all clients must update
breaking(API): 移除舊版 v1 endpoint，需更新所有 client

security(DB): Fix SQL injection via parameterized queries
security(DB): 修補 SQL injection 漏洞並加入參數化查詢

perf(DB): Optimize batch queries to eliminate N+1 problem
perf(DB): 優化批次查詢減少 N+1 問題
```
