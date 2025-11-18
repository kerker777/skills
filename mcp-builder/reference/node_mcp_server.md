# Node/TypeScript MCP Server 實現指南

## 概述

本文檔提供使用 MCP TypeScript SDK 實現 MCP 伺服器的 Node/TypeScript 特定最佳實踐和範例。涵蓋專案結構、伺服器設定、工具註冊模式、使用 Zod 進行輸入驗證、錯誤處理和完整的工作範例。

---

## 快速參考

### 主要匯入
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import express from "express";
import { z } from "zod";
```

### 伺服器初始化
```typescript
const server = new McpServer({
  name: "service-mcp-server",
  version: "1.0.0"
});
```

### 工具註冊模式
```typescript
server.registerTool(
  "tool_name",
  {
    title: "Tool Display Name",
    description: "What the tool does",
    inputSchema: { param: z.string() },
    outputSchema: { result: z.string() }
  },
  async ({ param }) => {
    const output = { result: `Processed: ${param}` };
    return {
      content: [{ type: "text", text: JSON.stringify(output) }],
      structuredContent: output // Modern pattern for structured data
    };
  }
);
```

---

## MCP TypeScript SDK

官方 MCP TypeScript SDK 提供：
- `McpServer` 類別用於伺服器初始化
- `registerTool` 方法用於工具註冊
- Zod 結構描述整合以進行執行時輸入驗證
- 類型安全的工具處理程式實現

**重要 - 僅使用現代 API：**
- **應該使用**：`server.registerTool()`、`server.registerResource()`、`server.registerPrompt()`
- **不應該使用**：舊的棄用 API，如 `server.tool()`、`server.setRequestHandler(ListToolsRequestSchema, ...)` 或手動處理程式註冊
- `register*` 方法提供更好的類型安全、自動結構描述處理，是推薦的方法

有關完整詳細資訊，請參閱參考資料中的 MCP SDK 文檔。

## 伺服器命名約定

Node/TypeScript MCP 伺服器必須遵循此命名模式：
- **格式**：`{service}-mcp-server`（小寫帶連字符）
- **範例**：`github-mcp-server`、`jira-mcp-server`、`stripe-mcp-server`

伺服器名稱應該：
- 通用的（不與特定功能綁定）
- 描述所整合的服務/API
- 易於從任務描述推斷出來
- 不包含版本號或日期

## 專案結構

為 Node/TypeScript MCP 伺服器建立以下結構：

```
{service}-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts          # 包含 McpServer 初始化的主進入點
│   ├── types.ts          # TypeScript 型別定義和介面
│   ├── tools/            # 工具實現（每個領域一個檔案）
│   ├── services/         # API 用戶端和共用公用程式
│   ├── schemas/          # Zod 驗證結構描述
│   └── constants.ts      # 共用常數（API_URL、CHARACTER_LIMIT 等）
└── dist/                 # 編譯後的 JavaScript 檔案（進入點：dist/index.js）
```

## 工具實現

### 工具命名

使用 snake_case 作為工具名稱（例如，"search_users"、"create_project"、"get_channel_info"），並使用清晰、以動作為導向的名稱。

**避免命名衝突**：包含服務內容以防止重疊：
- 使用 "slack_send_message" 而不是只用 "send_message"
- 使用 "github_create_issue" 而不是只用 "create_issue"
- 使用 "asana_list_tasks" 而不是只用 "list_tasks"

### 工具結構

工具使用 `registerTool` 方法註冊，有以下要求：
- 使用 Zod 結構描述進行執行時輸入驗證和類型安全
- 必須明確提供 `description` 欄位 - JSDoc 註釋不會自動提取
- 明確提供 `title`、`description`、`inputSchema` 和 `annotations`
- `inputSchema` 必須是 Zod 結構描述物件（不是 JSON 結構描述）
- 明確型別化所有參數和傳回值

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({
  name: "example-mcp",
  version: "1.0.0"
});

// Zod schema for input validation
const UserSearchInputSchema = z.object({
  query: z.string()
    .min(2, "Query must be at least 2 characters")
    .max(200, "Query must not exceed 200 characters")
    .describe("Search string to match against names/emails"),
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip for pagination"),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
}).strict();

// Type definition from Zod schema
type UserSearchInput = z.infer<typeof UserSearchInputSchema>;

server.registerTool(
  "example_search_users",
  {
    title: "Search Example Users",
    description: `在 Example 系統中按名稱、電子郵件或團隊搜尋使用者。

