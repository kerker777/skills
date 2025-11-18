# Python MCP 伺服器實現指南

## 概述

本文檔提供使用 MCP Python SDK 實現 MCP 伺服器的 Python 特定最佳實踐和範例。涵蓋伺服器設置、工具註冊模式、使用 Pydantic 的輸入驗證、錯誤處理以及完整的工作範例。

---

## 快速參考

### 關鍵匯入
```python
from mcp.server.fastmcp import FastMCP
from pydantic import BaseModel, Field, field_validator, ConfigDict
from typing import Optional, List, Dict, Any
from enum import Enum
import httpx
```

### 伺服器初始化
```python
mcp = FastMCP("service_mcp")
```

### 工具註冊模式
```python
@mcp.tool(name="tool_name", annotations={...})
async def tool_function(params: InputModel) -> str:
    # Implementation
    pass
```

---

## MCP Python SDK 和 FastMCP

官方 MCP Python SDK 提供 FastMCP，一個用於構建 MCP 伺服器的高級框架。它提供：
- 從函式簽名和文檔字符串自動生成說明和 inputSchema
- Pydantic 模型集成以進行輸入驗證
- 使用 `@mcp.tool` 進行基於裝飾器的工具註冊

**如需完整的 SDK 文檔，請使用 WebFetch 載入：**
`https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`

## 伺服器命名慣例

Python MCP 伺服器必須遵循以下命名模式：
- **格式**：`{service}_mcp`（小寫，使用底線）
- **範例**：`github_mcp`、`jira_mcp`、`stripe_mcp`

名稱應該是：
- 通用的（不與特定功能綁定）
- 描述性的（反映整合的服務/API）
- 易於從任務說明推斷
- 不包含版本號或日期

## 工具實現

### 工具命名

對工具名稱使用 snake_case（例如「search_users」、「create_project」、「get_channel_info」），並採用清晰且以動作為導向的名稱。

**避免命名衝突**：包含服務上下文以防止重疊：
- 使用「slack_send_message」而不是「send_message」
- 使用「github_create_issue」而不是「create_issue」
- 使用「asana_list_tasks」而不是「list_tasks」

### 使用 FastMCP 的工具結構

使用 `@mcp.tool` 裝飾器定義工具，並搭配 Pydantic 模型進行輸入驗證：

```python
from pydantic import BaseModel, Field, ConfigDict
from mcp.server.fastmcp import FastMCP

# 初始化 MCP 伺服器
mcp = FastMCP("example_mcp")

# 定義 Pydantic 模型以進行輸入驗證
class ServiceToolInput(BaseModel):
    '''服務工具操作的輸入模型。'''
    model_config = ConfigDict(
        str_strip_whitespace=True,  # 自動去除字串中的空白符
        validate_assignment=True,    # 賦值時進行驗證
        extra='forbid'              # 禁止額外欄位
    )

    param1: str = Field(..., description="First parameter description (e.g., 'user123', 'project-abc')", min_length=1, max_length=100)
    param2: Optional[int] = Field(default=None, description="Optional integer parameter with constraints", ge=0, le=1000)
    tags: Optional[List[str]] = Field(default_factory=list, description="List of tags to apply", max_items=10)

@mcp.tool(
    name="service_tool_name",
    annotations={
        "title": "Human-Readable Tool Title",
        "readOnlyHint": True,     # 工具不修改環境
        "destructiveHint": False,  # 工具不執行破壞性操作
        "idempotentHint": True,    # 重複呼叫無額外影響
        "openWorldHint": False     # 工具不與外部實體互動
    }
)
async def service_tool_name(params: ServiceToolInput) -> str:
    '''工具說明會自動成為「description」欄位。

    此工具在服務上執行特定操作。在處理前使用 ServiceToolInput Pydantic
    模型驗證所有輸入。

    Args:
        params (ServiceToolInput): 驗證後的輸入參數，包含：
            - param1 (str): 第一個參數說明
            - param2 (Optional[int]): 具有預設值的選用參數
            - tags (Optional[List[str]]): 標籤清單

    Returns:
        str: 包含操作結果的 JSON 格式回應
    '''
    # 實現代碼在此
    pass
```

