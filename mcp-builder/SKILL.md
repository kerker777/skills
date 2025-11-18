---
name: mcp-builder
description: 建立高品質 MCP (Model Context Protocol) 伺服器的指南，使 LLM 能夠透過精心設計的工具與外部服務互動。在建立 MCP 伺服器以整合外部 API 或服務時使用，可以使用 Python (FastMCP) 或 Node/TypeScript (MCP SDK)。
license: Complete terms in LICENSE.txt
---

# MCP 伺服器開發指南

## 概述

建立 MCP (Model Context Protocol) 伺服器，使 LLM 能夠透過精心設計的工具與外部服務互動。MCP 伺服器的品質取決於它能夠多好地幫助 LLM 完成真實任務。

---

# 流程

## 🚀 高階工作流程

建立高品質的 MCP 伺服器涉及四個主要階段：

### 階段 1：深度研究與規劃

#### 1.1 理解現代 MCP 設計

**API 涵蓋範圍與工作流程工具：**
在全面的 API 端點涵蓋範圍與專門工作流程工具之間取得平衡。工作流程工具可能對特定任務更便利，而全面涵蓋則給予 agent 更大的靈活性來組合操作。效能因用戶端而異——某些用戶端受益於結合基本工具的代碼執行，而其他用戶端則更適合高階工作流程。若有疑慮，應優先考慮全面的 API 涵蓋範圍。

**工具命名與可發現性：**
清楚、具描述性的工具名稱幫助 agent 快速找到正確的工具。使用一致的前綴（例如 `github_create_issue`、`github_list_repos`）與行動導向的命名方式。

**內容管理：**
Agent 受益於簡潔的工具描述與篩選/分頁結果的能力。設計能回傳集中、相關資料的工具。某些用戶端支援代碼執行，可協助 agent 有效地篩選與處理資料。

**可操作的錯誤訊息：**
錯誤訊息應指導 agent 朝解決方案邁進，並提供具體建議與後續步驟。

#### 1.2 研究 MCP 協議文件

**導覽 MCP 規格：**

首先查看網站地圖以尋找相關頁面：`https://modelcontextprotocol.io/sitemap.xml`

然後使用 `.md` 後綴取得特定頁面以取得 Markdown 格式（例如 `https://modelcontextprotocol.io/specification/draft.md`）。

要審查的關鍵頁面：
- 規格概述與架構
- 傳輸機制（可流化 HTTP、stdio）
- 工具、資源與提示定義

#### 1.3 研究框架文件

**建議堆疊：**
- **語言**：TypeScript（高品質的 SDK 支援與在許多執行環境中的良好相容性，例如 MCPB。加上 AI 模型善於生成 TypeScript 代碼，得益於其廣泛的使用、靜態類型與優秀的 linting 工具）
- **傳輸**：遠端伺服器使用可流化 HTTP，採用無狀態 JSON（相比有狀態工作階段與流化回應更易於擴展與維護）。本地伺服器使用 stdio。

**載入框架文件：**

- **MCP 最佳實踐**：[📋 查看最佳實踐](./reference/mcp_best_practices.md) - 核心指南

**針對 TypeScript（推薦）：**
- **TypeScript SDK**：使用 WebFetch 載入 `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md`
- [⚡ TypeScript 指南](./reference/node_mcp_server.md) - TypeScript 模式與範例

**針對 Python：**
- **Python SDK**：使用 WebFetch 載入 `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`
- [🐍 Python 指南](./reference/python_mcp_server.md) - Python 模式與範例

#### 1.4 規劃您的實現

**理解 API：**
檢查服務的 API 文件以識別關鍵端點、身份驗證需求與資料模型。視需要使用網路搜尋與 WebFetch。

**工具選擇：**
優先考慮全面的 API 涵蓋範圍。列出要實現的端點，從最常見的操作開始。

---

### 階段 2：實現

#### 2.1 建立專案結構

查看語言特定指南以了解專案設置：
- [⚡ TypeScript 指南](./reference/node_mcp_server.md) - 專案結構、package.json、tsconfig.json
- [🐍 Python 指南](./reference/python_mcp_server.md) - 模組組織、依賴項

#### 2.2 實現核心基礎設施

建立共享公用程式：
- 具有身份驗證的 API 用戶端
- 錯誤處理協助程式
- 回應格式設定（JSON/Markdown）
- 分頁支援

#### 2.3 實現工具

針對每個工具：

**輸入結構：**
- 使用 Zod (TypeScript) 或 Pydantic (Python)
- 包含限制與清楚的描述
- 在欄位描述中新增範例

