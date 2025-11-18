# MCP 伺服器最佳實踐

## 快速參考

### 伺服器命名
- **Python**: `{service}_mcp` (例如：`slack_mcp`)
- **Node/TypeScript**: `{service}-mcp-server` (例如：`slack-mcp-server`)

### 工具命名
- 使用 snake_case，並加上服務前綴
- 格式：`{service}_{action}_{resource}`
- 例如：`slack_send_message`、`github_create_issue`

### 回應格式
- 支援 JSON 和 Markdown 兩種格式
- JSON 用於程式化處理
- Markdown 用於人類可讀性

### 分頁
- 始終遵守 `limit` 參數
- 返回 `has_more`、`next_offset`、`total_count`
- 預設為 20-50 項目

### 傳輸方式
- **Streamable HTTP**：適用於遠端伺服器和多客戶端場景
- **stdio**：適用於本地整合和命令列工具
- 避免使用 SSE（已被 Streamable HTTP 取代）

---

## 伺服器命名慣例

遵循以下標準化的命名模式：

**Python**：使用格式 `{service}_mcp`（小寫加底線）
- 例如：`slack_mcp`、`github_mcp`、`jira_mcp`

**Node/TypeScript**：使用格式 `{service}-mcp-server`（小寫加連字號）
- 例如：`slack-mcp-server`、`github-mcp-server`、`jira-mcp-server`

名稱應該是通用的、清楚描述所整合的服務，容易從工作說明中推導出來，且不包含版本號。

---

## 工具命名和設計

### 工具命名

1. **使用 snake_case**：`search_users`、`create_project`、`get_channel_info`
2. **包含服務前綴**：預期您的 MCP 伺服器可能與其他 MCP 伺服器一起使用
   - 使用 `slack_send_message` 而非只是 `send_message`
   - 使用 `github_create_issue` 而非只是 `create_issue`
3. **面向動作**：以動詞開頭（get、list、search、create 等）
4. **具體明確**：避免使用可能與其他伺服器衝突的通用名稱

### 工具設計

- 工具描述必須清晰明確地描述功能
- 描述必須精確對應實際功能
- 提供工具註釋（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- 保持工具操作專注且具原子性

---

## 回應格式

所有返回資料的工具都應支援多種格式：

### JSON 格式 (`response_format="json"`)
- 機器可讀的結構化資料
- 包含所有可用欄位和中繼資料
- 一致的欄位名稱和類型
- 用於程式化處理

### Markdown 格式 (`response_format="markdown"`，通常為預設值)
- 人類可讀的格式化文字
- 使用標題、列表和格式化來提高清晰度
- 將時間戳記轉換為人類可讀的格式
- 顯示顯示名稱，後面加上括號中的 ID
- 省略冗長的中繼資料

---

## 分頁

對於列出資源的工具：

- **始終遵守 `limit` 參數**
- **實作分頁**：使用 `offset` 或遊標型分頁
- **返回分頁中繼資料**：包含 `has_more`、`next_offset`/`next_cursor`、`total_count`
- **永遠不要將所有結果載入記憶體**：對於大型資料集特別重要
- **預設為合理的限制**：通常為 20-50 項目

分頁回應範例：
```json
{
  "total": 150,
  "count": 20,
  "offset": 0,
  "items": [...],
  "has_more": true,
  "next_offset": 20
}
```

---

## 傳輸選項

### Streamable HTTP

**最適合**：遠端伺服器、網路服務、多客戶端場景

**特性**：
- 透過 HTTP 進行雙向通訊
- 支援多個同時連線的客戶端
- 可部署為網路服務
- 啟用伺服器到客戶端的通知

**何時使用**：
- 同時為多個客戶端提供服務
- 部署為雲端服務
- 與網路應用程式整合

### stdio

**最適合**：本地整合、命令列工具

**特性**：
- 標準輸入/輸出串流通訊
- 設置簡單，無需網路配置
- 作為客戶端的子程序運行

**何時使用**：
- 為本地開發環境建立工具
- 與桌面應用程式整合
- 單一使用者、單一工作階段場景

**注意**：stdio 伺服器不應該記錄到 stdout（使用 stderr 進行記錄）

### 傳輸選擇

| 標準 | stdio | Streamable HTTP |
|-----------|-------|-----------------|
| **部署** | 本地 | 遠端 |
| **客戶端** | 單一 | 多重 |
| **複雜度** | 低 | 中 |
| **即時性** | 否 | 是 |

---

## 資訊安全最佳實踐

### 身份驗證與授權

**OAuth 2.1**：
- 使用來自認可機構的憑證的安全 OAuth 2.1
- 在處理請求前驗證存取令牌
- 只接受專為您伺服器設計的令牌

**API 金鑰**：
- 將 API 金鑰儲存在環境變數中，絕不在程式碼中
- 在伺服器啟動時驗證金鑰
- 身份驗證失敗時提供清楚的錯誤訊息

### 輸入驗證

- 清理檔案路徑以防止目錄遍歷
- 驗證 URL 和外部識別碼
- 檢查參數大小和範圍
- 防止系統呼叫中的命令注入
- 為所有輸入使用架構驗證（Pydantic/Zod）

### 錯誤處理

- 不要向客戶端公開內部錯誤
- 在伺服器端記錄與安全相關的錯誤
- 提供有幫助但不洩露訊息的錯誤訊息
- 錯誤後清理資源

### DNS 重新綁定保護

對於本地運行的 Streamable HTTP 伺服器：
- 啟用 DNS 重新綁定保護
- 驗證所有傳入連線的 `Origin` 標頭
- 綁定到 `127.0.0.1` 而非 `0.0.0.0`

---

## 工具註釋

提供註釋來幫助客戶端理解工具的行為：

| 註釋 | 類型 | 預設值 | 說明 |
|-----------|------|---------|-------------|
| `readOnlyHint` | boolean | false | 工具不修改其環境 |
| `destructiveHint` | boolean | true | 工具可能執行破壞性更新 |
| `idempotentHint` | boolean | false | 使用相同參數的重複呼叫無額外效果 |
| `openWorldHint` | boolean | true | 工具與外部實體互動 |

**重要**：註釋是提示，不是安全保證。客戶端不應該單獨根據註釋做出與安全相關的決定。

---

## 錯誤處理

- 使用標準 JSON-RPC 錯誤代碼
- 在結果物件中回報工具錯誤（而非協議層級的錯誤）
- 提供有幫助、具體的錯誤訊息和建議的後續步驟
- 不要公開內部實作細節
- 正確清理錯誤時的資源

錯誤處理範例：
```typescript
try {
  const result = performOperation();
  return { content: [{ type: "text", text: result }] };
} catch (error) {
  return {
    isError: true,
    content: [{
      type: "text",
      text: `Error: ${error.message}. Try using filter='active_only' to reduce results.`
    }]
  };
}
```

---

## 測試需求

全面的測試應涵蓋：

- **功能測試**：使用有效/無效輸入驗證正確執行
- **整合測試**：測試與外部系統的互動
- **安全性測試**：驗證身份驗證、輸入清理、速率限制
- **效能測試**：檢查在負載下的行為、逾時
- **錯誤處理**：確保正確的錯誤回報和清理

---

## 文件需求

- 提供所有工具和功能的清晰文件
- 包含有效的範例（每個主要功能至少 3 個）
- 記錄安全考慮事項
- 指定所需的權限和存取層級
- 記錄速率限制和效能特性