## Pydantic v2 主要特性

- 使用 `model_config` 而非巢狀的 `Config` 類別
- 使用 `field_validator` 而非已棄用的 `validator`
- 使用 `model_dump()` 而非已棄用的 `dict()`
- 驗證器需要 `@classmethod` 裝飾器
- 驗證器方法需要類型提示

```python
from pydantic import BaseModel, Field, field_validator, ConfigDict

class CreateUserInput(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,
        validate_assignment=True
    )

    name: str = Field(..., description="User's full name", min_length=1, max_length=100)
    email: str = Field(..., description="User's email address", pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(..., description="User's age", ge=0, le=150)

    @field_validator('email')
    @classmethod
    def validate_email(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("Email cannot be empty")
        return v.lower()
```

## 響應格式選項

支持多種輸出格式以提供靈活性：

```python
from enum import Enum

class ResponseFormat(str, Enum):
    '''工具回應的輸出格式。'''
    MARKDOWN = "markdown"
    JSON = "json"

class UserSearchInput(BaseModel):
    query: str = Field(..., description="Search query")
    response_format: ResponseFormat = Field(
        default=ResponseFormat.MARKDOWN,
        description="Output format: 'markdown' for human-readable or 'json' for machine-readable"
    )
```

**Markdown 格式**：
- 使用標題、清單和格式化以獲得清晰度
- 將時間戳轉換為人類可讀的格式（例如「2024-01-15 10:30:00 UTC」而不是 epoch）
- 在括號中顯示顯示名稱和 ID（例如「@john.doe (U123456)」）
- 省略冗長的中繼資料（例如只顯示一個個人檔案圖片 URL，而不是所有大小）
- 邏輯上分組相關資訊

**JSON 格式**：
- 返回適合程式化處理的完整結構化資料
- 包含所有可用的欄位和中繼資料
- 使用一致的欄位名稱和型別

## 分頁實現

對於列出資源的工具：

```python
class ListInput(BaseModel):
    limit: Optional[int] = Field(default=20, description="Maximum results to return", ge=1, le=100)
    offset: Optional[int] = Field(default=0, description="Number of results to skip for pagination", ge=0)

async def list_items(params: ListInput) -> str:
    # 使用分頁發出 API 請求
    data = await api_request(limit=params.limit, offset=params.offset)

    # 返回分頁資訊
    response = {
        "total": data["total"],
        "count": len(data["items"]),
        "offset": params.offset,
        "items": data["items"],
        "has_more": data["total"] > params.offset + len(data["items"]),
        "next_offset": params.offset + len(data["items"]) if data["total"] > params.offset + len(data["items"]) else None
    }
    return json.dumps(response, indent=2)
```

## 錯誤處理

提供清晰、可操作的錯誤訊息：

```python
def _handle_api_error(e: Exception) -> str:
    '''所有工具之間的一致錯誤格式化。'''
    if isinstance(e, httpx.HTTPStatusError):
        if e.response.status_code == 404:
            return "Error: Resource not found. Please check the ID is correct."
        elif e.response.status_code == 403:
            return "Error: Permission denied. You don't have access to this resource."
        elif e.response.status_code == 429:
            return "Error: Rate limit exceeded. Please wait before making more requests."
        return f"Error: API request failed with status {e.response.status_code}"
    elif isinstance(e, httpx.TimeoutException):
        return "Error: Request timed out. Please try again."
    return f"Error: Unexpected error occurred: {type(e).__name__}"
```

## 共享工具程式

將常見功能提取為可重用的函式：

```python
# 共享 API 請求函式
async def _make_api_request(endpoint: str, method: str = "GET", **kwargs) -> dict:
    '''所有 API 呼叫的可重用函式。'''
    async with httpx.AsyncClient() as client:
        response = await client.request(
            method,
            f"{API_BASE_URL}/{endpoint}",
            timeout=30.0,
            **kwargs
        )
        response.raise_for_status()
        return response.json()
```