**輸出結構：**
- 儘可能為結構化資料定義 `outputSchema`
- 在工具回應中使用 `structuredContent`（TypeScript SDK 功能）
- 協助用戶端理解與處理工具輸出

**工具描述：**
- 功能的簡潔摘要
- 參數描述
- 回傳類型結構

**實現：**
- I/O 操作使用 async/await
- 具有可操作訊息的適當錯誤處理
- 在適用的情況下支援分頁
- 使用現代 SDK 時回傳文字內容與結構化資料

**註解：**
- `readOnlyHint`: true/false
- `destructiveHint`: true/false
- `idempotentHint`: true/false
- `openWorldHint`: true/false

---

### 階段 3：審查與測試

#### 3.1 代碼品質

審查以下內容：
- 無重複代碼（DRY 原則）
- 一致的錯誤處理
- 完整的類型涵蓋
- 清楚的工具描述

#### 3.2 建置與測試

**TypeScript：**
- 執行 `npm run build` 以驗證編譯
- 使用 MCP Inspector 進行測試：`npx @modelcontextprotocol/inspector`

**Python：**
- 驗證語法：`python -m py_compile your_server.py`
- 使用 MCP Inspector 進行測試

查看語言特定指南以了解詳細測試方法與品質檢查清單。

---

### 階段 4：建立評估

在實現 MCP 伺服器後，建立全面的評估來測試其效能。

**載入 [✅ 評估指南](./reference/evaluation.md) 以取得完整評估指南。**

#### 4.1 理解評估目標

使用評估來測試 LLM 是否能夠有效使用您的 MCP 伺服器回答真實、複雜的問題。

#### 4.2 建立 10 個評估問題

為建立有效評估，遵循評估指南中概述的流程：

1. **工具檢查**：列出可用工具並理解其功能
2. **內容探索**：使用唯讀操作探索可用資料
3. **問題生成**：建立 10 個複雜、逼真的問題
4. **答案驗證**：自行解決每個問題以驗證答案

#### 4.3 評估要求

確保每個問題：
- **獨立**：不依賴其他問題
- **唯讀**：僅需要非破壞性操作
- **複雜**：需要多個工具呼叫與深入探索
- **逼真**：基於人們會在乎的真實使用情況
- **可驗證**：可透過字串比較驗證的單一、清楚答案
- **穩定**：答案不會隨時間改變

#### 4.4 輸出格式

使用此結構建立 XML 檔案：

```xml
<evaluation>
  <qa_pair>
    <question>Find discussions about AI model launches with animal codenames. One model needed a specific safety designation that uses the format ASL-X. What number X was being determined for the model named after a spotted wild cat?</question>
    <answer>3</answer>
  </qa_pair>
<!-- More qa_pairs... -->
</evaluation>
```

---

# 參考文件

## 📚 文件庫

在開發期間根據需要載入這些資源：

### 核心 MCP 文件（優先載入）
- **MCP 協議**：從 `https://modelcontextprotocol.io/sitemap.xml` 的網站地圖開始，然後用 `.md` 後綴取得特定頁面
- [📋 MCP 最佳實踐](./reference/mcp_best_practices.md) - 通用 MCP 指南，包含：
  - 伺服器與工具命名慣例
  - 回應格式指南（JSON vs Markdown）
  - 分頁最佳實踐
  - 傳輸選擇（可流化 HTTP vs stdio）
  - 安全性與錯誤處理標準

### SDK 文件（階段 1/2 期間載入）
- **Python SDK**：從 `https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md` 取得
- **TypeScript SDK**：從 `https://raw.githubusercontent.com/modelcontextprotocol/typescript-sdk/main/README.md` 取得

### 語言特定實現指南（階段 2 期間載入）
- [🐍 Python 實現指南](./reference/python_mcp_server.md) - 完整的 Python/FastMCP 指南，包含：
  - 伺服器初始化模式
  - Pydantic 模型範例
  - 使用 `@mcp.tool` 進行工具註冊
  - 完整工作範例
  - 品質檢查清單

- [⚡ TypeScript 實現指南](./reference/node_mcp_server.md) - 完整 TypeScript 指南，包含：
  - 專案結構
  - Zod 結構模式
  - 使用 `server.registerTool` 進行工具註冊
  - 完整工作範例
  - 品質檢查清單

### 評估指南（階段 4 期間載入）
- [✅ 評估指南](./reference/evaluation.md) - 完整評估建立指南，包含：
  - 問題建立指南
  - 答案驗證策略
  - XML 格式規格
  - 範例問題與答案
  - 使用提供的指令碼執行評估
