# DOCX 庫教程

使用 JavaScript/TypeScript 產生 .docx 檔案。

**重要：開始前請先閱讀整份文件。** 全文涵蓋了關鍵的格式設定規則和常見陷阱，跳過任何部分可能導致檔案損壞或渲染問題。

## 設定
假設 docx 已全域安裝
若未安裝：`npm install -g docx`

```javascript
const { Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell, ImageRun, Media, 
        Header, Footer, AlignmentType, PageOrientation, LevelFormat, ExternalHyperlink, 
        InternalHyperlink, TableOfContents, HeadingLevel, BorderStyle, WidthType, TabStopType, 
        TabStopPosition, UnderlineType, ShadingType, VerticalAlign, SymbolRun, PageNumber,
        FootnoteReferenceRun, Footnote, PageBreak } = require('docx');

// 建立並儲存
const doc = new Document({ sections: [{ children: [/* content */] }] });
Packer.toBuffer(doc).then(buffer => fs.writeFileSync("doc.docx", buffer)); // Node.js
Packer.toBlob(doc).then(blob => { /* download logic */ }); // 瀏覽器
```

## 文字與格式設定
```javascript
// 重要：永不使用 \n 進行換行 - 始終使用獨立的 Paragraph 元素
// ❌ 錯誤：new TextRun("Line 1\nLine 2")
// ✅ 正確：new Paragraph({ children: [new TextRun("Line 1")] }), new Paragraph({ children: [new TextRun("Line 2")] })

// 包含所有格式設定選項的基本文字
new Paragraph({
  alignment: AlignmentType.CENTER,
  spacing: { before: 200, after: 200 },
  indent: { left: 720, right: 720 },
  children: [
    new TextRun({ text: "粗體", bold: true }),
    new TextRun({ text: "斜體", italics: true }),
    new TextRun({ text: "底線", underline: { type: UnderlineType.DOUBLE, color: "FF0000" } }),
    new TextRun({ text: "彩色", color: "FF0000", size: 28, font: "Arial" }), // Arial 預設
    new TextRun({ text: "反白", highlight: "yellow" }),
    new TextRun({ text: "刪除線", strike: true }),
    new TextRun({ text: "x2", superScript: true }),
    new TextRun({ text: "H2O", subScript: true }),
    new TextRun({ text: "小型大寫", smallCaps: true }),
    new SymbolRun({ char: "2022", font: "Symbol" }), // 項目符號 •
    new SymbolRun({ char: "00A9", font: "Arial" })   // 著作權 © - Arial 用於符號
  ]
})
```

## 樣式與專業格式設定

```javascript
const doc = new Document({
  styles: {
    default: { document: { run: { font: "Arial", size: 24 } } }, // 12pt 預設
    paragraphStyles: [
      // 文件標題樣式 - 覆蓋內建標題樣式
      { id: "Title", name: "Title", basedOn: "Normal",
        run: { size: 56, bold: true, color: "000000", font: "Arial" },
        paragraph: { spacing: { before: 240, after: 120 }, alignment: AlignmentType.CENTER } },
      // 重要：使用確切的 ID 來覆蓋內建的標題樣式
      { id: "Heading1", name: "Heading 1", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 32, bold: true, color: "000000", font: "Arial" }, // 16pt
        paragraph: { spacing: { before: 240, after: 240 }, outlineLevel: 0 } }, // 目錄所需
      { id: "Heading2", name: "Heading 2", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 28, bold: true, color: "000000", font: "Arial" }, // 14pt
        paragraph: { spacing: { before: 180, after: 180 }, outlineLevel: 1 } },
      // 自訂樣式使用您自己的 ID
      { id: "myStyle", name: "My Style", basedOn: "Normal",
        run: { size: 28, bold: true, color: "000000" },
        paragraph: { spacing: { after: 120 }, alignment: AlignmentType.CENTER } }
    ],
    characterStyles: [{ id: "myCharStyle", name: "My Char Style",
      run: { color: "FF0000", bold: true, underline: { type: UnderlineType.SINGLE } } }]
  },
  sections: [{
    properties: { page: { margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } } },
    children: [
      new Paragraph({ heading: HeadingLevel.TITLE, children: [new TextRun("文件標題")] }), // 使用覆蓋的標題樣式
      new Paragraph({ heading: HeadingLevel.HEADING_1, children: [new TextRun("標題 1")] }), // 使用覆蓋的 Heading1 樣式
      new Paragraph({ style: "myStyle", children: [new TextRun("自訂段落樣式")] }),
      new Paragraph({ children: [
        new TextRun("一般文字與 "),
        new TextRun({ text: "自訂字元樣式", style: "myCharStyle" })
      ]})
    ]
  }]
});
```