## Async/Await 最佳實踐

始終為網路請求和 I/O 操作使用 async/await：

```python
# 好：非同步網路請求
async def fetch_data(resource_id: str) -> dict:
    async with httpx.AsyncClient() as client:
        response = await client.get(f"{API_URL}/resource/{resource_id}")
        response.raise_for_status()
        return response.json()

# 不好：同步請求
def fetch_data(resource_id: str) -> dict:
    response = requests.get(f"{API_URL}/resource/{resource_id}")  # 阻擋
    return response.json()
```

## 類型提示

全程使用類型提示：

```python
from typing import Optional, List, Dict, Any

async def get_user(user_id: str) -> Dict[str, Any]:
    data = await fetch_user(user_id)
    return {"id": data["id"], "name": data["name"]}
```

## 工具文檔字符串

每個工具都必須具有帶有明確類型資訊的綜合文檔字符串：

```python
async def search_users(params: UserSearchInput) -> str:
    '''
    按名稱、電子郵件或團隊在 Example 系統中搜尋使用者。

    此工具在 Example 平臺上搜尋所有使用者個人資料，支援部分匹配和各種
    搜尋篩選器。它「不會」建立或修改使用者，僅搜尋現有使用者。

    Args:
        params (UserSearchInput): 驗證後的輸入參數，包含：
            - query (str): 要與名稱/電子郵件匹配的搜尋字串（例如「john」、「@example.com」、「team:marketing」）
            - limit (Optional[int]): 返回的最大結果數，介於 1-100 之間（預設值：20）
            - offset (Optional[int]): 分頁時要跳過的結果數（預設值：0）

    Returns:
        str: 包含具有以下結構的搜尋結果的 JSON 格式字串：

        成功回應：
        {
            "total": int,           # 找到的總匹配數
            "count": int,           # 此回應中的結果數
            "offset": int,          # 目前的分頁位移
            "users": [
                {
                    "id": str,      # 使用者 ID（例如「U123456789」）
                    "name": str,    # 全名（例如「John Doe」）
                    "email": str,   # 電子郵件地址（例如「john@example.com」）
                    "team": str     # 團隊名稱（例如「Marketing」）- 選用
                }
            ]
        }

        錯誤回應：
        "Error: <error message>" 或 "No users found matching '<query>'"

    範例：
        - 使用時機：「尋找所有行銷團隊成員」-> 使用 query="team:marketing" 的參數
        - 使用時機：「搜尋 John 的帳戶」-> 使用 query="john" 的參數
        - 不要使用：您需要建立使用者（改用 example_create_user）
        - 不要使用：您有使用者 ID 且需要完整詳細資料（改用 example_get_user）

    錯誤處理：
        - 輸入驗證錯誤由 Pydantic 模型處理
        - 如果請求過多（429 狀態），返回「Error: Rate limit exceeded」
        - 如果 API 金鑰無效（401 狀態），返回「Error: Invalid API authentication」
        - 返回格式化的結果清單或「No users found matching 'query'」
    '''
```

## 完整範例

以下是完整的 Python MCP 伺服器範例：

