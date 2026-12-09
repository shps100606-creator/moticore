# AGENTS.md — moticore 代理行為守則

給接手這個 repo 的 AI 代理：本文件說明工作規則與導航方式。

---

## 接手順序

1. 確認本文件的 **版本狀態** 區塊 → 確認當前版本與 VP 路徑
2. 讀 `_docs/strategy/ROADMAP.md` → 確認目前版本狀態與下一步方向
3. 讀 `OVERVIEW.md` → 掌握系統架構與現況
4. 讀 `core/STATUS.md` → 確認任務收件匚與偏離記錄
5. 讀 `core/MOTIVE.md` → 確認代理身份與使命

---

**paused 優先於所有自動分流：不得恢復心跳、自行封版或主動延續觀察；只有使用者明確恢復才接續。**

## 版本開發：模式判斷表（framework: agenote-6.1）

Session 首輪依 shared [C0031 startup](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/AGENOTEs/agenote-startup.md) 核對 Git branch/upstream、下方版本狀態與本 repo `AGENOTEs/AGENOTE-INDEX.md` frontmatter `centers`；branch/upstream/工作入口改變時重新啟動。專項授權只執行該專項，保留既有 WN／paused／外部驗收限制。

Fast Path：已知 C/I 由 shared [capability-registry.json](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/capability-registry.json) locator 局部讀 canonical body；未知需求先搜尋 [capabilities.md](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/capabilities.md)，取得單一 active locator 後讀正文執行。零／多命中、locator 失效或 lifecycle 不明時 Recovery Path 查 registry／C0076；治理定義走 C0037，既有能力修改走 C0069。本檔內容／格式走 C0030。GitHub-native 可直接解析時 C0079 NO_BUNDLE；不複製 framework 正文。

| 狀態 | 直接處理方式 |
|---|---|
| sealed／無進行中版本 | 一般對話、已授權專項或既有能力維護；明確核准新版本才呼叫 C0026 |
| planning | C0026 完成 VP／WN |
| execution／repair 且有未完成任務 | C0078 依 current WN 與其必讀清單有界執行 |
| 已核准版本任務完成／ready_to_release | C0029 驗收、封版與發布；產品部署仍依專案既有授權／gate |

版本狀態以 VP frontmatter 為準；目前工作入口以 centers.primary 為準。原有人工、正式環境及部署 gate 不因框架更新解除。查文件先以 rg 定位，再 section/range read。

## 版本狀態

| 項目 | 內容 |
|------|------|
| 當前版本 | v0.8.0 |
| VP 路徑 | `AGENOTEs/VPs/v0.8.0/VP.md`（main）|
| WN 路徑 | `AGENOTEs/VPs/v0.8.0/WN1.md` |
| 版本狀態 | **paused**（2026-07-21 使用者決定暫停專案自動運作，未走封版流程；WN1 兩項任務本身已完成並驗證成功，但 dissolve 極／Giscus 長期穩定性兩項觀察指標未及收斂即暫停。心跳 workflow 的 `schedule` 觸發器已停用，見 VP「覆盤」與 `AGENOTEs/notes/NOTE_MEET_260721_001.md`。下次 session：不需提示封版或繼續觀察，除非使用者主動要求恢復）|
| 最近封版 | v0.7.0（`AGENOTEs/VPs/v0.7.0/VP.md`）|
| 最後更新 | 2026-07-21 |

維護責任：agenote-cvp 建立 WN 後更新；agenote-release 封版後更新。

## 上層文件（指導文件）

規劃寫 VP 時的依據；封版時逐項核對是否需更新。

| 文件 | 位置 | 讀取時機 |
|------|------|---------|
| 共用工具 skill 索引 | claude-skills `capabilities.md`／`capability-registry.json`（current discovery） | 建 VP/WN 任務前，確認有無現成可重用工具 skill |
| 系統架構與現況說明 | `OVERVIEW.md` | 規劃任何版本必讀 |
| 程式碼結構說明書 | `CODEBASE-STRUCTURE.md` | 修改 agent、core authority、memory、workflow 或 web 邊界前；不得因文件整理恢復 paused automation |
| 代理身份與使命 | `core/MOTIVE.md` | 涉及行為規則、決策邏輯異動時必讀 |
| 好奇極追蹤機制 | `core/HORIZON.md` | 涉及 crystallize/dissolve 或好奇極相關開發時 |
| 版本方向與歷程總覽 | `_docs/strategy/ROADMAP.md` | 版本定位不明時 |
| 起點與早期發展紀錄（至 v0.2.2） | `PAPER11.md` | 涉及專案起源、動機論命題背景時參考 |
| 架構演進與三次迴圈診斷（v0.3.0–v0.4.0） | `PAPER12.md` | 涉及自我修改機制、moticore.org 建置、迴圈問題根因時參考 |
| 第四次迴圈與部署凍結根因診斷 | `PAPER13.md` | 涉及 HORIZON 生命週期、部署管線問題時參考 |
| 太極動機架構決策（雙極設計緣起） | `_docs/papers/PAPER1.md` | 涉及 pole（motivation/curiosity/crystallize/dissolve）機制設計時參考 |

---

## 分支規則

- **程式碼變更**：feature branch → PR → merge main
- **版本文件（VP / WN）**：直接建立在 main，不使用 feature branch
- 目前無進行中的 feature branch

---

## 專案作業規則

每次修改前先讀 `docs/agent-project-rules.md`，保留原文件導航、每獨立工作單元立即 push、SHA 核對及禁止事項。入口原子切換作為單一可回復治理單元。

## 區塊登記表（agent-entry-1.0）

| 區塊 | 層 | 定義權 | 欄位值維護者 |
|---|---|---|---|
| 導言 | 直接行動 | C0030 agenote-repoinit | C0030 |
| 接手順序 | 直接行動／條件分流 | C0030 agenote-repoinit | C0030 |
| 版本開發：模式判斷表（framework: agenote-6.1） | 條件分流 | C0030 agenote-repoinit | C0030 |
| 版本狀態 | 現行狀態 | C0030 agenote-repoinit | C0026／C0029 |
| 上層文件（指導文件） | 直接行動／條件分流 | C0030 agenote-repoinit | C0030 |
| 分支規則 | 直接行動／條件分流 | C0030 agenote-repoinit | C0030 |
| 專案作業規則 | 直接行動／條件分流 | C0030 agenote-repoinit | C0030 |