**專業字型組合：**
- **Arial（標題）+ Arial（內文）** - 通用性最強，乾淨專業
- **Times New Roman（標題）+ Arial（內文）** - 搭配現代無襯線內文的經典襯線標題
- **Georgia（標題）+ Verdana（內文）** - 針對螢幕閱讀最佳化，優雅的對比

**關鍵樣式原則：**
- **覆蓋內建樣式**：使用確切的 ID，如「Heading1」、「Heading2」、「Heading3」來覆蓋 Word 的內建標題樣式
- **HeadingLevel 常數**：`HeadingLevel.HEADING_1` 使用「Heading1」樣式，`HeadingLevel.HEADING_2` 使用「Heading2」樣式，以此類推
- **包含 outlineLevel**：為 H1 設定 `outlineLevel: 0`，為 H2 設定 `outlineLevel: 1`，以此類推，以確保目錄正常運作
- **使用自訂樣式**而非內嵌格式設定，以保持一致性
- **設定預設字型**使用 `styles.default.document.run.font` - Arial 通用支援
- **建立視覺層級**使用不同的字型大小（標題 > 標題 > 內文）
- **添加適當的間距**使用 `before` 和 `after` 段落間距
- **節制使用顏色**：標題和標題使用預設黑色（000000）和灰色陰影
- **設定一致的邊距**（1440 = 1 英吋為標準）


## 清單（始終使用適當的清單 - 永不使用 Unicode 項目符號）
```javascript
// 項目符號 - 始終使用編號配置，不要使用 Unicode 符號
// 關鍵：使用 LevelFormat.BULLET 常數，不要使用字串「bullet」
const doc = new Document({
  numbering: {
    config: [
      { reference: "bullet-list",
        levels: [{ level: 0, format: LevelFormat.BULLET, text: "•", alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }] },
      { reference: "first-numbered-list",
        levels: [{ level: 0, format: LevelFormat.DECIMAL, text: "%1.", alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }] },
      { reference: "second-numbered-list", // Different reference = restarts at 1
        levels: [{ level: 0, format: LevelFormat.DECIMAL, text: "%1.", alignment: AlignmentType.LEFT,
          style: { paragraph: { indent: { left: 720, hanging: 360 } } } }] }
    ]
  },
  sections: [{
    children: [
      // 項目符號清單項目
      new Paragraph({ numbering: { reference: "bullet-list", level: 0 },
        children: [new TextRun("第一個項目符號點")] }),
      new Paragraph({ numbering: { reference: "bullet-list", level: 0 },
        children: [new TextRun("第二個項目符號點")] }),
      // 編號清單項目
      new Paragraph({ numbering: { reference: "first-numbered-list", level: 0 },
        children: [new TextRun("第一個編號項目")] }),
      new Paragraph({ numbering: { reference: "first-numbered-list", level: 0 },
        children: [new TextRun("第二個編號項目")] }),
      // ⚠️ 關鍵：不同的參考 = 獨立清單，從 1 重新開始
      // 相同的參考 = 繼續之前的編號
      new Paragraph({ numbering: { reference: "second-numbered-list", level: 0 },
        children: [new TextRun("再次從 1 開始（因為參考不同）")] })
    ]
  }]
});

// ⚠️ 關鍵編號規則：每個參考創建獨立的編號清單
// - 相同的參考 = 繼續編號（1, 2, 3... 然後 4, 5, 6...）
// - 不同的參考 = 從 1 重新開始（1, 2, 3... 然後 1, 2, 3...）
// 為每個獨立編號部分使用唯一的參考名稱！

// ⚠️ 關鍵：永不使用 Unicode 項目符號 - 它們創建無法正常運作的假清單
// new TextRun("• Item")           // 錯誤
// new SymbolRun({ char: "2022" }) // 錯誤
// ✅ 始終使用帶有 LevelFormat.BULLET 的編號配置來建立真正的 Word 清單
```

