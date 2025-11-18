---
name: webapp-testing
description: 用於與本地網頁應用互動及測試的工具套件（採用 Playwright）。支援驗證前端功能、偵錯 UI 行為、擷取瀏覽器截圖及查看瀏覽器日誌。
license: 完整條款請見 LICENSE.txt
---

# 網頁應用測試

要測試本地網頁應用，請撰寫原生 Python Playwright 指令稿。

**可用的輔助指令稿**：
- `scripts/with_server.py` - 管理伺服器生命週期（支援多個伺服器）

**執行指令稿時一律先執行 `--help`** 以查看用法。除非你先執行指令稿並發現絕對需要自訂解決方案，否則不要閱讀原始碼。這些指令稿可能相當龐大，會佔用你的 context window。它們的設計目的是直接作為黑盒子指令稿來呼叫，而不是載入到你的 context window 中。

## 決策樹：選擇你的方法

```
使用者任務 → 這是靜態 HTML 嗎？
    ├─ 是 → 直接閱讀 HTML 檔案以識別選擇器
    │         ├─ 成功 → 使用選擇器撰寫 Playwright 指令稿
    │         └─ 失敗/不完整 → 作為動態應用處理（下述）
    │
    └─ 否（動態網頁應用）→ 伺服器已經在執行了嗎？
        ├─ 否 → 執行：python scripts/with_server.py --help
        │        然後使用輔助工具 + 撰寫簡化的 Playwright 指令稿
        │
        └─ 是 → 偵察後行動：
            1. 瀏覽並等待 networkidle
            2. 擷取截圖或檢查 DOM
            3. 從渲染狀態識別選擇器
            4. 使用發現的選擇器執行動作
```

## 範例：使用 with_server.py

要啟動伺服器，先執行 `--help`，然後使用輔助工具：

**單一伺服器：**
```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**多個伺服器（例如：後端 + 前端）：**
```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

要建立自動化指令稿，只需包含 Playwright 邏輯（伺服器由系統自動管理）：
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # 務必在 headless 模式下啟動 chromium
    page = browser.new_page()
    page.goto('http://localhost:5173') # 伺服器已執行並就緒
    page.wait_for_load_state('networkidle') # 關鍵：等待 JS 執行
    # ... 你的自動化邏輯
    browser.close()
```

## 偵察後行動模式

1. **檢查渲染的 DOM**：
   ```python
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```

2. **從檢查結果識別選擇器**

3. **使用發現的選擇器執行動作**

## 常見陷阱

❌ **不要**在動態應用上等待 `networkidle` 之前檢查 DOM
✅ **要**在檢查前等待 `page.wait_for_load_state('networkidle')`

## 最佳實踐

- **將打包的指令稿當作黑盒子使用** - 完成任務時，請考慮 `scripts/` 中是否有可幫助的指令稿。這些指令稿能可靠地處理常見且複雜的工作流程，而不會佔用 context window。使用 `--help` 來查看用法，然後直接呼叫。
- 針對同步指令稿使用 `sync_playwright()`
- 完成時務必關閉瀏覽器
- 使用具描述性的選擇器：`text=`、`role=`、CSS 選擇器或 ID
- 新增適當的等待：`page.wait_for_selector()` 或 `page.wait_for_timeout()`

## 參考檔案

- **examples/** - 展示常見模式的範例：
  - `element_discovery.py` - 探索頁面上的按鈕、連結和輸入欄位
  - `static_html_automation.py` - 對本地 HTML 使用 file:// URL
  - `console_logging.py` - 自動化過程中擷取主控台日誌