此工具在 Example 平台上的所有使用者設定檔中搜尋，支援部分符合和各種搜尋篩選。它不會建立或修改使用者，只搜尋現有的使用者。

參數：
  - query (string)：搜尋字串，符合名稱/電子郵件
  - limit (number)：最大傳回結果數，介於 1-100 之間（預設值：20）
  - offset (number)：分頁要跳過的結果數（預設值：0）
  - response_format ('markdown' | 'json')：輸出格式（預設值：'markdown'）

傳回值：
  針對 JSON 格式：具有以下結構描述的結構化資料：
  {
    "total": number,           // 找到的符合項目總數
    "count": number,           // 此回應中的結果數
    "offset": number,          // 目前的分頁位移
    "users": [
      {
        "id": string,          // 使用者 ID（例如，"U123456789"）
        "name": string,        // 全名（例如，"John Doe"）
        "email": string,       // 電子郵件地址
        "team": string,        // 團隊名稱（選用）
        "active": boolean      // 使用者是否為作用中
      }
    ],
    "has_more": boolean,       // 是否有更多可用的結果
    "next_offset": number      // 下一頁的位移（如果 has_more 為 true）
  }

範例：
  - 使用條件："找到所有行銷團隊成員" -> 參數帶有 query="team:marketing"
  - 使用條件："搜尋 John 的帳戶" -> 參數帶有 query="john"
  - 不使用條件：您需要建立使用者（改用 example_create_user）

錯誤處理：
  - 如果請求過多（429 狀態），傳回 "Error: Rate limit exceeded"
  - 如果搜尋傳回空結果，傳回 "No users found matching '<query>'"`,
    inputSchema: UserSearchInputSchema,
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true
    }
  },
  async (params: UserSearchInput) => {
    try {
      // 輸入驗證由 Zod 結構描述處理
      // 使用驗證的參數進行 API 請求
      const data = await makeApiRequest<any>(
        "users/search",
        "GET",
        undefined,
        {
          q: params.query,
          limit: params.limit,
          offset: params.offset
        }
      );

      const users = data.users || [];
      const total = data.total || 0;

      if (!users.length) {
        return {
          content: [{
            type: "text",
            text: `No users found matching '${params.query}'`
          }]
        };
      }

      // 準備結構化輸出
      const output = {
        total,
        count: users.length,
        offset: params.offset,
        users: users.map((user: any) => ({
          id: user.id,
          name: user.name,
          email: user.email,
          ...(user.team ? { team: user.team } : {}),
          active: user.active ?? true
        })),
        has_more: total > params.offset + users.length,
        ...(total > params.offset + users.length ? {
          next_offset: params.offset + users.length
        } : {})
      };

      // 根據要求的格式格式化文本表示
      let textContent: string;
      if (params.response_format === ResponseFormat.MARKDOWN) {
        const lines = [`# User Search Results: '${params.query}'`, "",
          `Found ${total} users (showing ${users.length})`, ""];
        for (const user of users) {
          lines.push(`## ${user.name} (${user.id})`);
          lines.push(`- **Email**: ${user.email}`);
          if (user.team) lines.push(`- **Team**: ${user.team}`);
          lines.push("");
        }
        textContent = lines.join("\n");
      } else {
        textContent = JSON.stringify(output, null, 2);
      }

      return {
        content: [{ type: "text", text: textContent }],
        structuredContent: output // 結構化資料的現代模式
      };
    } catch (error) {
      return {
        content: [{
          type: "text",
          text: handleApiError(error)
        }]
      };
    }
  }
);
```

## Zod 輸入驗證結構描述

Zod 提供執行時型別驗證：

```typescript
import { z } from "zod";

