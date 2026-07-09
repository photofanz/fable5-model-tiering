---
name: fable5-model-tiering
description: "Use when you want to keep Claude Code's strongest but most expensive model (Fable 5 / top-tier Opus) in the loop without burning its quota. Applies model tiering — Fable 5 for high-value judgment, cheaper models for execution — via three patterns: Advisor+Executor, Dynamic Workflow, and Plan/OpenSpec-then-execute."
version: 1.0.0
author: Jerry (AIC)
license: MIT
metadata:
  hermes:
    tags: [claude-code, model-tiering, cost-optimization, token-saving, advisor, dynamic-workflow, openspec, spec-driven-development]
    related_skills: [plan, writing-plans, subagent-driven-development]
    source: "AI超元域 / win4r — https://www.youtube.com/watch?v=hIKucifJCvA (2026-07-08)"
---

# Fable 5 模型分層省 Token 用法

## Overview

Fable 5（Claude Code 中最強、最貴的頂級模型）很適合複雜代碼庫、系統設計、架構決策、長鏈路推理、疑難 bug 排查與高質量規劃，但單位 token 成本極高。全程硬用 Fable 5 跑「改代碼、跑測試、修小 bug、批量爽文件」既燒錢也沒必要。

核心策略是**模型分層（model tiering）**：讓最貴的 Fable 5 只負責高價值認知（規劃、關鍵架構決策、最終把關／仲裁），把具體執行交給更便宜的 Opus 4.8 / Sonnet 5 / Haiku 5。目標是用最少的 Fable 5 額度，換到接近甚至更好的整體效果。

本技能提供三種可落地的分層模式，全部在 Claude Code 內操作。

> **術語對照**：本技能沿用來源影片的稱呼「Fable 5」＝當前訂閱裡最強最貴的頂級模型。分層梯度由強到弱、由貴到便宜：**Fable 5 ＞ Opus 4.8 ＞ Sonnet 5 ＞ Haiku 5**。實際模型 ID／指令名稱請以你的 Claude Code 版本 `/help` 為準（見下方「指令待驗證」）。

## When to Use

- 你想繼續用 Fable 5 的判斷力，但被它的成本嚇到，想壓低整體 token 消耗。
- 任務有明顯的「思考重／執行輕」結構：規劃或架構決策需要頂級模型，後續實作大量但單純。
- 你要同時跑多個子任務（掃描、彙總、仲裁），想按重要性分配不同等級的模型。

**不要用於**：單純小任務（一個 bugfix、一次 grep）。分層本身有 overhead，小任務直接用便宜模型跑完即可，不必套框架。

## 三種分層模式

### 模式 1：Advisor + Executor（Anthropic 官方推薦，最省）

讓便宜模型當**執行者**，Fable 5 當**顧問（Advisor）**，只在關鍵節點被諮詢一次。

**設定**（指令名以 `/help` 為準）：
1. 用斜線指令把 **Advisor 設為 Fable 5**（影片示範：`/advisor fable5` 類似指令）。
2. 用 `/model` 把**主模型（執行者）設為 Sonnet 5**（`/model sonnet5`）。

**運作機制**：
- Sonnet 5 主模型執行任務。當它遇到下列節點時，會自行決定是否向 Advisor 諮詢：
  - 即將**確定方案**前
  - **錯誤反覆出現**時
  - **即將宣布任務完成**前
  - 你**主動要求**時
- 諮詢時把完整對話發給 Fable 5 Advisor，Advisor 回傳指引，主模型再應用。
- 主模型**不會無條件盲從**：若 Advisor 指引與現況矛盾，會評估而非照單全收；無矛盾則採納、進入下一步。此循環持續到任務徹底完成。

**效益**：官方 benchmark 顯示此組合可達單獨跑 Fable 5 約 **92%** 的分數，而 Fable 5 大約**每個任務只被調用一次**（負責揪偏、規劃、指導），大部分工作由便宜模型完成。

**在任務提示裡明確要求諮詢節點**，例如：
> 請分析這個項目的整體架構，常規閱讀如何組織。在確定架構理解、風險判斷與最終結論前，先諮詢 Fable 5 Advisor。

→ 詳見 `references/advisor.md`。

### 模式 2：Dynamic Workflow（多模型分工協作）

用 Claude Code 的 Dynamic Workflow 讓不同階段派不同等級的子代理（subagent），Fable 5 只碰最重要的一環。

**設定**：
1. 啟用 Dynamic Workflow（影片用某擴充／指令觸發；名稱以你的環境為準）。
2. **主模型設為 Fable 5**：因為主模型負責**編寫 workflow 的編排腳本**，這一步值得用最強模型。
3. 在任務提示裡**指定每個階段用哪個等級的模型**。

**範例任務提示**：
> 用一個 workflow 審查這個項目路徑：第一階段用 Sonnet 5 負責模塊掃描；第二階段用 Opus 4.8 彙總高風險發現；第三階段用 Fable 5 只做最終仲裁。

