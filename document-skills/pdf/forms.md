**重要提示：您必須按順序完成以下步驟。請勿跳過任何步驟。**

如果您需要填入 PDF 表單，首先檢查 PDF 是否有可填寫的表單欄位。從此檔案的目錄執行此指令碼：
 `python scripts/check_fillable_fields <file.pdf>`，根據結果選擇進入「可填寫欄位」或「不可填寫欄位」部分，並按照相應的說明操作。

# 可填寫欄位
如果 PDF 具有可填寫的表單欄位：
- 從此檔案的目錄執行此指令碼：`python scripts/extract_form_field_info.py <input.pdf> <field_info.json>`。它將建立一個 JSON 檔案，其中包含欄位清單，格式如下：
```
[
  {
    "field_id": (欄位的唯一 ID),
    "page": (頁碼，從 1 開始計數),
    "rect": ([左, 下, 右, 上] PDF 座標中的邊界框，y=0 是頁面底部),
    "type": ("text", "checkbox", "radio_group", 或 "choice"),
  },
  // 核選方塊具有 "checked_value" 和 "unchecked_value" 屬性：
  {
    "field_id": (欄位的唯一 ID),
    "page": (頁碼，從 1 開始計數),
    "type": "checkbox",
    "checked_value": (將欄位設定為此值以勾選核選方塊),
    "unchecked_value": (將欄位設定為此值以取消勾選核選方塊),
  },
  // 單選按鈕群組具有包含可選選項的 "radio_options" 清單。
  {
    "field_id": (欄位的唯一 ID),
    "page": (頁碼，從 1 開始計數),
    "type": "radio_group",
    "radio_options": [
      {
        "value": (將欄位設定為此值以選擇此單選按鈕選項),
        "rect": (此選項的單選按鈕的邊界框)
      },
      // 其他單選按鈕選項
    ]
  },
  // 多選欄位具有包含可選選項的 "choice_options" 清單：
  {
    "field_id": (欄位的唯一 ID),
    "page": (頁碼，從 1 開始計數),
    "type": "choice",
    "choice_options": [
      {
        "value": (將欄位設定為此值以選擇此選項),
        "text": (選項的顯示文字)
      },
      // 其他多選選項
    ],
  }
]
```
- 使用此指令碼將 PDF 轉換為 PNG（每頁一個影像）（從此檔案的目錄執行）：
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
然後分析影像以確定每個表單欄位的用途（請務必將邊界框 PDF 座標轉換為影像座標）。
- 建立格式如下的 `field_values.json` 檔案，包含要為每個欄位輸入的值：
```
[
  {
    "field_id": "last_name", // 必須與 `extract_form_field_info.py` 中的 field_id 相符
    "description": "使用者的姓氏",
    "page": 1, // 必須與 field_info.json 中的「頁」值相符
    "value": "Simpson"
  },
  {
    "field_id": "Checkbox12",
    "description": "如果使用者年滿 18 歲應勾選的核選方塊",
    "page": 1,
    "value": "/On" // 如果這是核選方塊，使用其 "checked_value" 值來勾選它。如果這是單選按鈕群組，使用 "radio_options" 中的其中一個 "value" 值。
  },
  // 更多欄位
]
```
- 從此檔案的目錄執行 `fill_fillable_fields.py` 指令碼以建立填入的 PDF：
`python scripts/fill_fillable_fields.py <input pdf> <field_values.json> <output pdf>`
此指令碼將驗證您提供的欄位 ID 和值是否有效；如果列印錯誤訊息，請更正相應的欄位，然後重試。

# 不可填寫欄位
如果 PDF 沒有可填寫的表單欄位，您需要以視覺方式確定應在何處添加資料，並建立文字註釋。請*完全按照*以下步驟操作。您必須執行所有這些步驟，以確保表單準確完成。每個步驟的詳細資訊如下。
- 將 PDF 轉換為 PNG 影像並確定欄位邊界框。
- 建立 JSON 檔案，其中包含欄位資訊和顯示邊界框的驗證影像。
- 驗證邊界框。
- 使用邊界框填入表單。

## 步驟 1：視覺分析（必需）
- 將 PDF 轉換為 PNG 影像。從此檔案的目錄執行此指令碼：
`python scripts/convert_pdf_to_images.py <file.pdf> <output_directory>`
此指令碼將為 PDF 中的每一頁建立一個 PNG 影像。
- 仔細檢查每個 PNG 影像，識別所有表單欄位和使用者應輸入資料的區域。對於使用者應輸入文字的每個表單欄位，為表單欄位標籤和使用者應輸入文字的區域確定邊界框。標籤和輸入邊界框**不得相交**；文字輸入框應僅包括應輸入資料的區域。通常此區域將在標籤的旁邊、上方或下方。輸入邊界框必須足夠高和寬以包含其文字。