// 帶有驗證的基本結構描述
const CreateUserSchema = z.object({
  name: z.string()
    .min(1, "Name is required")
    .max(100, "Name must not exceed 100 characters"),
  email: z.string()
    .email("Invalid email format"),
  age: z.number()
    .int("Age must be a whole number")
    .min(0, "Age cannot be negative")
    .max(150, "Age cannot be greater than 150")
}).strict();  // 使用 .strict() 禁止額外欄位

// 列舉
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

const SearchSchema = z.object({
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format")
});

// 具有預設值的選用欄位
const PaginationSchema = z.object({
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip")
});
```

## 回應格式選項

支援多個輸出格式以提供彈性：

```typescript
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

const inputSchema = z.object({
  query: z.string(),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
});
```

**Markdown 格式**：
- 使用標題、清單和格式化以增加清晰度
- 將時間戳記轉換為人類可讀的格式
- 顯示帶有括號中的 ID 的顯示名稱
- 省略冗長的中繼資料
- 邏輯地分組相關資訊

**JSON 格式**：
- 傳回適合程式化處理的完整結構化資料
- 包括所有可用的欄位和中繼資料
- 使用一致的欄位名稱和型別

## 分頁實現

針對列出資源的工具：

```typescript
const ListSchema = z.object({
  limit: z.number().int().min(1).max(100).default(20),
  offset: z.number().int().min(0).default(0)
});

async function listItems(params: z.infer<typeof ListSchema>) {
  const data = await apiRequest(params.limit, params.offset);

  const response = {
    total: data.total,
    count: data.items.length,
    offset: params.offset,
    items: data.items,
    has_more: data.total > params.offset + data.items.length,
    next_offset: data.total > params.offset + data.items.length
      ? params.offset + data.items.length
      : undefined
  };

  return JSON.stringify(response, null, 2);
}
```

## 字元限制和截斷

添加 CHARACTER_LIMIT 常數以防止回應過度：

```typescript
// 在 constants.ts 的模組級別
export const CHARACTER_LIMIT = 25000;  // 最大回應大小（字元）

async function searchTool(params: SearchInput) {
  let result = generateResponse(data);

  // 檢查字元限制並在必要時截斷
  if (result.length > CHARACTER_LIMIT) {
    const truncatedData = data.slice(0, Math.max(1, data.length / 2));
    response.data = truncatedData;
    response.truncated = true;
    response.truncation_message =
      `Response truncated from ${data.length} to ${truncatedData.length} items. ` +
      `Use 'offset' parameter or add filters to see more results.`;
    result = JSON.stringify(response, null, 2);
  }

  return result;
}
```

## 錯誤處理

提供清晰、可操作的錯誤訊息：

```typescript
import axios, { AxiosError } from "axios";

function handleApiError(error: unknown): string {
  if (error instanceof AxiosError) {
    if (error.response) {
      switch (error.response.status) {
        case 404:
          return "Error: Resource not found. Please check the ID is correct.";
        case 403:
          return "Error: Permission denied. You don't have access to this resource.";
        case 429:
          return "Error: Rate limit exceeded. Please wait before making more requests.";
        default:
          return `Error: API request failed with status ${error.response.status}`;
      }
    } else if (error.code === "ECONNABORTED") {
      return "Error: Request timed out. Please try again.";
    }
  }
  return `Error: Unexpected error occurred: ${error instanceof Error ? error.message : String(error)}`;
}
```

## 共用公用程式

將常見功能提取為可重複使用的函式：

```typescript
// 共用 API 請求函式
async function makeApiRequest<T>(
  endpoint: string,
  method: "GET" | "POST" | "PUT" | "DELETE" = "GET",
  data?: any,
  params?: any
): Promise<T> {
  try {
    const response = await axios({
      method,
      url: `${API_BASE_URL}/${endpoint}`,
      data,
      params,
      timeout: 30000,
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json"
      }
    });
    return response.data;
  } catch (error) {
    throw error;
  }
}
```

## 非同步/等待最佳實踐

始終針對網路請求和 I/O 操作使用 async/await：

```typescript
// 正確：非同步網路請求
async function fetchData(resourceId: string): Promise<ResourceData> {
  const response = await axios.get(`${API_URL}/resource/${resourceId}`);
  return response.data;
}

