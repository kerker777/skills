---
name: xlsx
description: "全面的試算表建立、編輯和分析，支援公式、格式設定、資料分析和視覺化。當 Claude 需要處理試算表（.xlsx、.xlsm、.csv、.tsv 等）時，包括：(1) 使用公式和格式設定建立新試算表，(2) 讀取或分析資料，(3) 修改現有試算表同時保留公式，(4) 試算表中的資料分析和視覺化，或 (5) 重新計算公式"
license: Proprietary. LICENSE.txt has complete terms
---

# 輸出要求

## 所有 Excel 檔案

### 零公式錯誤
- 每個 Excel 模型交付時必須零公式錯誤（#REF!、#DIV/0!、#VALUE!、#N/A、#NAME?）

### 保留現有範本（更新範本時）
- 修改檔案時，研究並完全符合現有的格式、樣式和約定
- 不要對已建立模式的檔案強行套用標準化格式
- 現有範本約定永遠優先於這些指南

## 財務模型

### 色彩編碼標準
除非使用者或現有範本另有說明

#### 業界標準色彩約定
- **藍色文字 (RGB: 0,0,255)**：硬編碼輸入和使用者將為不同情境更改的數值
- **黑色文字 (RGB: 0,0,0)**：所有公式和計算
- **綠色文字 (RGB: 0,128,0)**：從同一活頁簿內的其他工作表引入的連結
- **紅色文字 (RGB: 255,0,0)**：指向其他檔案的外部連結
- **黃色背景 (RGB: 255,255,0)**：需要注意的主要假設或需要更新的儲存格

### 數字格式標準

#### 必需的格式規則
- **年份**：格式化為文字字串（例如「2024」而非「2,024」）
- **貨幣**：使用 $#,##0 格式；標題中一定要指定單位（「收入（百萬美元）」）
- **零值**：使用數字格式將所有零顯示為「-」，包括百分比（例如 「$#,##0;($#,##0);-」）
- **百分比**：預設使用 0.0% 格式（一位小數）
- **倍數**：估值倍數格式為 0.0x（例如 EV/EBITDA、P/E）
- **負數**：使用括號 (123) 而非減號 -123

### 公式建構規則

#### 假設位置安排
- 將所有假設（成長率、利潤率、倍數等）放在單獨的假設儲存格中
- 在公式中使用儲存格參考而非硬編碼值
- 範例：使用 =B5*(1+$B$6) 而非 =B5*1.05

#### 公式錯誤預防
- 驗證所有儲存格參考都正確
- 檢查範圍中是否有逐一計數錯誤
- 確保所有預測期間的公式一致
- 使用邊界情況測試（零值、負數）
- 驗證沒有意外的循環參考

#### 硬編碼文檔要求
- 在儲存格中附加註解或說明（如在表格末尾）。格式：「來源：[系統/文件]、[日期]、[具體參考]、[URL（如適用）]」
- 範例：
  - 「來源：公司 10-K、2024 會計年度、第 45 頁、收入註解、[SEC EDGAR URL]」
  - 「來源：公司 10-Q、2025 年第 2 季、附件 99.1、[SEC EDGAR URL]」
  - 「來源：Bloomberg Terminal、2025/8/15、AAPL US Equity」
  - 「來源：FactSet、2025/8/20、共識預估篩選」

# XLSX 建立、編輯和分析

## 概述

使用者可能會要求你建立、編輯或分析 .xlsx 檔案的內容。你有不同的工具和工作流程可用於不同的任務。

## 重要要求

**公式重新計算需要 LibreOffice**：你可以假設已安裝 LibreOffice 以便使用 `recalc.py` 指令碼重新計算公式值。該指令碼會在首次執行時自動設定 LibreOffice

## 讀取和分析資料

### 使用 pandas 進行資料分析
用於資料分析、視覺化和基本操作，請使用提供強大資料操作功能的 **pandas**：

