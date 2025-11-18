---
name: docx
description: "完整的文件建立、編輯及分析，支援追蹤變更、註解、格式保留及文字擷取。當 Claude 需要處理專業文件（.docx 檔案）時使用：(1) 建立新文件，(2) 修改或編輯內容，(3) 處理追蹤變更，(4) 新增註解，或任何其他文件任務"
license: Proprietary. LICENSE.txt has complete terms
---

# DOCX 建立、編輯及分析

## 概述

使用者可能會要求您建立、編輯或分析 .docx 檔案的內容。.docx 檔案本質上是一個 ZIP 檔案，包含 XML 檔案和其他資源，您可以讀取或編輯。您可以針對不同的任務使用不同的工具和工作流程。

## 工作流程決策樹

### 讀取/分析內容
使用下面「文字擷取」或「原始 XML 存取」章節

### 建立新文件
使用「建立新 Word 文件」工作流程

### 編輯現有文件
- **您自己的文件 + 簡單變更**
  使用「基本 OOXML 編輯」工作流程

- **他人的文件**
  使用**「追蹤標記工作流程」**（建議的預設值）

- **法律、學術、商業或政府文件**
  使用**「追蹤標記工作流程」**（必須）

## 讀取和分析內容

### 文字擷取
如果您只需要讀取文件的文字內容，應該使用 pandoc 將文件轉換為 markdown。Pandoc 對於保留文件結構提供了良好的支援，並且可以顯示追蹤變更：

```bash
# 將文件轉換為 markdown，保留追蹤變更
pandoc --track-changes=all path-to-file.docx -o output.md
# 選項：--track-changes=accept/reject/all
```

### 原始 XML 存取
在以下情況下需要原始 XML 存取：註解、複雜格式化、文件結構、嵌入式媒體和中繼資料。對於這些功能中的任何一個，您需要解封文件並讀取其原始 XML 內容。

#### 解封檔案
`python ooxml/scripts/unpack.py <office_file> <output_directory>`

#### 主要檔案結構
* `word/document.xml` - 主文件內容
* `word/comments.xml` - 在 document.xml 中引用的註解
* `word/media/` - 嵌入的影像和媒體檔案
* 追蹤變更使用 `<w:ins>`（插入）和 `<w:del>`（刪除）標籤

## 建立新 Word 文件

從零開始建立新 Word 文件時，使用 **docx-js**，它允許您使用 JavaScript/TypeScript 建立 Word 文件。

### 工作流程
1. **必須 - 完整讀取檔案**：從開始到結束完整讀取 [`docx-js.md`](docx-js.md)（約 500 行）。**進行文件建立前，絕對不要設定任何範圍限制來讀取此檔案。** 完整讀取檔案內容以了解詳細語法、關鍵格式化規則和最佳實踐。
2. 使用 Document、Paragraph、TextRun 元件建立 JavaScript/TypeScript 檔案（您可以假設所有相依性已安裝，但如果未安裝，請參考下方相依性章節）
3. 使用 Packer.toBuffer() 匯出為 .docx

## 編輯現有 Word 文件

編輯現有 Word 文件時，使用 **Document 函式庫**（用於 OOXML 操作的 Python 函式庫）。該函式庫自動處理基礎設施設定，並提供文件操作方法。對於複雜案例，您可以通過該函式庫直接存取底層 DOM。

### 工作流程
1. **必須 - 完整讀取檔案**：從開始到結束完整讀取 [`ooxml.md`](ooxml.md)（約 600 行）。**進行文件編輯前，絕對不要設定任何範圍限制來讀取此檔案。** 完整讀取檔案內容以了解 Document 函式庫 API 和直接編輯文件檔案的 XML 模式。
2. 解封文件：`python ooxml/scripts/unpack.py <office_file> <output_directory>`
3. 使用 Document 函式庫建立和執行 Python 腳本（參見 ooxml.md 中的「Document 函式庫」章節）
4. 打包最終文件：`python ooxml/scripts/pack.py <input_directory> <office_file>`

Document 函式庫提供了常見操作的高階方法和複雜案例的直接 DOM 存取。

## 用於文件審閱的追蹤標記工作流程

此工作流程允許您在 markdown 中規劃完整的追蹤變更，然後在 OOXML 中實施。**關鍵**：對於完整的追蹤變更，您必須系統性地實施所有變更。

**批次策略**：將相關變更分組為 3-10 個變更的批次。這樣可以使偵錯易於管理，同時保持效率。在進行下一個批次前測試每個批次。

**原則：最小、精確編輯**
實施追蹤變更時，只標記實際變更的文字。重複未變更的文字會使編輯難以審閱，並顯得不專業。將替換分解為：[未變更文字] + [刪除] + [插入] + [未變更文字]。通過從原始文件中擷取 `<w:r>` 元素並重新使用它，為未變更文字保留原始執行的 RSID。

範例 - 在句子中將「30 days」變更為「60 days」：
```python
# 不好 - 替換整個句子
'<w:del><w:r><w:delText>The term is 30 days.</w:delText></w:r></w:del><w:ins><w:r><w:t>The term is 60 days.</w:t></w:r></w:ins>'

# 好 - 只標記變更的部分，保留未變更文字的原始 <w:r>
'<w:r w:rsidR="00AB12CD"><w:t>The term is </w:t></w:r><w:del><w:r><w:delText>30</w:delText></w:r></w:del><w:ins><w:r><w:t>60</w:t></w:r></w:ins><w:r w:rsidR="00AB12CD"><w:t> days.</w:t></w:r>'
```