```python
#!/usr/bin/env python3
'''
Example 服務的 MCP 伺服器。

此伺服器提供與 Example API 互動的工具，包括使用者搜尋、
專案管理和資料匯出功能。
'''

from typing import Optional, List, Dict, Any
from enum import Enum
import httpx
from pydantic import BaseModel, Field, field_validator, ConfigDict
from mcp.server.fastmcp import FastMCP

# 初始化 MCP 伺服器
mcp = FastMCP("example_mcp")

# 常數
API_BASE_URL = "https://api.example.com/v1"

# 列舉
class ResponseFormat(str, Enum):
    '''工具回應的輸出格式。'''
    MARKDOWN = "markdown"
    JSON = "json"

# 用於輸入驗證的 Pydantic 模型
class UserSearchInput(BaseModel):
    '''使用者搜尋操作的輸入模型。'''
    model_config = ConfigDict(
        str_strip_whitespace=True,
        validate_assignment=True
    )

    query: str = Field(..., description="Search string to match against names/emails", min_length=2, max_length=200)
    limit: Optional[int] = Field(default=20, description="Maximum results to return", ge=1, le=100)
    offset: Optional[int] = Field(default=0, description="Number of results to skip for pagination", ge=0)
    response_format: ResponseFormat = Field(default=ResponseFormat.MARKDOWN, description="Output format")

    @field_validator('query')
    @classmethod
    def validate_query(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("Query cannot be empty or whitespace only")
        return v.strip()

# 共享工具程式函式
async def _make_api_request(endpoint: str, method: str = "GET", **kwargs) -> dict:
    '''所有 API 呼叫的可重用函式。'''
    async with httpx.AsyncClient() as client:
        response = await client.request(
            method,
            f"{API_BASE_URL}/{endpoint}",
            timeout=30.0,
            **kwargs
        )
        response.raise_for_status()
        return response.json()

def _handle_api_error(e: Exception) -> str:
    '''所有工具之間的一致錯誤格式化。'''
    if isinstance(e, httpx.HTTPStatusError):
        if e.response.status_code == 404:
            return "Error: Resource not found. Please check the ID is correct."
        elif e.response.status_code == 403:
            return "Error: Permission denied. You don't have access to this resource."
        elif e.response.status_code == 429:
            return "Error: Rate limit exceeded. Please wait before making more requests."
        return f"Error: API request failed with status {e.response.status_code}"
    elif isinstance(e, httpx.TimeoutException):
        return "Error: Request timed out. Please try again."
    return f"Error: Unexpected error occurred: {type(e).__name__}"

# 工具定義
@mcp.tool(
    name="example_search_users",
    annotations={
        "title": "Search Example Users",
        "readOnlyHint": True,
        "destructiveHint": False,
        "idempotentHint": True,
        "openWorldHint": True
    }
)
async def example_search_users(params: UserSearchInput) -> str:
    '''按名稱、電子郵件或團隊在 Example 系統中搜尋使用者。

    [完整文檔字符串如上所示]
    '''
    try:
        # 使用驗證參數發出 API 請求
        data = await _make_api_request(
            "users/search",
            params={
                "q": params.query,
                "limit": params.limit,
                "offset": params.offset
            }
        )

        users = data.get("users", [])
        total = data.get("total", 0)

        if not users:
            return f"No users found matching '{params.query}'"

        # 根據要求的格式格式化回應
        if params.response_format == ResponseFormat.MARKDOWN:
            lines = [f"# User Search Results: '{params.query}'", ""]
            lines.append(f"Found {total} users (showing {len(users)})")
            lines.append("")

            for user in users:
                lines.append(f"## {user['name']} ({user['id']})")
                lines.append(f"- **Email**: {user['email']}")
                if user.get('team'):
                    lines.append(f"- **Team**: {user['team']}")
                lines.append("")

            return "\n".join(lines)

        else:
            # 機器可讀的 JSON 格式
            import json
            response = {
                "total": total,
                "count": len(users),
                "offset": params.offset,
                "users": users
            }
            return json.dumps(response, indent=2)

    except Exception as e:
        return _handle_api_error(e)

if __name__ == "__main__":
    mcp.run()
```

---

## 進階 FastMCP 功能

### Context 參數注入

FastMCP 可以自動向工具注入 `Context` 參數，以實現日誌記錄、進度報告、資源讀取和使用者互動等進階功能：

```python
from mcp.server.fastmcp import FastMCP, Context

mcp = FastMCP("example_mcp")

@mcp.tool()
async def advanced_search(query: str, ctx: Context) -> str:
    '''具有上下文存取以進行日誌記錄和進度報告的進階工具。'''

    # 報告長時間操作的進度
    await ctx.report_progress(0.25, "Starting search...")

    # 記錄用於偵錯的資訊
    await ctx.log_info("Processing query", {"query": query, "timestamp": datetime.now()})

    # 執行搜尋
    results = await search_api(query)
    await ctx.report_progress(0.75, "Formatting results...")

    # 存取伺服器組態
    server_name = ctx.fastmcp.name

    return format_results(results)

@mcp.tool()
async def interactive_tool(resource_id: str, ctx: Context) -> str:
    '''可以從使用者要求額外輸入的工具。'''

    # 在需要時要求敏感資訊
    api_key = await ctx.elicit(
        prompt="Please provide your API key:",
        input_type="password"
    )

    # 使用提供的金鑰
    return await api_call(resource_id, api_key)
```