```python
import pandas as pd

# 讀取 Excel
df = pd.read_excel('file.xlsx')  # 預設：第一個工作表
all_sheets = pd.read_excel('file.xlsx', sheet_name=None)  # 所有工作表作為字典

# 分析
df.head()      # 預覽資料
df.info()      # 欄位資訊
df.describe()  # 統計資訊

# 寫入 Excel
df.to_excel('output.xlsx', index=False)
```

## Excel 檔案工作流程

## 關鍵：使用公式，而不是硬編碼值

**一定要使用 Excel 公式而非在 Python 中計算數值後硬編碼。** 這樣可確保試算表保持動態且可更新。

### ❌ 錯誤 - 硬編碼計算值
```python
# 不佳：在 Python 中計算並硬編碼結果
total = df['Sales'].sum()
sheet['B10'] = total  # 硬編碼 5000

# 不佳：在 Python 中計算成長率
growth = (df.iloc[-1]['Revenue'] - df.iloc[0]['Revenue']) / df.iloc[0]['Revenue']
sheet['C5'] = growth  # 硬編碼 0.15

# 不佳：Python 計算平均值
avg = sum(values) / len(values)
sheet['D20'] = avg  # 硬編碼 42.5
```

### ✅ 正確 - 使用 Excel 公式
```python
# 優良：讓 Excel 計算總和
sheet['B10'] = '=SUM(B2:B9)'

# 優良：成長率作為 Excel 公式
sheet['C5'] = '=(C4-C2)/C2'

# 優良：使用 Excel 函數計算平均值
sheet['D20'] = '=AVERAGE(D2:D19)'
```

這適用於所有計算 - 合計、百分比、比率、差異等。試算表應能在原始資料變更時重新計算。

## 常見工作流程
1. **選擇工具**：使用 pandas 處理資料，使用 openpyxl 處理公式/格式設定
2. **建立/載入**：建立新活頁簿或載入現有檔案
3. **修改**：新增/編輯資料、公式和格式設定
4. **儲存**：寫入檔案
5. **重新計算公式（如使用公式則為必需）**：使用 recalc.py 指令碼
   ```bash
   python recalc.py output.xlsx
   ```
6. **驗證並修正任何錯誤**：
   - 指令碼返回包含錯誤詳細資訊的 JSON
   - 如果 `status` 為 `errors_found`，請檢查 `error_summary` 以獲取特定的錯誤類型和位置
   - 修正識別的錯誤並再次重新計算
   - 常見的錯誤修正：
     - `#REF!`：無效儲存格參考
     - `#DIV/0!`：除以零
     - `#VALUE!`：公式中的資料型態錯誤
     - `#NAME?`：無法識別的公式名稱

### 建立新的 Excel 檔案

```python
# 使用 openpyxl 處理公式和格式設定
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment

wb = Workbook()
sheet = wb.active

# 新增資料
sheet['A1'] = 'Hello'
sheet['B1'] = 'World'
sheet.append(['Row', 'of', 'data'])

# 新增公式
sheet['B2'] = '=SUM(A1:A10)'

# 格式設定
sheet['A1'].font = Font(bold=True, color='FF0000')
sheet['A1'].fill = PatternFill('solid', start_color='FFFF00')
sheet['A1'].alignment = Alignment(horizontal='center')

# 欄寬
sheet.column_dimensions['A'].width = 20

wb.save('output.xlsx')
```

### 編輯現有的 Excel 檔案

```python
# 使用 openpyxl 保留公式和格式設定
from openpyxl import load_workbook

# 載入現有檔案
wb = load_workbook('existing.xlsx')
sheet = wb.active  # 或 wb['SheetName'] 以指定特定工作表

# 處理多個工作表
for sheet_name in wb.sheetnames:
    sheet = wb[sheet_name]
    print(f"Sheet: {sheet_name}")

# 修改儲存格
sheet['A1'] = 'New Value'
sheet.insert_rows(2)  # 在位置 2 插入列
sheet.delete_cols(3)  # 刪除欄 3

# 新增工作表
new_sheet = wb.create_sheet('NewSheet')
new_sheet['A1'] = 'Data'

wb.save('modified.xlsx')
```

