# AWS Agentic AI Foundations — Lab 2.x 學習摘要

本資料夾收錄課程 Lab 1、Lab 2 與 Task 2 的學習摘要與原始 Notebook。三個摘要頁風格一致，可直接用瀏覽器開啟，不需要網路或額外套件。

## 檔案

| 檔案 | 主題 | 類型 | 預計時間 |
|---|---|---|---|
| `index.html` | 三個實驗的對照總覽：低程式碼 → 開發輔助 → 自建 Agent | 對照頁（入口） | — |
| `Lab1 Amazon Quick.html` | 用 Amazon Quick 建立 HR 政策 Chat Agent | 摘要頁 | 約 40 分鐘 |
| `Lab2 Kiro.html` | 使用 Kiro AI IDE 加速軟體開發 | 摘要頁 | 約 45 分鐘 |
| `Lab3 Task2.html` | 用 Strands Agents 建立第一個 AI Agent | 摘要頁 | Notebook 6 個步驟 |
| `Task.ipynb` | Task 2 的原始實驗 Notebook | Jupyter Notebook | 與 Lab3 Task2 對應 |

## 三個實驗的關係

由淺到深，逐步把控制權交給程式碼：

1. **Lab 1（Quick）**：不寫程式，用自然語言和 Instructions 設定 Agent，重點是行為邊界（來源限制、轉介真人、不臆測、範圍限制）與知識來源。
2. **Lab 2（Kiro）**：Agent 當開發助手，從聊天、行內建議到委派目標，三層協作。
3. **Task 2（Strands）**：自己用 Python 寫 Agent，加入工具、日誌與模型設定，最後做出食譜助理 RecipeBot。

## 各實驗重點

### Lab 1：Amazon Quick
- 先把 HR 文件放進 Space，Agent 才能引用並分享。
- Instructions 要寫明四道邊界，並測試拒絕與轉介行為。
- 分享 Agent 不等於分享 Space，兩邊都要設定。
- 改完指令要開新對話再測。

### Lab 2：Kiro
- 三層協作：對話、行內建議（Tab 接受）、委派。
- 描述要的結果，不用寫步驟。
- `Always allow` 只適合隔離的練習環境。

### Task 2：Strands Agents
- 模型：Amazon Bedrock 的 Nova Lite（`amazon.nova-lite-v1:0`）。
- 步驟：對話 Agent → 工具（`calculator`、自訂 `@tool`）→ 日誌 → `BedrockModel` 與 temperature → RecipeBot（`ddgs` 網路搜尋）。
- Agent 自行決定要用哪些工具、什麼順序。

## Notebook 注意事項

- 套件安裝（2.1）預設是註解，只在出現 `No module named 'strands'` 時才取消註解。
- 2.6 的 `%pip install ddgs` 需要網路。
- 原 Notebook 的 `weather` 工具回傳字串寫成 `O degree`（英文字母 O），摘要頁已改為數字 `0`；Notebook 本身未修改。
- `websearch` 宣告回傳 `str`，實際回傳 list；DuckDuckGo 搜尋可能被限流。
- 使用 `calculator` 時可能出現 DEPRECATION WARNING，在實驗環境屬預期，可忽略。

## 使用方式

- 摘要頁：建議從 `index.html` 開始，再由卡片連到各實驗；也可直接雙擊 `.html` 檔，用瀏覽器開啟。支援手機與桌機、深色模式，程式碼與提示詞區塊有複製按鈕。
- Notebook：在實驗環境（Jupyter）依序執行各 cell。

## 備註

摘要頁內容整理自 AWS Training and Certification 的實驗說明，細節以官方實驗頁面與原 Notebook 為準。