**Context 功能：**
- `ctx.report_progress(progress, message)` - 報告長時間操作的進度
- `ctx.log_info(message, data)` / `ctx.log_error()` / `ctx.log_debug()` - 日誌記錄
- `ctx.elicit(prompt, input_type)` - 從使用者要求輸入
- `ctx.fastmcp.name` - 存取伺服器組態
- `ctx.read_resource(uri)` - 讀取 MCP 資源

### 資源註冊

將資料公開為資源以進行有效率的、基於樣板的存取：

```python
@mcp.resource("file://documents/{name}")
async def get_document(name: str) -> str:
    '''將文檔公開為 MCP 資源。

    資源對於不需要複雜參數的靜態或半靜態資料很有用。
    它們使用 URI 樣板以進行靈活的存取。
    '''
    document_path = f"./docs/{name}"
    with open(document_path, "r") as f:
        return f.read()

@mcp.resource("config://settings/{key}")
async def get_setting(key: str, ctx: Context) -> str:
    '''使用上下文將組態公開為資源。'''
    settings = await load_settings()
    return json.dumps(settings.get(key, {}))
```

**何時使用資源與工具：**
- **資源**：用於帶有簡單參數的資料存取（URI 樣板）
- **工具**：用於具有驗證和業務邏輯的複雜操作

### 結構化輸出類型

FastMCP 支援超越字串的多種返回類型：

```python
from typing import TypedDict
from dataclasses import dataclass
from pydantic import BaseModel

# 用於結構化返回的 TypedDict
class UserData(TypedDict):
    id: str
    name: str
    email: str

@mcp.tool()
async def get_user_typed(user_id: str) -> UserData:
    '''返回結構化資料 - FastMCP 會處理序列化。'''
    return {"id": user_id, "name": "John Doe", "email": "john@example.com"}

# 用於複雜驗證的 Pydantic 模型
class DetailedUser(BaseModel):
    id: str
    name: str
    email: str
    created_at: datetime
    metadata: Dict[str, Any]

@mcp.tool()
async def get_user_detailed(user_id: str) -> DetailedUser:
    '''返回 Pydantic 模型 - 自動生成結構。'''
    user = await fetch_user(user_id)
    return DetailedUser(**user)
```

### 生命週期管理

初始化在整個要求中保持的資源：

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def app_lifespan():
    '''管理伺服器生命週期中存在的資源。'''
    # 初始化連線、載入組態等。
    db = await connect_to_database()
    config = load_configuration()

    # 提供給所有工具
    yield {"db": db, "config": config}

    # 在關閉時清理
    await db.close()

mcp = FastMCP("example_mcp", lifespan=app_lifespan)

@mcp.tool()
async def query_data(query: str, ctx: Context) -> str:
    '''透過上下文存取生命週期資源。'''
    db = ctx.request_context.lifespan_state["db"]
    results = await db.query(query)
    return format_results(results)
```

### 傳輸選項

FastMCP 支援兩種主要的傳輸機制：

```python
# stdio 傳輸（適用於本地工具）- 預設
if __name__ == "__main__":
    mcp.run()

# 可流式 HTTP 傳輸（適用於遠端伺服器）
if __name__ == "__main__":
    mcp.run(transport="streamable_http", port=8000)