## 表格
```javascript
// 包含邊距、邊框、標題和項目符號的完整表格
const tableBorder = { style: BorderStyle.SINGLE, size: 1, color: "CCCCCC" };
const cellBorders = { top: tableBorder, bottom: tableBorder, left: tableBorder, right: tableBorder };

new Table({
  columnWidths: [4680, 4680], // ⚠️ 關鍵：在表格級別設定欄寬 - 值以 DXA 為單位（磅的二十分之一）
  margins: { top: 100, bottom: 100, left: 180, right: 180 }, // 為所有儲存格設定一次
  rows: [
    new TableRow({
      tableHeader: true,
      children: [
        new TableCell({
          borders: cellBorders,
          width: { size: 4680, type: WidthType.DXA }, // 也在每個儲存格上設定寬度
          // ⚠️ 關鍵：始終使用 ShadingType.CLEAR 以防止 Word 中的黑色背景
          shading: { fill: "D5E8F0", type: ShadingType.CLEAR },
          verticalAlign: VerticalAlign.CENTER,
          children: [new Paragraph({
            alignment: AlignmentType.CENTER,
            children: [new TextRun({ text: "標題", bold: true, size: 22 })]
          })]
        }),
        new TableCell({
          borders: cellBorders,
          width: { size: 4680, type: WidthType.DXA }, // 也在每個儲存格上設定寬度
          shading: { fill: "D5E8F0", type: ShadingType.CLEAR },
          children: [new Paragraph({
            alignment: AlignmentType.CENTER,
            children: [new TextRun({ text: "項目符號", bold: true, size: 22 })]
          })]
        })
      ]
    }),
    new TableRow({
      children: [
        new TableCell({
          borders: cellBorders,
          width: { size: 4680, type: WidthType.DXA }, // 也在每個儲存格上設定寬度
          children: [new Paragraph({ children: [new TextRun("常規資料")] })]
        }),
        new TableCell({
          borders: cellBorders,
          width: { size: 4680, type: WidthType.DXA }, // 也在每個儲存格上設定寬度
          children: [
            new Paragraph({
              numbering: { reference: "bullet-list", level: 0 },
              children: [new TextRun("第一個項目符號點")]
            }),
            new Paragraph({
              numbering: { reference: "bullet-list", level: 0 },
              children: [new TextRun("第二個項目符號點")]
            })
          ]
        })
      ]
    })
  ]
})
```

**重要：表格寬度與邊框**
- 同時使用 `columnWidths: [width1, width2, ...]` 陣列和每個儲存格上的 `width: { size: X, type: WidthType.DXA }`
- DXA 中的值（磅的二十分之一）：1440 = 1 英吋，Letter 可用寬度 = 9360 DXA（含 1" 邊距）
- 將邊框應用於個別 `TableCell` 元素，不是 `Table` 本身

**預先計算的欄寬（Letter 大小，1" 邊距 = 9360 DXA 總計）：**
- **2 欄：** `columnWidths: [4680, 4680]`（等寬）
- **3 欄：** `columnWidths: [3120, 3120, 3120]`（等寬）

## 連結與導航
```javascript
// 目錄（需要標題）- 關鍵：只使用 HeadingLevel，不要使用自訂樣式
// ❌ 錯誤：new Paragraph({ heading: HeadingLevel.HEADING_1, style: "customHeader", children: [new TextRun("Title")] })
// ✅ 正確：new Paragraph({ heading: HeadingLevel.HEADING_1, children: [new TextRun("Title")] })
new TableOfContents("目錄", { hyperlink: true, headingStyleRange: "1-3" }),

// 外部連結
new Paragraph({
  children: [new ExternalHyperlink({
    children: [new TextRun({ text: "Google", style: "Hyperlink" })],
    link: "https://www.google.com"
  })]
}),

// 內部連結和書籤
new Paragraph({
  children: [new InternalHyperlink({
    children: [new TextRun({ text: "前往章節", style: "Hyperlink" })],
    anchor: "section1"
  })]
}),
new Paragraph({
  children: [new TextRun("章節內容")],
  bookmark: { id: "section1", name: "section1" }
}),
```

## 影像與媒體
```javascript
// 基本影像，包含尺寸和位置設定
// 關鍵：始終指定 'type' 參數 - ImageRun 需要此參數
new Paragraph({
  alignment: AlignmentType.CENTER,
  children: [new ImageRun({
    type: "png", // 新規定：必須指定影像類型（png、jpg、jpeg、gif、bmp、svg）
    data: fs.readFileSync("image.png"),
    transformation: { width: 200, height: 150, rotation: 0 }, // 旋轉角度
    altText: { title: "標誌", description: "公司標誌", name: "名稱" } // 重要：所有三個欄位為必填
  })]
})
```

