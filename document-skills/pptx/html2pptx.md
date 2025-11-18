# HTML 至 PowerPoint 指南

使用 `html2pptx.js` 函式庫，以精確的定位方式將 HTML 幻燈片轉換為 PowerPoint 簡報。

## 目錄

1. [建立 HTML 幻燈片](#建立-html-幻燈片)
2. [使用 html2pptx 函式庫](#使用-html2pptx-函式庫)
3. [使用 PptxGenJS](#使用-pptxgenjs)

---

## 建立 HTML 幻燈片

每個 HTML 幻燈片必須包含適當的 body 尺寸：

### 配置尺寸

- **16:9**（預設）：`width: 720pt; height: 405pt`
- **4:3**：`width: 720pt; height: 540pt`
- **16:10**：`width: 720pt; height: 450pt`

### 支援的元素

- `<p>`、`<h1>`-`<h6>` - 具備樣式的文字
- `<ul>`、`<ol>` - 清單（絕不使用手動項目符號 •、-、*）
- `<b>`、`<strong>` - 粗體文字（內嵌格式）
- `<i>`、`<em>` - 斜體文字（內嵌格式）
- `<u>` - 底線文字（內嵌格式）
- `<span>` - 使用 CSS 樣式的內嵌格式（粗體、斜體、底線、顏色）
- `<br>` - 換行
- `<div>` 搭配背景/框線 - 變成形狀
- `<img>` - 圖片
- `class="placeholder"` - 圖表的預留空間（傳回 `{ id, x, y, w, h }`）

### 重要的文字規則

**所有文字必須位於 `<p>`、`<h1>`-`<h6>`、`<ul>` 或 `<ol>` 標籤內：**
- ✅ 正確：`<div><p>文字在這裡</p></div>`
- ❌ 錯誤：`<div>文字在這裡</div>` - **文字不會出現在 PowerPoint 中**
- ❌ 錯誤：`<span>文字</span>` - **文字不會出現在 PowerPoint 中**
- 沒有文字標籤的 `<div>` 或 `<span>` 中的文字會被無聲地忽略

**絕不使用手動項目符號（•、-、* 等）** - 改用 `<ul>` 或 `<ol>` 清單

**僅使用通用的網頁安全字型：**
- ✅ 網頁安全字型：`Arial`、`Helvetica`、`Times New Roman`、`Georgia`、`Courier New`、`Verdana`、`Tahoma`、`Trebuchet MS`、`Impact`、`Comic Sans MS`
- ❌ 錯誤：`'Segoe UI'`、`'SF Pro'`、`'Roboto'`、自訂字型 - **可能導致呈現問題**

### 樣式設定

- 在 body 上使用 `display: flex` 以防止邊距摺疊破壞溢位驗證
- 使用 `margin` 調整間距（填充已計入尺寸）
- 內嵌格式：使用 `<b>`、`<i>`、`<u>` 標籤或帶有 CSS 樣式的 `<span>`
  - `<span>` 支援：`font-weight: bold`、`font-style: italic`、`text-decoration: underline`、`color: #rrggbb`
  - `<span>` 不支援：`margin`、`padding`（PowerPoint 文字執行中不支援）
  - 範例：`<span style="font-weight: bold; color: #667eea;">粗體藍色文字</span>`
- Flexbox 可運作 - 位置根據呈現的配置計算
- 在 CSS 中使用帶有 `#` 前置詞的十六進位色彩
- **文字對齐**：必要時使用 CSS `text-align`（`center`、`right` 等）作為 PptxGenJS 的提示，以便在文字長度稍微不同時進行文字格式設定

### 形狀樣式設定（僅限 DIV 元素）

**重要：背景、框線和陰影僅適用於 `<div>` 元素，不適用於文字元素（`<p>`、`<h1>`-`<h6>`、`<ul>`、`<ol>`）**

- **背景**：僅在 `<div>` 元素上使用 CSS `background` 或 `background-color`
  - 範例：`<div style="background: #f0f0f0;">` - 建立具備背景的形狀
- **框線**：`<div>` 元素上的 CSS `border` 轉換為 PowerPoint 形狀框線
  - 支援統一框線：`border: 2px solid #333333`
  - 支援部分框線：`border-left`、`border-right`、`border-top`、`border-bottom`（呈現為線條形狀）
  - 範例：`<div style="border-left: 8pt solid #E76F51;">`
- **邊框半徑**：`<div>` 元素上的 CSS `border-radius` 用於圓角
  - `border-radius: 50%` 或更高值會建立圓形形狀
  - 百分比 <50% 相對於形狀的較小尺寸計算
  - 支援 px 和 pt 單位（例如，`border-radius: 8pt;`、`border-radius: 12px;`）
  - 範例：100x200px 方塊上的 `<div style="border-radius: 25%;">` = 100px 的 25% = 25px 半徑
- **盒陰影**：`<div>` 元素上的 CSS `box-shadow` 轉換為 PowerPoint 陰影
  - 僅支援外部陰影（內部陰影會被忽略以防止損壞）
  - 範例：`<div style="box-shadow: 2px 2px 8px rgba(0, 0, 0, 0.3);">`
  - 注意：PowerPoint 不支援內部陰影，會被略過

### 圖示與漸層

- **關鍵：絕不使用 CSS 漸層（`linear-gradient`、`radial-gradient`）** - 它們不會轉換為 PowerPoint
- **務必先使用 Sharp 建立漸層/圖示 PNG，再在 HTML 中參考**
- 漸層：將 SVG 柵格化為 PNG 背景圖片
- 圖示：將 react-icons SVG 柵格化為 PNG 圖片
- 所有視覺效果必須在 HTML 呈現前預先呈現為柵格圖片

**使用 Sharp 光柵化圖示：**

```javascript
const React = require('react');
const ReactDOMServer = require('react-dom/server');
const sharp = require('sharp');
const { FaHome } = require('react-icons/fa');

async function rasterizeIconPng(IconComponent, color, size = "256", filename) {
  const svgString = ReactDOMServer.renderToStaticMarkup(
    React.createElement(IconComponent, { color: `#${color}`, size: size })
  );

  // Convert SVG to PNG using Sharp
  await sharp(Buffer.from(svgString))
    .png()
    .toFile(filename);

  return filename;
}

// 用法：在 HTML 中使用前光柵化圖示
const iconPath = await rasterizeIconPng(FaHome, "4472c4", "256", "home-icon.png");
// 然後在 HTML 中參考：<img src="home-icon.png" style="width: 40pt; height: 40pt;">
```

**使用 Sharp 光柵化漸層：**

```javascript
const sharp = require('sharp');

async function createGradientBackground(filename) {
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="1000" height="562.5">
    <defs>
      <linearGradient id="g" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" style="stop-color:#COLOR1"/>
        <stop offset="100%" style="stop-color:#COLOR2"/>
      </linearGradient>
    </defs>
    <rect width="100%" height="100%" fill="url(#g)"/>
  </svg>`;

  await sharp(Buffer.from(svg))
    .png()
    .toFile(filename);

  return filename;
}

// 用法：在 HTML 前建立漸層背景
const bgPath = await createGradientBackground("gradient-bg.png");
// 然後在 HTML 中：<body style="background-image: url('gradient-bg.png');">
```

### 範例

```html
<!DOCTYPE html>
<html>
<head>
<style>
html { background: #ffffff; }
body {
  width: 720pt; height: 405pt; margin: 0; padding: 0;
  background: #f5f5f5; font-family: Arial, sans-serif;
  display: flex;
}
.content { margin: 30pt; padding: 40pt; background: #ffffff; border-radius: 8pt; }
h1 { color: #2d3748; font-size: 32pt; }
.box {
  background: #70ad47; padding: 20pt; border: 3px solid #5a8f37;
  border-radius: 12pt; box-shadow: 3px 3px 10px rgba(0, 0, 0, 0.25);
}
</style>
</head>
<body>
<div class="content">
  <h1>Recipe Title</h1>
  <ul>
    <li><b>Item:</b> Description</li>
  </ul>
  <p>Text with <b>bold</b>, <i>italic</i>, <u>underline</u>.</p>
  <div id="chart" class="placeholder" style="width: 350pt; height: 200pt;"></div>

  <!-- 文字必須在 <p> 標籤中 -->
  <div class="box">
    <p>5</p>
  </div>
</div>
</body>
</html>
```

## 使用 html2pptx 函式庫

### 相依套件

這些函式庫已全域安裝且可供使用：
- `pptxgenjs`
- `playwright`
- `sharp`

### 基本用法

```javascript
const pptxgen = require('pptxgenjs');
const html2pptx = require('./html2pptx');

const pptx = new pptxgen();
pptx.layout = 'LAYOUT_16x9';  // 必須與 HTML body 尺寸相符

const { slide, placeholders } = await html2pptx('slide1.html', pptx);

// 新增圖表到預留位置區域
if (placeholders.length > 0) {
    slide.addChart(pptx.charts.LINE, chartData, placeholders[0]);
}

await pptx.writeFile('output.pptx');
```

### API 參考

#### 函數簽名
```javascript
await html2pptx(htmlFile, pres, options)
```

#### 參數
- `htmlFile`（字串）：HTML 檔案的路徑（絕對或相對）
- `pres`（pptxgen）：已設定配置的 PptxGenJS 簡報執行個體
- `options`（物件，選用）：
  - `tmpDir`（字串）：產生之檔案的臨時目錄（預設值：`process.env.TMPDIR || '/tmp'`）
  - `slide`（物件）：要重複使用的現有幻燈片（預設值：建立新幻燈片）

#### 傳回
```javascript
{
    slide: pptxgenSlide,           // 建立/更新的幻燈片
    placeholders: [                 // 預留位置位置的陣列
        { id: string, x: number, y: number, w: number, h: number },
        ...
    ]
}
```

### 驗證

該函式庫會自動驗證並在擲回前收集所有錯誤：

1. **HTML 尺寸必須與簡報配置相符** - 報告尺寸不相符
2. **內容不得溢位 body** - 報告精確測量的溢位
3. **CSS 漸層** - 報告不支援的漸層使用
4. **文字元素樣式** - 報告文字元素上的背景/框線/陰影（僅允許在 div 上）

**所有驗證錯誤會在單一錯誤訊息中一起收集並報告**，讓您可以一次修正所有問題，而不是逐個修正。

### 使用預留位置

```javascript
const { slide, placeholders } = await html2pptx('slide.html', pptx);

// 使用第一個預留位置
slide.addChart(pptx.charts.BAR, data, placeholders[0]);

// 依 ID 尋找
const chartArea = placeholders.find(p => p.id === 'chart-area');
slide.addChart(pptx.charts.LINE, data, chartArea);
```

### 完整範例

```javascript
const pptxgen = require('pptxgenjs');
const html2pptx = require('./html2pptx');

async function createPresentation() {
    const pptx = new pptxgen();
    pptx.layout = 'LAYOUT_16x9';
    pptx.author = '您的名稱';
    pptx.title = '我的簡報';

    // 幻燈片 1：標題
    const { slide: slide1 } = await html2pptx('slides/title.html', pptx);

    // 幻燈片 2：內容搭配圖表
    const { slide: slide2, placeholders } = await html2pptx('slides/data.html', pptx);

    const chartData = [{
        name: '銷售額',
        labels: ['Q1', 'Q2', 'Q3', 'Q4'],
        values: [4500, 5500, 6200, 7100]
    }];

    slide2.addChart(pptx.charts.BAR, chartData, {
        ...placeholders[0],
        showTitle: true,
        title: '季度銷售額',
        showCatAxisTitle: true,
        catAxisTitle: '季度',
        showValAxisTitle: true,
        valAxisTitle: '銷售額（千美元）'
    });

    // 儲存
    await pptx.writeFile({ fileName: 'presentation.pptx' });
    console.log('簡報已成功建立！');
}

createPresentation().catch(console.error);
```

## 使用 PptxGenJS

使用 `html2pptx` 將 HTML 轉換為幻燈片後，您將使用 PptxGenJS 新增動態內容，例如圖表、影像和其他元素。

### ⚠️ 重要規則

#### 色彩
- **絕不在 PptxGenJS 中使用 `#` 前置詞**搭配十六進位色彩 - 會導致檔案損壞
- ✅ 正確：`color: "FF0000"`、`fill: { color: "0066CC" }`
- ❌ 錯誤：`color: "#FF0000"`（破壞文件）

### 新增影像

始終從實際影像尺寸計算寬高比：

```javascript
// 取得影像尺寸：identify image.png | grep -o '[0-9]* x [0-9]*'
const imgWidth = 1860, imgHeight = 1519;  // 從實際檔案
const aspectRatio = imgWidth / imgHeight;

const h = 3;  // 最大高度
const w = h * aspectRatio;
const x = (10 - w) / 2;  // 在 16:9 幻燈片上置中

slide.addImage({ path: "chart.png", x, y: 1.5, w, h });
```

### 新增文字

```javascript
// 具備格式的豐富文字
slide.addText([
    { text: "粗體 ", options: { bold: true } },
    { text: "斜體 ", options: { italic: true } },
    { text: "一般" }
], {
    x: 1, y: 2, w: 8, h: 1
});
```

### 新增形狀

```javascript
// 矩形
slide.addShape(pptx.shapes.RECTANGLE, {
    x: 1, y: 1, w: 3, h: 2,
    fill: { color: "4472C4" },
    line: { color: "000000", width: 2 }
});

// 圓形
slide.addShape(pptx.shapes.OVAL, {
    x: 5, y: 1, w: 2, h: 2,
    fill: { color: "ED7D31" }
});

// 圓角矩形
slide.addShape(pptx.shapes.ROUNDED_RECTANGLE, {
    x: 1, y: 4, w: 3, h: 1.5,
    fill: { color: "70AD47" },
    rectRadius: 0.2
});
```

### 新增圖表

**大多數圖表所需：** 使用 `catAxisTitle`（類別）和 `valAxisTitle`（值）的軸標籤。

**圖表資料格式：**
- 對於簡單的長條/折線圖，請使用**含有所有標籤的單一數列**
- 每個數列會建立個別的圖例項目
- 標籤陣列定義 X 軸值

**時間序列資料 - 選擇正確的粒度：**
- **< 30 天**：使用每日分組（例如，"10-01"、"10-02"）- 避免建立單點圖表的每月彙總
- **30-365 天**：使用每月分組（例如，"2024-01"、"2024-02"）
- **> 365 天**：使用每年分組（例如，"2023"、"2024"）
- **驗證**：僅有 1 個資料點的圖表可能表示時間段的彙總不正確

```javascript
const { slide, placeholders } = await html2pptx('slide.html', pptx);

// 正確：含有所有標籤的單一數列
slide.addChart(pptx.charts.BAR, [{
    name: "2024 年銷售額",
    labels: ["Q1", "Q2", "Q3", "Q4"],
    values: [4500, 5500, 6200, 7100]
}], {
    ...placeholders[0],  // 使用預留位置位置
    barDir: 'col',       // 'col' = 垂直長條，'bar' = 水平
    showTitle: true,
    title: '季度銷售額',
    showLegend: false,   // 單一數列不需要圖例
    // 必須的軸標籤
    showCatAxisTitle: true,
    catAxisTitle: '季度',
    showValAxisTitle: true,
    valAxisTitle: '銷售額（千美元）',
    // 選用：控制縮放（根據資料範圍調整最小值以取得更好的視覺效果）
    valAxisMaxVal: 8000,
    valAxisMinVal: 0,  // 對計數/金額使用 0；對於叢集資料（例如 4500-7100），請考慮從較接近最小值開始
    valAxisMajorUnit: 2000,  // 控制 y 軸標籤間距以防止擁擠
    catAxisLabelRotate: 45,  // 如果擁擠，請旋轉標籤
    dataLabelPosition: 'outEnd',
    dataLabelColor: '000000',
    // 對單一數列圖表使用單一顏色
    chartColors: ["4472C4"]  // 所有長條相同顏色
});
```

#### 散點圖

**重要**：散點圖資料格式不尋常 - 第一個數列包含 X 軸值，後續數列包含 Y 值：

```javascript
// 準備資料
const data1 = [{ x: 10, y: 20 }, { x: 15, y: 25 }, { x: 20, y: 30 }];
const data2 = [{ x: 12, y: 18 }, { x: 18, y: 22 }];

const allXValues = [...data1.map(d => d.x), ...data2.map(d => d.x)];

slide.addChart(pptx.charts.SCATTER, [
    { name: 'X 軸', values: allXValues },  // 第一個數列 = X 值
    { name: '數列 1', values: data1.map(d => d.y) },  // 僅限 Y 值
    { name: '數列 2', values: data2.map(d => d.y) }   // 僅限 Y 值
], {
    x: 1, y: 1, w: 8, h: 4,
    lineSize: 0,  // 0 = 無連接線
    lineDataSymbol: 'circle',
    lineDataSymbolSize: 6,
    showCatAxisTitle: true,
    catAxisTitle: 'X 軸',
    showValAxisTitle: true,
    valAxisTitle: 'Y 軸',
    chartColors: ["4472C4", "ED7D31"]
});
```

#### 折線圖

```javascript
slide.addChart(pptx.charts.LINE, [{
    name: "溫度",
    labels: ["1 月", "2 月", "3 月", "4 月"],
    values: [32, 35, 42, 55]
}], {
    x: 1, y: 1, w: 8, h: 4,
    lineSize: 4,
    lineSmooth: true,
    // 必須的軸標籤
    showCatAxisTitle: true,
    catAxisTitle: '月份',
    showValAxisTitle: true,
    valAxisTitle: '溫度（°F）',
    // 選用：Y 軸範圍（根據資料範圍設定最小值以取得更好的視覺效果）
    valAxisMinVal: 0,     // 對於從 0 開始的範圍（計數、百分比等）
    valAxisMaxVal: 60,
    valAxisMajorUnit: 20,  // 控制 y 軸標籤間距以防止擁擠（例如，10、20、25）
    // valAxisMinVal: 30,  // 首選：對於叢集在範圍內的資料（例如 32-55 或評分 3-5），將軸開始設定為更接近最小值以顯示變異
    // 選用：圖表色彩
    chartColors: ["4472C4", "ED7D31", "A5A5A5"]
});
```

#### 圓餅圖（不需要軸標籤）

**關鍵**：圓餅圖需要**單一資料數列**，`labels` 陣列中的所有類別和 `values` 陣列中的對應值。

```javascript
slide.addChart(pptx.charts.PIE, [{
    name: "市場佔有率",
    labels: ["產品 A", "產品 B", "其他"],  // 單一陣列中的所有類別
    values: [35, 45, 20]  // 單一陣列中的所有值
}], {
    x: 2, y: 1, w: 6, h: 4,
    showPercent: true,
    showLegend: true,
    legendPos: 'r',  // 右方
    chartColors: ["4472C4", "ED7D31", "A5A5A5"]
});
```

#### 多個資料數列

```javascript
slide.addChart(pptx.charts.LINE, [
    {
        name: "產品 A",
        labels: ["Q1", "Q2", "Q3", "Q4"],
        values: [10, 20, 30, 40]
    },
    {
        name: "產品 B",
        labels: ["Q1", "Q2", "Q3", "Q4"],
        values: [15, 25, 20, 35]
    }
], {
    x: 1, y: 1, w: 8, h: 4,
    showCatAxisTitle: true,
    catAxisTitle: '季度',
    showValAxisTitle: true,
    valAxisTitle: '營收（百萬美元）'
});
```

### 圖表色彩

**關鍵**：使用**不含** `#` 前置詞的十六進位色彩 - 包含 `#` 會導致檔案損壞。

**將圖表色彩與您選擇的設計調色盤對齐**，確保資料視覺效果有足夠的對比和鮮明度。調整色彩以便：
- 相鄰數列之間有強對比
- 相對於幻燈片背景的可讀性
- 無障礙（避免僅使用紅綠組合）

```javascript
// 範例：受海洋調色盤啟發的圖表色彩（已調整對比）
const chartColors = ["16A085", "FF6B9D", "2C3E50", "F39C12", "9B59B6"];

// 單一數列圖表：為所有長條/點使用一個色彩
slide.addChart(pptx.charts.BAR, [{
    name: "銷售額",
    labels: ["Q1", "Q2", "Q3", "Q4"],
    values: [4500, 5500, 6200, 7100]
}], {
    ...placeholders[0],
    chartColors: ["16A085"],  // 所有長條相同顏色
    showLegend: false
});

// 多數列圖表：每個數列取得不同的色彩
slide.addChart(pptx.charts.LINE, [
    { name: "產品 A", labels: ["Q1", "Q2", "Q3"], values: [10, 20, 30] },
    { name: "產品 B", labels: ["Q1", "Q2", "Q3"], values: [15, 25, 20] }
], {
    ...placeholders[0],
    chartColors: ["16A085", "FF6B9D"]  // 每個數列一個色彩
});
```

### 新增表格

表格可以使用基本或進階格式新增：

#### 基本表格

```javascript
slide.addTable([
    ["標題 1", "標題 2", "標題 3"],
    ["列 1，欄 1", "列 1，欄 2", "列 1，欄 3"],
    ["列 2，欄 1", "列 2，欄 2", "列 2，欄 3"]
], {
    x: 0.5,
    y: 1,
    w: 9,
    h: 3,
    border: { pt: 1, color: "999999" },
    fill: { color: "F1F1F1" }
});
```

#### 自訂格式的表格

```javascript
const tableData = [
    // 具備自訂樣式的標題列
    [
        { text: "產品", options: { fill: { color: "4472C4" }, color: "FFFFFF", bold: true } },
        { text: "營收", options: { fill: { color: "4472C4" }, color: "FFFFFF", bold: true } },
        { text: "成長", options: { fill: { color: "4472C4" }, color: "FFFFFF", bold: true } }
    ],
    // 資料列
    ["產品 A", "$50M", "+15%"],
    ["產品 B", "$35M", "+22%"],
    ["產品 C", "$28M", "+8%"]
];

slide.addTable(tableData, {
    x: 1,
    y: 1.5,
    w: 8,
    h: 3,
    colW: [3, 2.5, 2.5],  // 欄寬
    rowH: [0.5, 0.6, 0.6, 0.6],  // 列高
    border: { pt: 1, color: "CCCCCC" },
    align: "center",
    valign: "middle",
    fontSize: 14
});
```

#### 合併儲存格的表格

```javascript
const mergedTableData = [
    [
        { text: "Q1 結果", options: { colspan: 3, fill: { color: "4472C4" }, color: "FFFFFF", bold: true } }
    ],
    ["產品", "銷售額", "市場佔有率"],
    ["產品 A", "$25M", "35%"],
    ["產品 B", "$18M", "25%"]
];

slide.addTable(mergedTableData, {
    x: 1,
    y: 1,
    w: 8,
    h: 2.5,
    colW: [3, 2.5, 2.5],
    border: { pt: 1, color: "DDDDDD" }
});
```

### 表格選項

常見的表格選項：
- `x, y, w, h` - 位置和尺寸
- `colW` - 欄寬陣列（以英吋為單位）
- `rowH` - 列高陣列（以英吋為單位）
- `border` - 框線樣式：`{ pt: 1, color: "999999" }`
- `fill` - 背景色彩（無 # 前置詞）
- `align` - 文字對齐：「left」、「center」、「right」
- `valign` - 垂直對齐：「top」、「middle」、「bottom」
- `fontSize` - 文字大小
- `autoPage` - 內容溢位時自動建立新幻燈片