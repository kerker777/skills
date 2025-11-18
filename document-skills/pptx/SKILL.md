---
name: pptx
description: "簡報的建立、編輯和分析。當 Claude 需要處理簡報檔案（.pptx 檔案）時使用，包括：(1) 建立新簡報、(2) 修改或編輯內容、(3) 使用版面配置、(4) 新增註解或講者備忘錄，或任何其他簡報工作"
license: Proprietary. LICENSE.txt has complete terms
---

# PPTX 的建立、編輯和分析

## 概覽

使用者可能會要求您建立、編輯或分析 .pptx 檔案的內容。.pptx 檔案本質上是一個 ZIP 封存，包含 XML 檔案和其他資源，您可以讀取或編輯。針對不同的工作，您有不同的工具和工作流程可用。

## 讀取和分析內容

### 文本提取
如果您只需要讀取簡報的文本內容，應該將文件轉換為 markdown：

```bash
# 將文件轉換為 markdown
python -m markitdown path-to-file.pptx
```

### 原始 XML 存取
以下情況下需要原始 XML 存取：註解、講者備忘錄、投影片版面配置、動畫、設計元素和複雜格式設定。針對任何這些功能，您需要解包簡報並讀取其原始 XML 內容。

#### 解包檔案
`python ooxml/scripts/unpack.py <office_file> <output_dir>`

**注意**：unpack.py 指令碼位於專案根目錄相對的 `skills/pptx/ooxml/scripts/unpack.py` 位置。如果指令碼不存在於此路徑，請使用 `find . -name "unpack.py"` 找到它。

#### 關鍵檔案結構
* `ppt/presentation.xml` - 主簡報中繼資料和投影片參照
* `ppt/slides/slide{N}.xml` - 個別投影片內容（slide1.xml、slide2.xml 等）
* `ppt/notesSlides/notesSlide{N}.xml` - 每張投影片的講者備忘錄
* `ppt/comments/modernComment_*.xml` - 特定投影片的註解
* `ppt/slideLayouts/` - 投影片的版面配置範本
* `ppt/slideMasters/` - 母片範本
* `ppt/theme/` - 主題和樣式資訊
* `ppt/media/` - 影像和其他媒體檔案

#### 排版和顏色提取
**當給定要模仿的設計範例時**：始終先使用以下方法分析簡報的排版和顏色：
1. **讀取主題檔案**：檢查 `ppt/theme/theme1.xml` 中的顏色（`<a:clrScheme>`）和字型（`<a:fontScheme>`）
2. **取樣投影片內容**：檢查 `ppt/slides/slide1.xml` 以瞭解實際字型用法（`<a:rPr>`）和顏色
3. **搜尋模式**：在所有 XML 檔案中使用 grep 搜尋顏色（`<a:solidFill>`、`<a:srgbClr>`）和字型參照

## 無範本建立新的 PowerPoint 簡報

從零開始建立新的 PowerPoint 簡報時，請使用 **html2pptx** 工作流程將 HTML 投影片轉換為具有準確定位的 PowerPoint。

### 設計原則

**關鍵**：建立任何簡報之前，分析內容並選擇適當的設計元素：
1. **考慮主題**：此簡報的內容是什麼？它建議什麼樣的語調、業界或心情？
2. **檢查品牌**：如果使用者提到公司/組織，請考慮他們的品牌顏色和身分
3. **調色板與內容相符**：選擇反映主題的顏色
4. **說明您的方法**：在編寫程式碼之前說明您的設計選擇

**要求**：
- ✅ 在編寫程式碼之前說明您的內容導向設計方法
- ✅ 僅使用網頁安全字型：Arial、Helvetica、Times New Roman、Georgia、Courier New、Verdana、Tahoma、Trebuchet MS、Impact
- ✅ 透過大小、粗細和顏色建立清晰的視覺階層
- ✅ 確保易讀性：強烈的對比、適當大小的文本、整潔的對齊方式
- ✅ 保持一致性：在所有投影片中重複圖案、間距和視覺語言

