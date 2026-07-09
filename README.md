# fable5-model-tiering

一套用於 **Claude Code / Claude Cowork** 的技能（skill），教你如何在保留頂級模型 **Fable 5** 判斷力的同時，把整體 token 成本壓到最低。

核心策略是**模型分層（model tiering）**：讓最貴的 Fable 5 只負責高價值認知（規劃、關鍵架構決策、最終把關／仲裁），把具體執行交給更便宜的 Opus 4.8 / Sonnet 5 / Haiku 5。

> 來源：AI超元域 / win4r — <https://www.youtube.com/watch?v=hIKucifJCvA>（2026-07-08）

## 三種分層模式

| 模式 | 一句話 | 適用 |
|---|---|---|
| **Advisor + Executor** | Fable 5 當顧問、Sonnet 5 當執行者，只在確定方案／錯誤反覆／宣布完成前諮詢一次 | 官方推薦、最省，benchmark 達單獨跑 Fable 5 的 ~92% |
| **Dynamic Workflow** | 主模型設 Fable 5 編排工作流，各階段派不同等級模型 | 多子任務（掃描／彙總／仲裁）按重要性分配 |
| **Plan / OpenSpec → 執行** | Fable 5 生成計畫或規格文檔，人工審查後切便宜模型依規格開發 | 思考重、執行輕的長任務 |

## 內容

- `fable5-model-tiering/` — **可攜版**，精簡 frontmatter（`name` / `description` / `license`），用於 Claude Code 與 Claude Cowork 上傳。
- `fable5-model-tiering-hermes/` — **Hermes 版**，完整 frontmatter（`version`、`author`、`tags`、`related_skills` 等），供 Hermes 生態使用。

兩版正文邏輯完全相同，差別只在 frontmatter 欄位。

## 安裝

**Claude Code**
```bash
cp -R fable5-model-tiering ~/.claude/skills/
```
下次啟動 Claude Code 才會被 skill 載入器掃到（正常行為）。

**Claude Cowork**
將 `fable5-model-tiering/` 壓成 zip（頂層資料夾須為 `fable5-model-tiering`），到 Cowork 的 Skills / Capabilities 上傳。

## 注意

原始影片為中文語音、**無字幕**，斜線指令名（`/advisor`、`/plan`、OpenSpec 觸發等）與模型 ID 由聽寫還原，可能與你當前 Claude Code 版本不完全一致。**分層策略本身可靠**；指令字面請以你版本的 `/help`、`/model` 為準。SKILL.md 內已標「指令待驗證」段。

## License

MIT
