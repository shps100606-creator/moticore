# moticore 專案作業規則

## 文件導航

| 需要知道 | 去哪裡找 |
|---------|----------|
| 當前版本 / VP 路徑 | 本文件版本狀態區塊（上方）|
| 版本方向 / 下一步 | `_docs/strategy/ROADMAP.md` |
| 各版本覆盤與計畫書 | `AGENOTEs/VPs/<版本號>/` |
| 架構決策與根因分析 | `PAPER11.md`、`PAPER12.md`、`PAPER13.md` |
| 系統架構與規劃 | `OVERVIEW.md` |
| 代理身份與使命 | `core/MOTIVE.md` |
| 當前任務 | `core/STATUS.md` |
| 行動歷史 | `memory/action-log.md` |
| 閱讀進度 | `memory/reading-cursor.json` |
| 閱讀筆記 | `notes/` |

---

## 作業節奏（強制）

每完成一個獨立工作單元後，立即 push 並確認成功，才繼續下一個。

| 任務類型 | 一個單元的定義 |
|---------|---------------|
| 程式碼修復 | 一個功能點 |
| 文件更新 | 一個文件 |
| MOTIVE.md 修改 | 整份文件（不分段 push）|

**禁止：** 讀 N 個 → 改 N 個 → 一起 push
**正確：** 讀一個 → 改一個 → push → 確認成功 → 下一個

---

## 修改前先讀 SHA

使用 `mcp__github__get_file_contents` 讀取檔案時，回傳的 SHA 就是更新時必須提供的 `sha` 參數。讀完立刻更新，不要在讀取和更新之間穿插其他操作（避免 SHA 過期）。

---

## 禁止行為

- 不得直接 push 到 `main`（程式碼變更）；版本文件除外
- 不得在未讀取 STATUS.md 的情況下宣稱已掌握任務狀態
- 不得在未驗證的情況下宣告修復完成