#### 調色板選擇

**創意地選擇顏色**：
- **超越預設值**：什麼顏色真正符合此特定主題？避免自動選擇。
- **考慮多個角度**：主題、業界、心情、能量級別、目標受眾、品牌身分（如果提及）
- **大膽嘗試**：嘗試出乎意料的組合 - 醫療保健簡報不一定非要是綠色，金融也不一定非要是深藍色
- **建立您的調色板**：選擇 3-5 種顏色搭配得當（主導顏色 + 輔助色調 + 強調色）
- **確保對比**：文本必須在背景上清晰可讀

**範例色彩調色板**（使用這些作為創意靈感 - 選擇一個、調整它或建立您自己的）：

1. **經典藍色**：深海藍 (#1C2833)、灰藍色 (#2E4053)、銀色 (#AAB7B8)、米白色 (#F4F6F6)
2. **青綠色和珊瑚色**：青綠色 (#5EA8A7)、深青綠色 (#277884)、珊瑚色 (#FE4447)、白色 (#FFFFFF)
3. **大膽紅色**：紅色 (#C0392B)、亮紅色 (#E74C3C)、橙色 (#F39C12)、黃色 (#F1C40F)、綠色 (#2ECC71)
4. **溫暖胭脂紅色**：灰紫色 (#A49393)、胭脂紅 (#EED6D3)、玫瑰色 (#E8B4B8)、奶油色 (#FAF7F2)
5. **波爾多酒紅奢華色**：勃艮第紅 (#5D1D2E)、深紅色 (#951233)、銹色 (#C15937)、金色 (#997929)
6. **深紫色和翡翠綠**：紫色 (#B165FB)、深藍色 (#181B24)、翡翠綠 (#40695B)、白色 (#FFFFFF)
7. **奶油色和森林綠**：奶油色 (#FFE1C7)、森林綠 (#40695B)、白色 (#FCFCFC)
8. **粉紅色和紫色**：粉紅色 (#F8275B)、珊瑚色 (#FF574A)、玫瑰色 (#FF737D)、紫色 (#3D2F68)
9. **檸檬綠和洋李紫**：檸檬綠 (#C5DE82)、洋李紫 (#7C3A5F)、珊瑚色 (#FD8C6E)、灰藍色 (#98ACB5)
10. **黑色和金色**：金色 (#BF9A4A)、黑色 (#000000)、奶油色 (#F4F6F6)
11. **鼠尾草綠和赤土色**：鼠尾草綠 (#87A96B)、赤土色 (#E07A5F)、奶油色 (#F4F1DE)、炭灰色 (#2C2C2C)
12. **炭灰色和紅色**：炭灰色 (#292929)、紅色 (#E33737)、淺灰色 (#CCCBCB)
13. **鮮亮橙色**：橙色 (#F96D00)、淺灰色 (#F2F2F2)、炭灰色 (#222831)
14. **森林綠**：黑色 (#191A19)、綠色 (#4E9F3D)、深綠色 (#1E5128)、白色 (#FFFFFF)
15. **復古彩虹**：紫色 (#722880)、粉紅色 (#D72D51)、橙色 (#EB5C18)、琥珀色 (#F08800)、金色 (#DEB600)
16. **復古土色**：芥末黃 (#E3B448)、鼠尾草綠 (#CBD18F)、森林綠 (#3A6B35)、奶油色 (#F4F1DE)
17. **沿海玫瑰色**：古玫瑰色 (#AD7670)、河狸棕 (#B49886)、蛋殼白 (#F3ECDC)、灰色 (#BFD5BE)
18. **橙色和綠松石色**：淺橙色 (#FC993E)、灰藍綠 (#667C6F)、白色 (#FCFCFC)

#### 視覺細節選項

**幾何圖案**：
- 使用對角線截面分隔符而非水平線
- 不對稱列寬（30/70、40/60、25/75）
- 旋轉 90° 或 270° 的文本標題
- 影像的圓形/六邊形框架
- 角上的三角形強調形狀
- 重疊形狀以增加深度

**邊框和框架處理**：
- 單面厚邊框（10-20pt）（單側）
- 對比顏色的雙線邊框
- 角括號而非完整框架
- L 形邊框（上+左或下+右）
- 標題下方的底線強調（3-5pt 厚）

**排版處理**：
- 極端大小對比（72pt 標題與 11pt 正文）
- 大寫標題和寬字母間距
- 超大顯示字體的編號部分
- 等寬字體（Courier New）用於資料/統計/技術內容
- 縮窄字體（Arial Narrow）用於密集資訊
- 輪廓文字以強調

**圖表和資料樣式**：
- 單色圖表配一種關鍵資料的強調顏色
- 水平條形圖而非垂直
- 點圖而非條形圖
- 最少或無網格線
- 直接在元素上標記資料（無圖例）
- 重點指標的超大數字

**版面配置創新**：
- 全流出影像配文本疊加
- 邊欄欄位（寬度 20-30%）用於導航/背景
- 模組化網格系統（3×3、4×4 塊）
- Z 圖案或 F 圖案內容流
- 在彩色形狀上浮動文字框
- 雜誌風格多欄版面配置

**背景處理**：
- 佔據投影片 40-60% 的實心顏色塊
- 漸層填充（僅垂直或對角線）
- 分割背景（兩種顏色、對角線或垂直）
- 邊界到邊界的顏色帶
- 負空間作為設計元素

### 版面配置提示
**建立含圖表或表格的投影片時**：
- **雙欄版面配置（偏好）**：使用跨越全寬的標題，然後下方有兩欄 - 在一欄中放文本/項目符號，在另一欄中放主要內容。這提供了更好的平衡，使圖表/表格更易讀。使用不等列寬的 flexbox（例如 40%/60% 分割）來優化每種內容類型的空間。
- **全投影片版面配置**：讓主要內容（圖表/表格）佔據整個投影片以獲得最大影響力和易讀性
- **永遠不要垂直堆疊**：不要在單欄中將圖表/表格放在文本下方 - 這會導致易讀性差和版面配置問題

### 工作流程
1. **強制性 - 讀取整個檔案**：完整閱讀 [`html2pptx.md`](html2pptx.md)，從開始到結束。**讀取此檔案時切勿設定任何範圍限制。** 在繼續簡報建立之前，讀取完整檔案內容以瞭解詳細語法、關鍵格式設定規則和最佳實踐。
2. 為每張投影片建立 HTML 檔案，具有適當的尺寸（例如 16:9 的 720pt × 405pt）
   - 對所有文本內容使用 `<p>`、`<h1>`-`<h6>`、`<ul>`、`<ol>`
   - 對圖表/表格將新增的區域使用 `class="placeholder"`（使用灰色背景呈現以提高可見性）
   - **關鍵**：首先使用 Sharp 將漸層和圖示柵格化為 PNG 影像，然後在 HTML 中參照
   - **版面配置**：對於含圖表/表格/影像的投影片，使用全投影片版面配置或雙欄版面配置以提高易讀性
3. 使用 [`html2pptx.js`](scripts/html2pptx.js) 程式庫建立和執行 JavaScript 檔案，將 HTML 投影片轉換為 PowerPoint 並儲存簡報
   - 使用 `html2pptx()` 函式處理每個 HTML 檔案
   - 使用 PptxGenJS API 將圖表和表格新增到預留位置區域
   - 使用 `pptx.writeFile()` 儲存簡報
4. **視覺驗證**：產生縮圖並檢查版面配置問題
   - 建立縮圖網格：`python scripts/thumbnail.py output.pptx workspace/thumbnails --cols 4`
   - 仔細讀取和檢查縮圖影像，查看：
     - **文本截斷**：文本被標題列、形狀或投影片邊緣截斷
     - **文本重疊**：文本與其他文本或形狀重疊
     - **定位問題**：內容距離投影片邊界或其他元素太近
     - **對比問題**：文本和背景之間對比度不足
   - 如果發現問題，調整 HTML 邊距/間距/顏色並重新產生簡報
   - 重複直到所有投影片視覺上正確

## 編輯現有 PowerPoint 簡報

編輯現有 PowerPoint 簡報中的投影片時，需要使用原始 Office Open XML (OOXML) 格式。這涉及解包 .pptx 檔案、編輯 XML 內容和重新打包。

### 工作流程
1. **強制性 - 讀取整個檔案**：完整閱讀 [`ooxml.md`](ooxml.md)（約 500 行），從開始到結束。**讀取此檔案時切勿設定任何範圍限制。** 在進行任何簡報編輯之前，讀取完整檔案內容以瞭解 OOXML 結構和編輯工作流程的詳細指導。
2. 解包簡報：`python ooxml/scripts/unpack.py <office_file> <output_dir>`
3. 編輯 XML 檔案（主要是 `ppt/slides/slide{N}.xml` 和相關檔案）
4. **關鍵**：在每次編輯後立即驗證並在繼續之前修復任何驗證錯誤：`python ooxml/scripts/validate.py <dir> --original <file>`
5. 打包最終簡報：`python ooxml/scripts/pack.py <input_directory> <office_file>`

## 使用範本建立新的 PowerPoint 簡報

當需要建立遵循現有範本設計的簡報時，需要先複製和重新排列範本投影片，然後替換預留位置內容。

### 工作流程
1. **提取範本文本並建立視覺縮圖網格**：
   * 提取文本：`python -m markitdown template.pptx > template-content.md`
   * 讀取 `template-content.md`：閱讀整個檔案以瞭解範本簡報的內容。**讀取此檔案時切勿設定任何範圍限制。**
   * 建立縮圖網格：`python scripts/thumbnail.py template.pptx`
   * 有關詳細資訊，請參閱[建立縮圖網格](#creating-thumbnail-grids)一節

2. **分析範本並將清單儲存至檔案**：
   * **視覺分析**：查看縮圖網格以瞭解投影片版面配置、設計圖案和視覺結構
   * 建立並將範本清單檔案儲存在 `template-inventory.md`，包含：
     ```markdown
     # 範本清單分析
     **總投影片數：[計數]**
     **重要：投影片是 0 索引的（第一張投影片 = 0，最後一張投影片 = 計數 - 1）**

     ## [類別名稱]
     - 投影片 0：[版面配置代碼（如果可用）] - 描述/目的
     - 投影片 1：[版面配置代碼] - 描述/目的
     - 投影片 2：[版面配置代碼] - 描述/目的
     [... 必須列出每張投影片及其索引 ...]
     ```
   * **使用縮圖網格**：參考視覺縮圖以識別：
     - 版面配置圖案（標題投影片、內容版面配置、分隔線）
     - 影像預留位置位置和數量
     - 幻燈片組中的設計一致性
     - 視覺階層和結構
   * 此清單檔案是下一步選擇適當範本的必需項

3. **根據範本清單建立簡報大綱**：
   * 查看步驟 2 中的可用範本。
   * 為第一張投影片選擇介紹或標題範本。這應該是最早的範本之一。
   * 為其他投影片選擇安全的基於文本的版面配置。
   * **關鍵：將版面配置結構與實際內容相符**：
     - 單欄版面配置：用於統一敘述或單一主題
     - 雙欄版面配置：僅在有確實 2 個不同項目/概念時使用
     - 三欄版面配置：僅在有確實 3 個不同項目/概念時使用
     - 影像 + 文本版面配置：僅在有實際影像插入時使用
     - 引言版面配置：僅用於實際引言（帶署名），絕不用於強調
     - 絕不使用預留位置比內容多的版面配置
     - 如果有 2 個項目，不要強行放入 3 欄版面配置
     - 如果有 4+ 個項目，考慮分解為多張投影片或使用清單格式
   * 在選擇版面配置之前計算實際內容片段
   * 驗證所選版面配置中的每個預留位置都將填入有意義的內容
   * 為每個內容部分選擇一個選項，代表**最佳**版面配置。
   * 使用內容和範本對應保存 `outline.md`，利用可用設計
   * 範本對應範例：
      ```
      # 要使用的範本投影片（0 索引）
      # 警告：驗證索引在範圍內！含 73 張投影片的範本有索引 0-72
      # 對應：大綱中的投影片編號 -> 範本投影片索引
      template_mapping = [
          0,   # 使用投影片 0（標題/封面）
          34,  # 使用投影片 34（B1：標題和正文）
          34,  # 再次使用投影片 34（複製第二個 B1）
          50,  # 使用投影片 50（E1：引言）
          54,  # 使用投影片 54（F2：結尾 + 文本）
      ]
      ```

4. **使用 `rearrange.py` 複製、重新排序和刪除投影片**：
   * 使用 `scripts/rearrange.py` 指令碼建立具有所需順序投影片的新簡報：
     ```bash
     python scripts/rearrange.py template.pptx working.pptx 0,34,34,50,52
     ```
   * 該指令碼自動處理複製重複投影片、刪除未使用的投影片和重新排序
   * 投影片索引是 0 索引的（第一張投影片為 0，第二張為 1，等等）
   * 相同的投影片索引可以出現多次以複製該投影片

5. **使用 `inventory.py` 指令碼提取所有文本**：
   * **執行清單提取**：
     ```bash
     python scripts/inventory.py working.pptx text-inventory.json
     ```
   * **讀取 text-inventory.json**：閱讀整個 text-inventory.json 檔案以瞭解所有形狀及其屬性。**讀取此檔案時切勿設定任何範圍限制。**

   * 清單 JSON 結構：
      ```json
        {
          "slide-0": {
            "shape-0": {
              "placeholder_type": "TITLE",  // 或 null 表示非預留位置
              "left": 1.5,                  // 位置（英寸）
              "top": 2.0,
              "width": 7.5,
              "height": 1.2,
              "paragraphs": [
                {
                  "text": "段落文本",
                  // 選擇性屬性（僅在非預設時包含）：
                  "bullet": true,           // 檢測到明確項目符號
                  "level": 0,               // 僅在 bullet 為 true 時包含
                  "alignment": "CENTER",    // CENTER、RIGHT（不是 LEFT）
                  "space_before": 10.0,     // 段落前的空間（點）
                  "space_after": 6.0,       // 段落後的空間（點）
                  "line_spacing": 22.4,     // 行距（點）
                  "font_name": "Arial",     // 來自第一個執行
                  "font_size": 14.0,        // 點數
                  "bold": true,
                  "italic": false,
                  "underline": false,
                  "color": "FF0000"         // RGB 顏色
                }
              ]
            }
          }
        }
      ```

   * 關鍵特性：
     - **投影片**：命名為 "slide-0"、"slide-1"，等等
     - **形狀**：按視覺位置排序（由上至下、由左至右）作為 "shape-0"、"shape-1"，等等
     - **預留位置類型**：TITLE、CENTER_TITLE、SUBTITLE、BODY、OBJECT 或 null
     - **預設字型大小**：從版面配置預留位置（如果可用）提取的 `default_font_size`（點）
     - **投影片編號已篩選**：具有 SLIDE_NUMBER 預留位置類型的形狀會自動從清單中排除
     - **項目符號**：當 `bullet: true` 時，始終包含 `level`（即使為 0）
     - **間距**：`space_before`、`space_after` 和 `line_spacing`（點）（僅在設定時包含）
     - **顏色**：RGB 的 `color`（例如 "FF0000"）、主題顏色的 `theme_color`（例如 "DARK_1"）
     - **屬性**：輸出中僅包含非預設值

6. **產生取代文本並將資料儲存至 JSON 檔案**
   根據前一步的文本清單：
   - **關鍵**：首先驗證清單中存在哪些形狀 - 僅參照實際存在的形狀
   - **驗證**：replace.py 指令碼會驗證取代 JSON 中的所有形狀是否存在於清單中
     - 如果參照不存在的形狀，您將收到錯誤，顯示可用的形狀
     - 如果參照不存在的投影片，您將收到錯誤指示投影片不存在
     - 所有驗證錯誤在指令碼退出前一次性顯示
   - **重要**：replace.py 指令碼在內部使用 inventory.py 來識別所有文本形狀
   - **自動清除**：清單中的所有文本形狀將被清除，除非您為其提供 "paragraphs"
   - 為需要內容的形狀新增 "paragraphs" 欄位（不是 "replacement_paragraphs"）
   - 取代 JSON 中沒有 "paragraphs" 的形狀將自動清除其文本
   - 帶項目符號的段落將自動左對齊。當 `"bullet": true` 時，不要設定 `alignment` 屬性
   - 為預留位置文本產生適當的取代內容
   - 使用形狀大小來決定適當的內容長度
   - **關鍵**：包含原始清單中的段落屬性 - 不要只提供文本
   - **重要**：當 bullet: true 時，不要在文本中包含項目符號符號（•、-、*）- 它們會自動新增
   - **基本格式設定規則**：
     - 標題/頁標應通常具有 `"bold": true`
     - 清單項應具有 `"bullet": true, "level": 0`（當 bullet 為 true 時，level 是必需的）
     - 保持任何對齊屬性（例如，中心文本的 `"alignment": "CENTER"`）
     - 當不同於預設時包含字型屬性（例如 `"font_size": 14.0`、`"font_name": "Lora"`）
     - 顏色：RGB 使用 `"color": "FF0000"` 或主題顏色使用 `"theme_color": "DARK_1"`
     - 取代指令碼預期**格式正確的段落**，而不只是文本字符串
     - **重疊形狀**：傾向於具有較大 default_font_size 或更適當 placeholder_type 的形狀
   - 將帶取代的更新清單儲存至 `replacement-text.json`
   - **警告**：不同的範本版面配置具有不同的形狀數量 - 建立取代之前始終檢查實際清單

   顯示適當格式的段落欄位的範例：
   ```json
   "paragraphs": [
     {
       "text": "新的簡報標題文本",
       "alignment": "CENTER",
       "bold": true
     },
     {
       "text": "分隔標題",
       "bold": true
     },
     {
       "text": "第一個項目符號點，不帶項目符號符號",
       "bullet": true,
       "level": 0
     },
     {
       "text": "紅色文本",
       "color": "FF0000"
     },
     {
       "text": "主題顏色文本",
       "theme_color": "DARK_1"
     },
     {
       "text": "沒有特殊格式的一般段落文本"
     }
   ]
   ```

   **不在取代 JSON 中列出的形狀會自動清除**：
   ```json
   {
     "slide-0": {
       "shape-0": {
         "paragraphs": [...] // 此形狀獲得新文本
       }
       // 清單中的 shape-1 和 shape-2 會自動清除
     }
   }
   ```

   **簡報的常見格式設定圖案**：
   - 標題投影片：粗體文本，有時居中
   - 投影片內的分隔標題：粗體文本
   - 項目符號清單：每個項目需要 `"bullet": true, "level": 0`
   - 正文：通常不需要特殊屬性
   - 引言：可能具有特殊的對齐或字型屬性

7. **使用 `replace.py` 指令碼應用取代**
   ```bash
   python scripts/replace.py working.pptx replacement-text.json output.pptx
   ```

   該指令碼將：
   - 首先使用 inventory.py 的函式提取所有文本形狀的清單
   - 驗證取代 JSON 中的所有形狀在清單中存在
   - 清除清單中識別的所有形狀的文本
   - 僅對在取代 JSON 中定義了 "paragraphs" 的形狀應用新文本
   - 透過應用 JSON 中的段落屬性來保持格式設定
   - 自動處理項目符號、對齐、字型屬性和顏色
   - 儲存更新的簡報

   驗證錯誤範例：
   ```
   ERROR: Invalid shapes in replacement JSON:
     - Shape 'shape-99' not found on 'slide-0'. Available shapes: shape-0, shape-1, shape-4
     - Slide 'slide-999' not found in inventory
   ```

   ```
   ERROR: Replacement text made overflow worse in these shapes:
     - slide-0/shape-2: overflow worsened by 1.25" (was 0.00", now 1.25")
   ```

## 建立縮圖網格

要為快速分析和參考建立 PowerPoint 投影片的視覺縮圖網格：

```bash
python scripts/thumbnail.py template.pptx [output_prefix]
```

**特性**：
- 建立：`thumbnails.jpg`（或大型套牌的 `thumbnails-1.jpg`、`thumbnails-2.jpg` 等）
- 預設：5 欄，每個網格最多 30 張投影片（5×6）
- 自訂前綴：`python scripts/thumbnail.py template.pptx my-grid`
  - 注意：如果要在特定目錄中輸出，輸出前綴應包含路徑（例如 `workspace/my-grid`）
- 調整欄數：`--cols 4`（範圍：3-6，影響每個網格的投影片數）
- 網格限制：3 欄 = 12 投影片/網格、4 欄 = 20、5 欄 = 30、6 欄 = 42
- 投影片是 0 索引的（投影片 0、投影片 1，等等）

**使用案例**：
- 範本分析：快速瞭解投影片版面配置和設計圖案
- 內容審核：整個簡報的視覺概覽
- 導航參考：根據視覺外觀找到特定投影片
- 品質檢查：驗證所有投影片格式正確

**範例**：
```bash
# 基本用法
python scripts/thumbnail.py presentation.pptx

# 合併選項：自訂名稱、欄數
python scripts/thumbnail.py template.pptx analysis --cols 4
```

## 將投影片轉換為影像

要直觀地分析 PowerPoint 投影片，請使用兩步流程將它們轉換為影像：

1. **將 PPTX 轉換為 PDF**：
   ```bash
   soffice --headless --convert-to pdf template.pptx
   ```

2. **將 PDF 頁面轉換為 JPEG 影像**：
   ```bash
   pdftoppm -jpeg -r 150 template.pdf slide
   ```
   這會建立 `slide-1.jpg`、`slide-2.jpg` 等檔案

選項：
- `-r 150`：將解析度設為 150 DPI（調整以平衡品質/大小）
- `-jpeg`：輸出 JPEG 格式（如果偏好，使用 `-png` 為 PNG）
- `-f N`：第一個要轉換的頁面（例如 `-f 2` 從第 2 頁開始）
- `-l N`：最後一個要轉換的頁面（例如 `-l 5` 停止在第 5 頁）
- `slide`：輸出檔案的前綴

特定範圍的範例：
```bash
pdftoppm -jpeg -r 150 -f 2 -l 5 template.pdf slide  # 僅轉換頁面 2-5
```

## 程式碼樣式指南
**重要**：生成 PPTX 操作的程式碼時：
- 編寫簡潔程式碼
- 避免詳細變數名和冗餘操作
- 避免不必要的列印陳述式

## 相依性

所需的相依性（應該已安裝）：

- **markitdown**：`pip install "markitdown[pptx]"`（用於從簡報中提取文本）
- **pptxgenjs**：`npm install -g pptxgenjs`（用於透過 html2pptx 建立簡報）
- **playwright**：`npm install -g playwright`（用於在 html2pptx 中進行 HTML 呈現）
- **react-icons**：`npm install -g react-icons react react-dom`（用於圖示）
- **sharp**：`npm install -g sharp`（用於 SVG 柵格化和影像處理）
- **LibreOffice**：`sudo apt-get install libreoffice`（用於 PDF 轉換）
- **Poppler**：`sudo apt-get install poppler-utils`（用於 pdftoppm 以將 PDF 轉換為影像）
- **defusedxml**：`pip install defusedxml`（用於安全 XML 解析）