```

**傳輸選擇：**
- **stdio**：命令列工具、本地整合、子流程執行
- **可流式 HTTP**：Web 服務、遠端存取、多個用戶端

---

## 代碼最佳實踐

### 代碼組合性和可重用性

您的實現「必須」優先考慮組合性和代碼重用：

1. **提取常見功能**：
   - 為在多個工具中使用的操作創建可重用的輔助函式
   - 構建共享的 API 用戶端以進行 HTTP 要求，而不是複製代碼
   - 在工具程式函式中集中化錯誤處理邏輯
   - 將業務邏輯提取到可以組合的專用函式中
   - 提取共享的 markdown 或 JSON 欄位選擇和格式化功能

2. **避免重複**：
   - 「絕不」在工具之間複製貼上相似的代碼
   - 如果您發現自己寫了兩次相似的邏輯，請將其提取到函式中
   - 常見操作（如分頁、篩選、欄位選擇和格式化）應該被共享
   - 身份驗證/授權邏輯應該集中化

### Python 特定的最佳實踐

1. **使用類型提示**：始終為函式參數和返回值包含類型註解
2. **Pydantic 模型**：為所有輸入驗證定義清晰的 Pydantic 模型
3. **避免手動驗證**：讓 Pydantic 使用約束條件處理輸入驗證
4. **正確的匯入**：分組匯入（標準庫、第三方、本地）
5. **錯誤處理**：使用特定的例外型別（httpx.HTTPStatusError，而不是通用 Exception）
6. **Async 上下文管理器**：對需要清理的資源使用 `async with`
7. **常數**：在模組級別定義常數，使用大寫

## 品質檢查清單

在完成您的 Python MCP 伺服器實現前，請確保：

### 策略設計
- [ ] 工具啟用完整的工作流程，而不僅僅是 API 端點包裝器
- [ ] 工具名稱反映自然的任務細分
- [ ] 響應格式針對代理上下文效率進行最佳化
- [ ] 適當地使用人類可讀的識別碼
- [ ] 錯誤訊息引導代理使用正確的方式

### 實現品質
- [ ] 專注實現：實現最重要且最有價值的工具
- [ ] 所有工具都有描述性的名稱和文件
- [ ] 類似操作的返回型別一致
- [ ] 為所有外部呼叫實現了錯誤處理
- [ ] 伺服器名稱遵循格式：`{service}_mcp`
- [ ] 所有網路操作都使用 async/await
- [ ] 常見功能被提取成可重用的函式
- [ ] 錯誤訊息清晰、可操作且有教育意義
- [ ] 輸出經過適當驗證和格式化

### 工具組態
- [ ] 所有工具都在裝飾器中實現「name」和「annotations」
- [ ] 註解正確設定（readOnlyHint、destructiveHint、idempotentHint、openWorldHint）
- [ ] 所有工具使用 Pydantic BaseModel 進行輸入驗證，並使用 Field() 定義
- [ ] 所有 Pydantic 欄位都有明確的型別、說明和約束條件
- [ ] 所有工具都有包含明確輸入/輸出型別的綜合文檔字符串
- [ ] 文檔字符串包含字典/JSON 返回的完整結構
- [ ] Pydantic 模型處理輸入驗證（不需要手動驗證）

### 進階功能（如適用）
- [ ] Context 注入用於日誌記錄、進度報告或引導
- [ ] 為適當的資料端點註冊的資源
- [ ] 為持久連線實現了生命週期管理
- [ ] 使用了結構化輸出型別（TypedDict、Pydantic 模型）
- [ ] 組態了適當的傳輸（stdio 或可流式 HTTP）

### 代碼品質
- [ ] 檔案包含適當的匯入，包括 Pydantic 匯入
- [ ] 分頁在適用的地方得到適當實現
- [ ] 為潛在的大型結果集提供了篩選選項
- [ ] 所有非同步函式都使用 `async def` 正確定義
- [ ] HTTP 用戶端使用遵循非同步模式與適當的上下文管理器
- [ ] 型別提示在整個代碼中使用
- [ ] 常數在模組級別定義，使用大寫

### 測試
- [ ] 伺服器成功運行：`python your_server.py --help`
- [ ] 所有匯入都正確解析
- [ ] 樣本工具呼叫如預期工作
- [ ] 錯誤情景的優雅處理