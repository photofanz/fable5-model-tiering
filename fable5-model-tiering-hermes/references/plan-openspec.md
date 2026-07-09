# 模式 3 詳解：Fable 5 出計畫／規格，便宜模型執行

把「最需要腦力的規劃／寫規格」鎖在 Fable 5，產出文檔後切便宜模型做大量實作。兩種子做法。

## 3a — Plan 模式

1. 主模型設為 **Fable 5**。
2. 用 `/plan <任務描述>` 讓 Fable 5 生成**可執行計畫**。
   - 範例任務：「為這個項目新增 XXX 功能的可執行計畫」。
   - Claude Code 生成後可在 VS Code 開啟審查（會提示打開檔案）。
3. **切換主模型到 Opus 4.8**：`/model opus48`。
4. 指示 Claude Code **依計畫檔路徑執行**（把計畫檔路徑給它）。
5.（可選）想執行得更好，可再**啟動 Dynamic Workflow** 來跑這份計畫，讓 Claude Code 構建工作流執行。

## 3b — OpenSpec 模式（spec-driven development）

OpenSpec 是開源的「規格驅動開發」工作流：先生成規格文檔（change），再依規格執行開發。

1. 主模型設為 **Fable 5**。
2. 斜線指令調出 **OpenSpec**，先用**探索（explore）模式**輸入任務。
   - 範例：「為這個項目新增 XXX（memory backing 之類）」→ 送出。
   - Claude Code 會給出說明。
3. 滿意後讓它**建立 OpenSpec change（規格文檔）**：直接輸入指示讓它創建這個 change。等幾分鐘，Claude Code 產出規格文檔。
4. **人工審查規格文檔**，確認沒問題。
5. **切換主模型到便宜模型**：`/model opus48` 或 `/model sonnet5`。
6. 再次調出 OpenSpec → 找到 **Apply** → 讓 Claude Code 依規格文檔執行開發。

## 為何有效

- 「用最強的 Fable 5 生成規格／計畫，規格完成後切成 Opus 4.8 或 Sonnet 5 依規格開發」＝ 只把最貴的思考花在最有價值的一步。
- 大幅節省 Fable 5 額度，同時因為有明確規格／計畫，反而提升開發效率與質量。

## 要點

- **切模型前一定要人工審查 plan／spec**：便宜模型會照規格大量產出，規格錯就一路錯。
- OpenSpec 開源整理見來源作者：https://github.com/win4r/
- Plan 模式與 OpenSpec 模式擇一即可；OpenSpec 更結構化、適合較大或需長期維護的變更。