以下是您可能看到的一些表單結構範例：

*標籤在方塊內*
```
┌────────────────────────┐
│ Name:                  │
└────────────────────────┘
```
輸入區域應位於「Name」標籤的右側，並延伸至方塊邊緣。

*標籤在線前方*
```
Email: _______________________
```
輸入區域應位於線上方，並包括其整個寬度。

*標籤在線下方*
```
_________________________
Name
```
輸入區域應位於線上方，並包括線的整個寬度。這對於簽名和日期欄位很常見。

*標籤在線上方*
```
Please enter any special requests:
________________________________________________
```
輸入區域應從標籤底部延伸到線，並應包括線的整個寬度。

*核選方塊*
```
Are you a US citizen? Yes □  No □
```
對於核選方塊：
- 尋找小方形框 (□) - 這些是要定位的實際核選方塊。它們可能位於其標籤的左側或右側。
- 區分標籤文字（「Yes」、「No」）和可點擊的核選方塊方形框。
- 輸入邊界框應僅覆蓋小方形框，而不是文字標籤。

### 步驟 2：建立 fields.json 和驗證影像（必需）
- 建立名為 `fields.json` 的檔案，其中包含以此格式的表單欄位和邊界框資訊：
```
{
  "pages": [
    {
      "page_number": 1,
      "image_width": (第一頁影像寬度（像素)),
      "image_height": (第一頁影像高度（像素)),
    },
    {
      "page_number": 2,
      "image_width": (第二頁影像寬度（像素)),
      "image_height": (第二頁影像高度（像素)),
    }
    // 其他頁面
  ],
  "form_fields": [
    // 文字欄位的範例。
    {
      "page_number": 1,
      "description": "應在此輸入使用者的姓氏",
      // 邊界框為 [左, 上, 右, 下]。標籤和文字輸入的邊界框不應重疊。
      "field_label": "Last name",
      "label_bounding_box": [30, 125, 95, 142],
      "entry_bounding_box": [100, 125, 280, 142],
      "entry_text": {
        "text": "Johnson", // 此文字將作為註釋添加到 entry_bounding_box 位置
        "font_size": 14, // 選項，預設為 14
        "font_color": "000000", // 選項，RRGGBB 格式，預設為 000000（黑色）
      }
    },
    // 核選方塊的範例。針對輸入邊界框中的方形框，而不是文字
    {
      "page_number": 2,
      "description": "如果使用者超過 18 歲應勾選的核選方塊",
      "entry_bounding_box": [140, 525, 155, 540],  // 核選方塊方形框上的小方塊
      "field_label": "Yes",
      "label_bounding_box": [100, 525, 132, 540],  // 包含「Yes」文字的方塊
      // 使用「X」來勾選核選方塊。
      "entry_text": {
        "text": "X",
      }
    }
    // 其他表單欄位項目
  ]
}
```

通過從此檔案的目錄為每一頁執行此指令碼來建立驗證影像：
`python scripts/create_validation_image.py <page_number> <path_to_fields.json> <input_image_path> <output_image_path>`

驗證影像將在應輸入文字的位置有紅色矩形，並在標籤文字上有藍色矩形。

### 步驟 3：驗證邊界框（必需）
#### 自動交叉檢查
- 通過使用 `check_bounding_boxes.py` 指令碼檢查 fields.json 檔案來驗證邊界框不相交並且輸入邊界框足夠高（從此檔案的目錄執行）：
`python scripts/check_bounding_boxes.py <JSON file>`

如果有錯誤，重新分析相關欄位，調整邊界框，並迭代直到沒有剩餘錯誤。請記住：標籤（藍色）邊界框應包含文字標籤，輸入（紅色）框則不應包含。

#### 手動影像檢查
**重要提示：在未視覺檢查驗證影像的情況下，請勿繼續。**
- 紅色矩形**必須僅**覆蓋輸入區域
- 紅色矩形**不得**包含任何文字
- 藍色矩形應包含標籤文字
- 對於核選方塊：
  - 紅色矩形**必須**以核選方塊方形框為中心
  - 藍色矩形應覆蓋核選方塊的文字標籤

- 如果任何矩形看起來不正確，修復 fields.json，重新生成驗證影像，並再次驗證。重複此過程直到邊界框完全準確。


### 步驟 4：將註釋添加到 PDF
從此檔案的目錄執行此指令碼，以使用 fields.json 中的資訊建立填入的 PDF：
`python scripts/fill_pdf_form_with_annotations.py <input_pdf_path> <path_to_fields.json> <output_pdf_path>`
