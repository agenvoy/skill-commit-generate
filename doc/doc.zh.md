# commit-generate - 技術文件

最後更新：2026-11-30

> 返回 [README](./README.zh.md)

## 前置需求

- 可載入 `SKILL.md` skill 並執行 shell 指令的 agent harness
- Git（需支援 `git diff --cached`、`git status --short`、`git branch --show-current`）
- 目標專案必須是 Git 儲存庫

## 安裝

`<skills-dir>` 為所用 harness 掃描的 skill 目錄。

### 從 GitHub 複製

```bash
git clone https://github.com/agenvoy/skill-commit-generate.git \
    <skills-dir>/commit-generate
```

### 確認安裝

```bash
ls <skills-dir>/commit-generate/SKILL.md
```

安裝完成後，於 harness 中以 `/commit-generate` 呼叫即可。

## 使用方式

### 基本用法

```bash
# 1. 先 stage 要提交的檔案
git add <file1> <file2>

# 2. 於 harness 中呼叫 skill
/commit-generate
```

輸出範例：

```
feat(Runtime): Add Docker environment auto-detection and database path switching
feat(Runtime): 新增 Docker 環境自動偵測與資料庫路徑切換機制
```

skill 只輸出 message，不會執行 `git commit`。

### 漏 Stage 提醒

與 staged 檔案同模組、卻仍停在 ` M` 的檔案會在 message 前列出：

```
⚠️ 以下同模組檔案未 stage：internal/auth/token.go

fix(Auth): Fix token expiration not handled correctly during login
fix(Auth): 修正登入時 token 過期未正確處理的問題
```

message 仍只描述 staged 內容。

### 跨主題變更

staged diff 橫跨無關模組或觸及 2 個以上主要 Tag 時：

```
⚠️ 偵測到跨主題變更，建議拆分為多次 commit：
- 認證模組重構：internal/auth/*.go
- UI 樣式調整：web/styles/*.css

若仍要合併，以下為概括描述：
refactor: Split auth module and adjust UI styles
refactor: 重構認證模組並調整 UI 樣式
```

若各主題無法單獨 build（例如新 API 參數依賴同次新增的型別），則不輸出拆分建議，直接依主要意圖給單一 message。

跨多個無法歸納的領域時省略 scope，寫為 `tag: ...`。

### 無 Staged 變更

```
目前沒有 staged 變更，請先執行 `git add` 選擇要提交的檔案。
```

## 設定參考

### 讀取的資料

| 指令 | 用途 | 影響範圍 |
|------|------|----------|
| `git diff --cached` | 本次要描述的變更 | 唯一內容來源 |
| `git status --short` | 找出同模組但未 stage 的檔案 | 僅產生提醒 |
| `git log --oneline -10` | 既有 tag、scope 詞彙與描述顆粒度 | 僅影響用詞 |
| `git branch --show-current` | 分支名中的意圖 | 僅影響用詞 |

四者彼此無依賴，同一輪並行讀取。`git log` 與分支名不影響 Tag 選擇；與本規範衝突時以規範為準。

### Classification Tags

| Tag | 適用情境 |
|-----|----------|
| `feat` | 新功能、新 endpoint、新元件 |
| `fix` | Bug 修正、錯誤處理、nil check |
| `update` | 修改既有行為、參數調整 |
| `add` | 新增檔案／資源（非功能） |
| `remove` | 刪除程式碼或檔案 |
| `refactor` | 重構（行為不變） |
| `perf` | 效能優化 |
| `style` | 格式化、排版 |
| `doc` | 文件、註解 |
| `test` | 測試相關 |
| `chore` | CI/CD、工具、依賴管理 |
| `security` | 安全性修補 |
| `breaking` | 破壞性變更 |

### Tag 優先序

```
BREAKING > FEAT > FIX > SECURITY > UPDATE > REFACTOR > PERF > others
```

### Breaking 訊號（命中 → `breaking`）

判準：升級後，repo 以外的使用者或程式照舊方式使用會失敗，且沒有任何相容路徑。只要舊用法仍可用（相容別名、deprecated 但保留、fallback、自動遷移）就不算。本次 diff 內已改完的呼叫端不算；使用者只感受到變好或無感的也不算。

