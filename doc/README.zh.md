最後更新：2026-11-30

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成，英文版請參閱 [這裡](../README.md)。<br>
> 此 skill 的實作內容全由 agent 生成，開發者僅針對 input / output 進行調整。

***

<p align="center">
<strong>WRITE BILINGUAL COMMITS FROM STAGED DIFF WITH STRICT TAG DISCIPLINE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/agenvoy/skill-commit-generate?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

***

> Agent Skill git commit message 產生器，具備中英雙語輸出、依對外契約判定 Breaking 與跨主題拆分提示

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)

## 功能特點

> `/commit-generate` · [完整文件](./doc.zh.md)

- **僅描述 Staged 內容** — 只以 `git diff --cached` 為內容來源，無 staged 變更時直接報錯停止，不回退到工作區。
- **依對外契約判定 Breaking** — 只有 repo 外的使用者照舊用法失效且無相容路徑才升級為 `breaking`，內部改名與同步改完的呼叫端依使用者感受歸為 `feat`、`fix` 或 `refactor`。
- **可解耦才建議拆分** — 觸及 2 個以上主要 Tag 或無關模組時，先確認各主題能各自單獨 build 才列出拆分建議，否則依主要意圖給單一 message。
- **漏 Stage 提醒** — 同模組卻未 stage 的檔案會在 message 前列出，由使用者決定是否補 `git add`。
- **沿用 Repo 的 Scope 與用詞** — 以 `tag(Scope):` 標示主要模組，Scope 名稱與措辭取自 `git log` 與分支名，Tag 選擇仍以規範為準。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    A[並行讀取<br/>diff / status / log / branch] --> B{Staged 為空?}
    B -->|是| E[報錯並停止]
    B -->|否| C[跨主題偵測]
    C --> D[Tag 升級掃描]
    D --> F[輸出雙語 commit message]
```

## 授權

本專案採用 [MIT LICENSE](../LICENSE)。