## 重新計算公式

由 openpyxl 建立或修改的 Excel 檔案包含公式作為字串，但沒有計算值。使用提供的 `recalc.py` 指令碼重新計算公式：

```bash
python recalc.py <excel_file> [timeout_seconds]
```

範例：
```bash
python recalc.py output.xlsx 30
```

該指令碼：
- 在首次執行時自動設定 LibreOffice 巨集
- 重新計算所有工作表中的所有公式
- 掃描所有儲存格中的 Excel 錯誤（#REF!、#DIV/0! 等）
- 返回包含詳細錯誤位置和計數的 JSON
- 適用於 Linux 和 macOS

## 公式驗證檢查清單

快速檢查以確保公式正常工作：

### 基本驗證
- [ ] **測試 2-3 個範例參考**：在建立完整模型前驗證它們提取正確的值
- [ ] **欄對應**：確認 Excel 欄相符（例如，欄 64 = BL，而非 BK）
- [ ] **列偏移**：記住 Excel 列是 1 索引（DataFrame 第 5 列 = Excel 第 6 列）

### 常見陷阱
- [ ] **NaN 處理**：使用 `pd.notna()` 檢查空值
- [ ] **最右邊欄**：FY 資料通常在欄 50+
- [ ] **多個相符項**：搜尋所有出現次數，而非僅第一個
- [ ] **除以零**：在公式中使用 `/` 前檢查分母（#DIV/0!）
- [ ] **錯誤的參考**：驗證所有儲存格參考指向預期儲存格（#REF!）
- [ ] **跨工作表參考**：使用正確格式（Sheet1!A1）連接工作表

### 公式測試策略
- [ ] **從小處著手**：在廣泛應用前先測試 2-3 個儲存格上的公式
- [ ] **驗證相依性**：檢查公式中參考的所有儲存格都存在
- [ ] **測試邊界情況**：包括零、負數和非常大的值

### 解釋 recalc.py 輸出
該指令碼返回包含錯誤詳細資訊的 JSON：
```json
{
  "status": "success",           // 或 "errors_found"
  "total_errors": 0,              // 錯誤總計數
  "total_formulas": 42,           // 檔案中的公式數
  "error_summary": {              // 僅在發現錯誤時出現
    "#REF!": {
      "count": 2,
      "locations": ["Sheet1!B5", "Sheet1!C10"]
    }
  }
}
```

## 最佳實踐

### 程式庫選擇
- **pandas**：最適合用於資料分析、大量操作和簡單資料匯出
- **openpyxl**：最適合用於複雜格式設定、公式和 Excel 特定功能

### 使用 openpyxl
- 儲存格索引是 1 基數（row=1、column=1 指列 A1）
- 使用 `data_only=True` 讀取計算值：`load_workbook('file.xlsx', data_only=True)`
- **警告**：如果以 `data_only=True` 開啟並儲存，公式將被值取代並永久遺失
- 針對大型檔案：使用 `read_only=True` 用於讀取或 `write_only=True` 用於寫入
- 公式會被保留但不會進行評估 - 使用 recalc.py 更新值

### 使用 pandas
- 指定資料型態以避免推斷問題：`pd.read_excel('file.xlsx', dtype={'id': str})`
- 針對大型檔案，讀取特定欄：`pd.read_excel('file.xlsx', usecols=['A', 'C', 'E'])`
- 正確處理日期：`pd.read_excel('file.xlsx', parse_dates=['date_column'])`

## 代碼風格指南
**重要**：產生 Excel 操作的 Python 代碼時：
- 撰寫精簡、簡潔的 Python 代碼，無不必要的註解
- 避免冗長的變數名稱和冗餘操作
- 避免不必要的 print 陳述式

**針對 Excel 檔案本身**：
- 對具有複雜公式或重要假設的儲存格新增註解
- 記錄硬編碼值的資料來源
- 為主要計算和模型部分包含說明