// 錯誤：Promise 鏈
function fetchData(resourceId: string): Promise<ResourceData> {
  return axios.get(`${API_URL}/resource/${resourceId}`)
    .then(response => response.data);  // 更難閱讀和維護
}
```

## TypeScript 最佳實踐

1. **使用嚴格 TypeScript**：在 tsconfig.json 中啟用嚴格模式
2. **定義介面**：為所有資料結構建立清晰的介面定義
3. **避免 `any`**：使用適當的型別或 `unknown` 而不是 `any`
4. **Zod 用於執行時驗證**：使用 Zod 結構描述驗證外部資料
5. **型別防護**：為複雜的型別檢查建立型別防護函式
6. **錯誤處理**：始終使用帶有適當錯誤型別檢查的 try-catch
7. **空值安全性**：使用選用的鏈結 (`?.`) 和 nullish 合併 (`??`)

```typescript
// 正確：使用 Zod 和介面的型別安全
interface UserResponse {
  id: string;
  name: string;
  email: string;
  team?: string;
  active: boolean;
}

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string().email(),
  team: z.string().optional(),
  active: z.boolean()
});

type User = z.infer<typeof UserSchema>;

async function getUser(id: string): Promise<User> {
  const data = await apiCall(`/users/${id}`);
  return UserSchema.parse(data);  // 執行時驗證
}

// 錯誤：使用 any
async function getUser(id: string): Promise<any> {
  return await apiCall(`/users/${id}`);  // 沒有型別安全
}
```

## 套件配置

### package.json

```json
{
  "name": "{service}-mcp-server",
  "version": "1.0.0",
  "description": "MCP server for {Service} API integration",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "start": "node dist/index.js",
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "clean": "rm -rf dist"
  },
  "engines": {
    "node": ">=18"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.6.1",
    "axios": "^1.7.9",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^22.10.0",
    "tsx": "^4.19.2",
    "typescript": "^5.7.2"
  }
}
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "allowSyntheticDefaultImports": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## 完整範例

```typescript
#!/usr/bin/env node
/**
 * Example Service 的 MCP 伺服器。
 *
 * 此伺服器提供與 Example API 互動的工具，包括使用者搜尋、
 * 專案管理和資料匯出功能。
 */

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import axios, { AxiosError } from "axios";

// 常數
const API_BASE_URL = "https://api.example.com/v1";
const CHARACTER_LIMIT = 25000;

// 列舉
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

// Zod 結構描述
const UserSearchInputSchema = z.object({
  query: z.string()
    .min(2, "Query must be at least 2 characters")
    .max(200, "Query must not exceed 200 characters")
    .describe("Search string to match against names/emails"),
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip for pagination"),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
}).strict();

type UserSearchInput = z.infer<typeof UserSearchInputSchema>;

// 共用公用程式函式
async function makeApiRequest<T>(
  endpoint: string,
  method: "GET" | "POST" | "PUT" | "DELETE" = "GET",
  data?: any,
  params?: any
): Promise<T> {
  try {
    const response = await axios({
      method,
      url: `${API_BASE_URL}/${endpoint}`,
      data,
      params,
      timeout: 30000,
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json"
      }
    });
    return response.data;
  } catch (error) {
    throw error;
  }
}

function handleApiError(error: unknown): string {
  if (error instanceof AxiosError) {
    if (error.response) {
      switch (error.response.status) {
        case 404:
          return "Error: Resource not found. Please check the ID is correct.";
        case 403:
          return "Error: Permission denied. You don't have access to this resource.";
        case 429:
          return "Error: Rate limit exceeded. Please wait before making more requests.";
        default:
          return `Error: API request failed with status ${error.response.status}`;
      }
    } else if (error.code === "ECONNABORTED") {
      return "Error: Request timed out. Please try again.";
    }
  }
  return `Error: Unexpected error occurred: ${error instanceof Error ? error.message : String(error)}`;
}

// 建立 MCP 伺服器執行個體
const server = new McpServer({
  name: "example-mcp",
  version: "1.0.0"
});

// 註冊工具
server.registerTool(
  "example_search_users",
  {
    title: "Search Example Users",
    description: `[如上所示的完整說明]`,
    inputSchema: UserSearchInputSchema,
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true
    }
  },
  async (params: UserSearchInput) => {
    // 如上所示的實現
  }
);

// 主函式
// 針對 stdio（本機）：
async function runStdio() {
  if (!process.env.EXAMPLE_API_KEY) {
    console.error("ERROR: EXAMPLE_API_KEY environment variable is required");
    process.exit(1);
  }

  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("MCP server running via stdio");
}

// 針對可串流 HTTP（遠端）：
async function runHTTP() {
  if (!process.env.EXAMPLE_API_KEY) {
    console.error("ERROR: EXAMPLE_API_KEY environment variable is required");
    process.exit(1);
  }

  const app = express();
  app.use(express.json());

  app.post('/mcp', async (req, res) => {
    const transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: undefined,
      enableJsonResponse: true
    });
    res.on('close', () => transport.close());
    await server.connect(transport);
    await transport.handleRequest(req, res, req.body);
  });

  const port = parseInt(process.env.PORT || '3000');
  app.listen(port, () => {
    console.error(`MCP server running on http://localhost:${port}/mcp`);
  });
}