**影片實測結果**（供規模參考）：
- 階段 1（掃描）：派 10 個 subagent，全用便宜的 Sonnet 5，單 agent 消耗 < 30K token。
- 階段 2（彙總高風險）：派 9 個 subagent，用 Opus 4.8。
- 階段 3（最終仲裁）：派 7 個 subagent，用 Fable 5。
- 合計 ~27 個 subagent、約 7 分鐘完成。Fable 5 只參與最重要的仲裁，整體 token 明顯被平衡掉。

→ 詳見 `references/dynamic-workflow.md`。

### 模式 3：Fable 5 產出計畫／規格，便宜模型執行

用 Fable 5 做最需要腦力的「規劃／寫規格」，產出文檔後**切換到便宜模型執行開發**。兩種子做法：

**3a — Plan 模式**
1. 主模型設為 **Fable 5**。
2. 用 `/plan <任務描述>` 讓 Fable 5 生成**可執行計畫**（會存成檔案，可在 VS Code 開啟審查）。
3. **切換主模型到 Opus 4.8**（`/model`）。
4. 指示 Claude Code 依計畫檔路徑執行；若要更好，可再啟動 Dynamic Workflow 來跑這份計畫。

**3b — OpenSpec 模式（spec-driven development）**
1. 主模型設為 **Fable 5**。
2. 用斜線指令調出 **OpenSpec**，先用**探索（explore）模式**輸入任務，看 Claude Code 的說明。
3. 滿意後讓它**建立 OpenSpec change（規格文檔）**。
4. 審查規格文檔沒問題後，**切換到便宜的 Opus 4.8 / Sonnet 5**。
5. 再次調出 OpenSpec，選 **Apply**，讓 Claude Code 依規格文檔執行開發。

兩種做法都把「最貴的思考」鎖在 Fable 5，把「大量的實作」丟給便宜模型，能大幅節省 Fable 5 額度，同時提升開發效率與質量。OpenSpec 專案：https://github.com/win4r/（來源作者的開源整理）與 OpenSpec 本身的 spec-driven 流程。

→ 詳見 `references/plan-openspec.md`。

## 選哪一種？

| 情境 | 用哪個模式 |
|------|-----------|
| 單一連續任務，想要頂級判斷把關但省錢 | 模式 1 Advisor + Executor |
| 任務可拆成多階段／多子任務，各階段重要性不同 | 模式 2 Dynamic Workflow |
| 想先鎖定「做什麼、怎麼做」再大量實作 | 模式 3 Plan / OpenSpec |
| 小任務（一個 bugfix、一次查詢） | 都不用，直接便宜模型跑完 |

三種可疊加：常見組合是**模式 3 用 Fable 5 出計畫 → 切便宜模型 → 模式 2 用 Dynamic Workflow 執行**。

## 指令待驗證（重要）

來源是中文語音影片，斜線指令名稱由聽寫還原，**可能與你 Claude Code 版本不完全一致**。首次使用務必：
1. 在 Claude Code 執行 `/help` 或輸入 `/` 看指令補全，確認實際的 advisor / model / plan / workflow / openspec 指令名。
2. 確認可用模型 ID（`/model` 列表），把本技能的「Fable 5 / Opus 4.8 / Sonnet 5 / Haiku 5」對應到你環境的真實 ID。
3. Fable 5 若已在訂閱中下架（影片提到延後至 2026-07-12），改用當前最強模型頂替其「顧問／規劃」角色，分層邏輯不變。

## Common Pitfalls

1. **全程用 Fable 5**：最貴且沒必要。分層的重點是它只碰高價值認知。
2. **主模型設錯層級**：模式 2 主模型要是 Fable 5（它編排 workflow）；模式 1／3 執行階段主模型要切成便宜模型。搞反會白燒額度。
3. **忘了在提示裡指定諮詢節點／各階段模型**：Advisor 與 Dynamic Workflow 都靠提示中的明確指派才會照分層跑。
4. **拿聽寫的指令名硬套**：先 `/help` 驗證，別假設 `/advisor`、`/openspec` 一定存在。
5. **規格／計畫沒審查就切模型執行**：模式 3 要先人工檢查 plan／spec 沒問題，再切便宜模型 Apply，否則便宜模型會照錯規格大量產出。
6. **小任務也套框架**：分層有 overhead，小任務直接便宜模型跑完更省。

## Verification Checklist

- [ ] 已用 `/help` 確認 advisor / model / plan / workflow / openspec 的實際指令名
- [ ] 已用 `/model` 確認環境中對應 Fable 5 / Opus 4.8 / Sonnet 5 / Haiku 5 的真實模型 ID
- [ ] 模式 1：Advisor＝Fable 5、主模型＝便宜模型，且提示中寫明諮詢節點
- [ ] 模式 2：主模型＝Fable 5，提示中逐階段指派模型等級
- [ ] 模式 3：Fable 5 出 plan／spec → 人工審查 → 切便宜模型 → 執行／Apply
- [ ] 任務規模符合分層（非小任務）