### 追蹤變更工作流程

1. **取得 markdown 表示**：將文件轉換為 markdown，保留追蹤變更：
   ```bash
   pandoc --track-changes=all path-to-file.docx -o current.md
   ```

2. **識別和分組變更**：檢查文件並識別所有需要的變更，將其組織為邏輯批次：

   **位置方法**（用於在 XML 中尋找變更）：
   - 章節/標題編號（例如，「Section 3.2」、「Article IV」）
   - 編號段落的段落識別符
   - 具有唯一周圍文字的 Grep 模式
   - 文件結構（例如，「第一段」、「簽名區塊」）
   - **不要使用 markdown 行號** - 它們不對應至 XML 結構

   **批次組織**（每個批次分組 3-10 個相關變更）：
   - 按章節：「批次 1：第 2 章修訂」、「批次 2：第 5 章更新」
   - 按類型：「批次 1：日期修正」、「批次 2：當事人名稱變更」
   - 按複雜性：從簡單文字替換開始，然後處理複雜結構變更
   - 順序：「批次 1：第 1-3 頁」、「批次 2：第 4-6 頁」

3. **讀取文件和解封**：
   - **必須 - 完整讀取檔案**：從開始到結束完整讀取 [`ooxml.md`](ooxml.md)（約 600 行）。**進行解封前，絕對不要設定任何範圍限制來讀取此檔案。** 特別注意「Document 函式庫」和「追蹤變更模式」章節。
   - **解封文件**：`python ooxml/scripts/unpack.py <file.docx> <dir>`
   - **記下建議的 RSID**：解封腳本將建議一個 RSID 用於您的追蹤變更。複製此 RSID 以在步驟 4b 中使用。

4. **批次實施變更**：邏輯分組變更（按章節、按類型或按鄰近程度），並在單個腳本中一起實施。此方法：
   - 使偵錯更容易（較小的批次 = 更容易隔離錯誤）
   - 允許漸進式進展
   - 保持效率（3-10 個變更的批次大小效果良好）

   **建議的批次分組**：
   - 按文件章節（例如，「第 3 章變更」、「定義」、「終止條款」）
   - 按變更類型（例如，「日期變更」、「當事人名稱更新」、「法律術語替換」）
   - 按鄰近程度（例如，「第 1-3 頁的變更」、「文件前半部分的變更」）

   對於每個相關變更的批次：

   **a. 將文字對應至 XML**：在 `word/document.xml` 中 Grep 文字以驗證文字如何跨 `<w:r>` 元素分割。

   **b. 建立和執行腳本**：使用 `get_node` 尋找節點，實施變更，然後 `doc.save()`。請參見 ooxml.md 中的**「Document 函式庫」**章節以了解模式。

   **注意**：始終在撰寫腳本之前立即 Grep `word/document.xml` 以取得目前行號並驗證文字內容。每次腳本執行後行號都會變更。

5. **打包文件**：完成所有批次後，將解封目錄轉換回 .docx：
   ```bash
   python ooxml/scripts/pack.py unpacked reviewed-document.docx
   ```

6. **最終驗證**：執行完整文件的全面檢查：
   - 將最終文件轉換為 markdown：
     ```bash
     pandoc --track-changes=all reviewed-document.docx -o verification.md
     ```
   - 驗證所有變更都已正確應用：
     ```bash
     grep "original phrase" verification.md  # 不應找到
     grep "replacement phrase" verification.md  # 應找到
     ```
   - 檢查未引入意圖外的變更


## 將文件轉換為影像

要以視覺方式分析 Word 文件，使用兩步程序將其轉換為影像：

1. **將 DOCX 轉換為 PDF**：
   ```bash
   soffice --headless --convert-to pdf document.docx
   ```

2. **將 PDF 頁面轉換為 JPEG 影像**：
   ```bash
   pdftoppm -jpeg -r 150 document.pdf page
   ```
   這會建立類似 `page-1.jpg`、`page-2.jpg` 的檔案。

選項：
- `-r 150`：將解析度設定為 150 DPI（調整以平衡品質/大小）
- `-jpeg`：輸出 JPEG 格式（如果偏好使用 `-png` 為 PNG）
- `-f N`：首頁要轉換（例如，`-f 2` 從第 2 頁開始）
- `-l N`：最後頁面要轉換（例如，`-l 5` 在第 5 頁停止）
- `page`：輸出檔案的前綴

特定範圍的範例：
```bash
pdftoppm -jpeg -r 150 -f 2 -l 5 document.pdf page  # 只轉換第 2-5 頁
```

## 程式碼風格指南
**重要**：生成 DOCX 操作程式碼時：
- 撰寫簡潔程式碼
- 避免詳細變數名稱和冗餘操作
- 避免不必要的列印陳述式

## 相依性

所需相依性（如果不可用，請安裝）：

- **pandoc**：`sudo apt-get install pandoc`（用於文字擷取）
- **docx**：`npm install -g docx`（用於建立新文件）
- **LibreOffice**：`sudo apt-get install libreoffice`（用於 PDF 轉換）
- **Poppler**：`sudo apt-get install poppler-utils`（用於 pdftoppm 以將 PDF 轉換為影像）
- **defusedxml**：`pip install defusedxml`（用於安全 XML 解析）