// 根據環境選擇傳輸方式
const transport = process.env.TRANSPORT || 'stdio';
if (transport === 'http') {
  runHTTP().catch(error => {
    console.error("Server error:", error);
    process.exit(1);
  });
} else {
  runStdio().catch(error => {
    console.error("Server error:", error);
    process.exit(1);
  });
}
```

---

## 進階 MCP 功能

### 資源註冊

將資料公開為資源以進行有效率的、基於 URI 的存取：

```typescript
import { ResourceTemplate } from "@modelcontextprotocol/sdk/types.js";

// 使用 URI 範本註冊資源
server.registerResource(
  {
    uri: "file://documents/{name}",
    name: "Document Resource",
    description: "Access documents by name",
    mimeType: "text/plain"
  },
  async (uri: string) => {
    // 從 URI 提取參數
    const match = uri.match(/^file:\/\/documents\/(.+)$/);
    if (!match) {
      throw new Error("Invalid URI format");
    }

    const documentName = match[1];
    const content = await loadDocument(documentName);

    return {
      contents: [{
        uri,
        mimeType: "text/plain",
        text: content
      }]
    };
  }
);

// 動態列出可用資源
server.registerResourceList(async () => {
  const documents = await getAvailableDocuments();
  return {
    resources: documents.map(doc => ({
      uri: `file://documents/${doc.name}`,
      name: doc.name,
      mimeType: "text/plain",
      description: doc.description
    }))
  };
});
```

**何時使用資源與工具：**
- **資源**：用於具有簡單 URI 型基數參數的資料存取
- **工具**：用於需要驗證和業務邏輯的複雜操作
- **資源**：當資料相對靜態或基於範本時
- **工具**：當操作有副作用或複雜工作流程時

### 傳輸選項

TypeScript SDK 支援兩種主要的傳輸機制：

#### 可串流 HTTP（建議用於遠端伺服器）

```typescript
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import express from "express";

const app = express();
app.use(express.json());

app.post('/mcp', async (req, res) => {
  // 為每個請求建立新的傳輸（無狀態，防止請求 ID 衝突）
  const transport = new StreamableHTTPServerTransport({
    sessionIdGenerator: undefined,
    enableJsonResponse: true
  });

  res.on('close', () => transport.close());

  await server.connect(transport);
  await transport.handleRequest(req, res, req.body);
});

app.listen(3000);
```

#### stdio（用於本機整合）

```typescript
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const transport = new StdioServerTransport();
await server.connect(transport);
```

**傳輸選擇：**
- **可串流 HTTP**：Web 服務、遠端存取、多用戶端
- **stdio**：命令列工具、本機開發、子流程整合

### 通知支援

當伺服器狀態變更時通知用戶端：

```typescript
// 在工具清單變更時通知
server.notification({
  method: "notifications/tools/list_changed"
});