| 類別 | 訊號 |
|------|------|
| HTTP API | endpoint 刪除、URL 路徑改、request 新增必填參數、response 欄位移除或型別變、status code 語意變更 |
| CLI | 旗標或子命令刪除、新增必填位置參數、既有旗標語意變更 |
| 使用者設定／環境變數 | 刪除既有鍵、新增必填鍵、既有鍵型別／格式變更 |
| 使用者資料 | DB schema 或儲存檔案格式改變，既有資料無法讀取 |
| 函式庫公開 API | 僅限設計給外部 import 的 package：exported 符號刪除、簽章變更、import path 變更 |

不算 breaking：應用程式內部程式碼（Go `internal/`、未對外發佈的 package、只被本 repo 使用的 exported 符號）、使用者操作與結果不變或更好的內部機制改寫、本次 diff 已同步更新所有呼叫端的簽章變更、新介面上線且舊介面仍保留或相容（之後真正移除舊介面的那次 commit 才算 breaking）。

不算 breaking 的變更依使用者感受到的方向歸類：

| 方向 | Tag |
|------|-----|
| 使用者得到新能力或新體驗（新參數、新模式、新選項） | `feat` |
| 修正錯誤行為（原本壞掉、結果不對、漏洞） | `fix`（命中 Security 訊號用 `security`） |
| 使用者無感：改名、欄位整理、內部 API 調整、相容性替換 | `refactor` |

| diff | 判定 |
|------|------|
| 刪除 `internal/` 下的 exported 函式，本 repo 呼叫端同步移除 | `remove` 或 `refactor` |
| 新增 `/v2/send`，`/v1/send` 保留並轉呼叫新版 | `feat` |
| 設定鍵改名，讀取時仍接受舊鍵名 | `update` |
| 移除對外 HTTP endpoint 且無替代路徑 | `breaking` |
| 函式庫公開函式回傳型別由 `float64` 改為 struct | `breaking` |

### Security 訊號（命中 → `security`，除非同時命中 Breaking）

| 類別 | 訊號 |
|------|------|
| 注入 | SQL / XSS / Command / LDAP / Template injection |
| 驗證授權 | missing auth check、privilege escalation、JWT 驗證缺失 |
| 敏感資料 | 從 log／response／error message 移除密鑰、token、PII |
| 硬編碼 | 移除硬編碼密鑰、token、預設密碼 |
| Web 安全 | CSRF / CORS / CSP / HSTS 修補 |
| CVE | 相依套件 CVE 修補（由 `chore: upgrade` 升級為 `security`） |

### 跨主題判準

任一命中即視為跨主題：

- diff 同時觸及 2 個以上主要 Tag 類別（`feat` / `fix` / `refactor` / `breaking` / `security`）
- 變更檔案橫跨 2 個以上語意無關的模組（以一級目錄或套件邊界判斷）
- 單次 commit 包含 3 個以上彼此無關的主題

命中後再檢查各主題能否各自單獨 commit 且每次都能 build、行為完整；共用同一段新程式碼、一方依賴另一方新增的型別或函式、同一 hunk 混著兩個主題時無法解耦，不算跨主題。

| staged 內容 | 判定 |
|-------------|------|
| 新 API 參數依賴同次新增的權限型別；前端改送新參數 | 無法解耦，單一 commit |
| 欄位改名的 hunk 與新功能落在同一段程式碼 | 無法解耦，單一 commit |
| 新功能與另一模組獨立的 bug 修正，各自都能單獨 build | 可解耦，建議拆分 |

格式化、純註解補充、依賴升級可併入主 commit，不視為跨主題。

### 輸出格式規則

| 規則 | 說明 |
|------|------|
| 格式 | `tag(Scope): English description`／`tag(Scope): 繁體中文描述`；跨模組或全域調整（根目錄設定、依賴升級、CI）省略 scope |
| 單一 Tag | 選擇最能代表核心意圖的 Tag |
| Scope | 主要變更模組或領域；縮寫全大寫、一般詞首字大寫（`TUI`、`CLI`、`API`、`Daemon`、`Auth`、`DB`）；優先沿用既有 log 的模組名，描述內不重複 scope 字眼 |
| 英文 subject | imperative mood，不超過 72 字元 |
| 繁體中文 body | 不超過 50 字，動詞開頭（新增、修正、重構、移除、優化） |
| 合併相關變更 | 多個小改動歸納為單一描述 |
| 單一主題優先 | 跨主題時先警示拆分，再給概括 message |