## 分頁符
```javascript
// 手動分頁符
new Paragraph({ children: [new PageBreak()] }),

// 段落前分頁符
new Paragraph({
  pageBreakBefore: true,
  children: [new TextRun("這開始在新的一頁")]
})

// ⚠️ 關鍵：永遠不要單獨使用 PageBreak - 它會建立 Word 無法開啟的無效 XML
// ❌ 錯誤：new PageBreak()
// ✅ 正確：new Paragraph({ children: [new PageBreak()] })
```

## 頁首/頁尾與頁面設定
```javascript
const doc = new Document({
  sections: [{
    properties: {
      page: {
        margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 }, // 1440 = 1 英吋
        size: { orientation: PageOrientation.LANDSCAPE },
        pageNumbers: { start: 1, formatType: "decimal" } // "upperRoman"、"lowerRoman"、"upperLetter"、"lowerLetter"
      }
    },
    headers: {
      default: new Header({ children: [new Paragraph({
        alignment: AlignmentType.RIGHT,
        children: [new TextRun("頁首文字")]
      })] })
    },
    footers: {
      default: new Footer({ children: [new Paragraph({
        alignment: AlignmentType.CENTER,
        children: [new TextRun("第 "), new TextRun({ children: [PageNumber.CURRENT] }), new TextRun(" 頁，共 "), new TextRun({ children: [PageNumber.TOTAL_PAGES] }), new TextRun(" 頁")]
      })] })
    },
    children: [/* content */]
  }]
});
```

## 製表符
```javascript
new Paragraph({
  tabStops: [
    { type: TabStopType.LEFT, position: TabStopPosition.MAX / 4 },
    { type: TabStopType.CENTER, position: TabStopPosition.MAX / 2 },
    { type: TabStopType.RIGHT, position: TabStopPosition.MAX * 3 / 4 }
  ],
  children: [new TextRun("左\t中\t右")]
})
```

## 常數與快速參考
- **底線：** `SINGLE`、`DOUBLE`、`WAVY`、`DASH`
- **邊框：** `SINGLE`、`DOUBLE`、`DASHED`、`DOTTED`
- **編號：** `DECIMAL`（1,2,3）、`UPPER_ROMAN`（I,II,III）、`LOWER_LETTER`（a,b,c）
- **製表符：** `LEFT`、`CENTER`、`RIGHT`、`DECIMAL`
- **符號：** `"2022"`（•）、`"00A9"`（©）、`"00AE"`（®）、`"2122"`（™）、`"00B0"`（°）、`"F070"`（✓）、`"F0FC"`（✗）

## 關鍵問題與常見錯誤
- **關鍵：分頁符必須始終在段落內** - 單獨使用分頁符會建立 Word 無法開啟的無效 XML
- **始終為表格儲存格著色使用 ShadingType.CLEAR** - 永遠不要使用 ShadingType.SOLID（導致黑色背景）
- DXA 中的測量單位（1440 = 1 英吋）| 每個表格儲存格需要 ≥1 個段落 | 目錄只需要 HeadingLevel 樣式
- **始終使用 Arial 字型的自訂樣式**來獲得專業外觀和適當的視覺層級
- **始終使用 `styles.default.document.run.font` 設定預設字型** - 建議使用 Arial
- **始終為表格使用 columnWidths 陣列**加上個別儲存格寬度以確保相容性
- **永遠不要使用 Unicode 符號作為項目符號** - 始終使用 `LevelFormat.BULLET` 常數的適當編號配置（不是字串「bullet」）
- **永遠不要在任何地方使用 \n 進行換行** - 始終為每一行使用獨立的 Paragraph 元素
- **始終在段落子元素中使用 TextRun 物件** - 永遠不要直接在段落上使用文字屬性
- **影像關鍵**：ImageRun 需要 `type` 參數 - 始終指定「png」、「jpg」、「jpeg」、「gif」、「bmp」或「svg」
- **項目符號關鍵**：必須使用 `LevelFormat.BULLET` 常數，不是字串「bullet」，並包含 `text: "•"` 作為項目符號字元
- **編號關鍵**：每個編號參考創建獨立清單。相同參考 = 繼續編號（1,2,3 然後 4,5,6）。不同參考 = 從 1 重新開始（1,2,3 然後 1,2,3）。為每個獨立編號部分使用唯一的參考名稱！
- **目錄關鍵**：使用 TableOfContents 時，標題必須只使用 HeadingLevel - 不要在標題段落中添加自訂樣式，否則目錄會損壞
- **表格**：設定 `columnWidths` 陣列加上個別儲存格寬度，將邊框應用於儲存格而非表格
- **在表格級別設定表格邊距**以保持一致的儲存格填充（避免每個儲存格重複）