// 在資源變更時通知
server.notification({
  method: "notifications/resources/list_changed"
});
```

慎重使用通知 - 僅當伺服器功能確實變更時。

---

## 代碼最佳實踐

### 代碼可組合性和可重用性

您的實現必須優先考慮可組合性和代碼重用：

1. **提取常見功能**：
   - 為跨多個工具使用的操作建立可重複使用的幫助程式函式
   - 為 HTTP 請求建立共用 API 用戶端，而不是重複代碼
   - 在公用程式函式中集中錯誤處理邏輯
   - 將業務邏輯提取到可以組合的專用函式中
   - 提取共用的 Markdown 或 JSON 欄位選擇和格式化功能

2. **避免重複**：
   - 絕不要在工具之間複製貼上類似的代碼
   - 如果您發現自己寫了兩次類似的邏輯，請將其提取到函式中
   - 常見操作（如分頁、篩選、欄位選擇和格式化）應該共用
   - 身份驗證/授權邏輯應該集中

## 建置和執行

在執行之前始終建置您的 TypeScript 代碼：

```bash
# 建置專案
npm run build

# 執行伺服器
npm start

# 具有自動重新載入的開發環境
npm run dev
```

在認為實現完成之前，始終確保 `npm run build` 完成成功。

## 品質檢查清單

在完成 Node/TypeScript MCP 伺服器實現之前，請確保：

### 戰略設計
- [ ] 工具啟用完整工作流程，而不只是 API 端點包裝器
- [ ] 工具名稱反映自然的任務細分
- [ ] 回應格式針對代理上下文效率進行了優化
- [ ] 在適當的地方使用人類可讀的識別碼
- [ ] 錯誤訊息引導代理朝向正確的使用方式

### 實現品質
- [ ] 重點實現：實現最重要和最有價值的工具
- [ ] 使用 `registerTool` 註冊所有工具，具有完整的配置
- [ ] 所有工具包括 `title`、`description`、`inputSchema` 和 `annotations`
- [ ] 正確設定註釋（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- [ ] 所有工具使用 Zod 結構描述進行執行時輸入驗證，具有 `.strict()` 強制執行
- [ ] 所有 Zod 結構描述都有適當的約束和描述性的錯誤訊息
- [ ] 所有工具都有包含明確輸入/輸出型別的完整描述
- [ ] 描述包括傳回值範例和完整的結構描述文檔
- [ ] 錯誤訊息清晰、可操作且具有教育意義

### TypeScript 品質
- [ ] 為所有資料結構定義了 TypeScript 介面
- [ ] 在 tsconfig.json 中啟用了嚴格 TypeScript
- [ ] 不使用 `any` 型別 - 改用 `unknown` 或適當的型別
- [ ] 所有非同步函式都有明確的 Promise<T> 傳回型別
- [ ] 錯誤處理使用適當的型別防護（例如 `axios.isAxiosError`、`z.ZodError`）

### 進階功能（如適用）
- [ ] 為適當的資料端點註冊了資源
- [ ] 配置了適當的傳輸（stdio 或可串流 HTTP）
- [ ] 為動態伺服器功能實現了通知
- [ ] 與 SDK 介面的型別安全

### 專案配置
- [ ] Package.json 包括所有必要的依賴項
- [ ] 建置指令碼在 dist/ 目錄中產生有效的 JavaScript
- [ ] 主進入點正確配置為 dist/index.js
- [ ] 伺服器名稱遵循格式：`{service}-mcp-server`
- [ ] tsconfig.json 正確配置，帶有嚴格模式

### 代碼品質
- [ ] 分頁在適用的地方正確實現
- [ ] 大型回應檢查 CHARACTER_LIMIT 常數並使用清晰的訊息進行截斷
- [ ] 為潛在的大型結果集提供篩選選項
- [ ] 所有網路操作都會妥善處理逾時和連線錯誤
- [ ] 常見功能被提取到可重複使用的函式中
- [ ] 傳回型別在類似操作中保持一致

### 測試和建置
- [ ] `npm run build` 完成成功，沒有錯誤
- [ ] 建立了 dist/index.js 並且可以執行
- [ ] 伺服器執行：`node dist/index.js --help`
- [ ] 所有匯入都正確解決
- [ ] 範例工具呼叫按預期工作