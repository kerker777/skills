# Office Open XML 技術參考

**重要：開始之前請閱讀本文件全部內容。** 本文件涵蓋：
- [技術指南](#technical-guidelines) - 結構描述合規規則和驗證要求
- [文檔內容模式](#document-content-patterns) - 標題、列表、表格、格式等的 XML 模式
- [文檔庫 (Python)](#document-library-python) - 用於 OOXML 操作的建議方法，包括自動基礎設施設置
- [追蹤變更 (修訂標示)](#tracked-changes-redlining) - 實施追蹤變更的 XML 模式

## 技術指南

### 結構描述合規
- **`<w:pPr>` 中的元素順序**：`<w:pStyle>`、`<w:numPr>`、`<w:spacing>`、`<w:ind>`、`<w:jc>`
- **空白符號**：對具有前導/尾隨空白符的 `<w:t>` 元素新增 `xml:space='preserve'`
- **Unicode**：在 ASCII 內容中逸出字元：`"` 變為 `&#8220;`
  - **字元編碼參考**：彎引號 `""` 變為 `&#8220;&#8221;`、撇號 `'` 變為 `&#8217;`、破折號 `—` 變為 `&#8212;`
- **追蹤變更**：在 `<w:r>` 元素外使用 `<w:del>` 和 `<w:ins>` 標籤，並加上 `w:author="Claude"`
  - **關鍵**：`<w:ins>` 以 `</w:ins>` 結尾，`<w:del>` 以 `</w:del>` 結尾 - 勿混用
  - **RSID 必須是 8 位十六進位**：使用類似 `00AB1234` 的值（僅限 0-9、A-F 字元）
  - **trackRevisions 放置**：在 settings.xml 中 `<w:proofState>` 之後新增 `<w:trackRevisions/>`
- **影像**：新增至 `word/media/`、在 `document.xml` 中參考、設定尺寸以防止溢位

## 文檔內容模式

### 基本結構
```xml
<w:p>
  <w:r><w:t>文字內容</w:t></w:r>
</w:p>
```

### 標題和樣式
```xml
<w:p>
  <w:pPr>
    <w:pStyle w:val="Title"/>
    <w:jc w:val="center"/>
  </w:pPr>
  <w:r><w:t>Document Title</w:t></w:r>
</w:p>

<w:p>
  <w:pPr><w:pStyle w:val="Heading2"/></w:pPr>
  <w:r><w:t>Section Heading</w:t></w:r>
</w:p>
```

### 文字格式
```xml
<!-- 粗體 -->
<w:r><w:rPr><w:b/><w:bCs/></w:rPr><w:t>粗體</w:t></w:r>
<!-- 斜體 -->
<w:r><w:rPr><w:i/><w:iCs/></w:rPr><w:t>斜體</w:t></w:r>
<!-- 底線 -->
<w:r><w:rPr><w:u w:val="single"/></w:rPr><w:t>已加底線</w:t></w:r>
<!-- 反白 -->
<w:r><w:rPr><w:highlight w:val="yellow"/></w:rPr><w:t>已反白</w:t></w:r>
```

### 列表
```xml
<!-- 編號列表 -->
<w:p>
  <w:pPr>
    <w:pStyle w:val="ListParagraph"/>
    <w:numPr><w:ilvl w:val="0"/><w:numId w:val="1"/></w:numPr>
    <w:spacing w:before="240"/>
  </w:pPr>
  <w:r><w:t>第一項</w:t></w:r>
</w:p>

<!-- 編號列表從 1 開始重新開始 - 使用不同的 numId -->
<w:p>
  <w:pPr>
    <w:pStyle w:val="ListParagraph"/>
    <w:numPr><w:ilvl w:val="0"/><w:numId w:val="2"/></w:numPr>
    <w:spacing w:before="240"/>
  </w:pPr>
  <w:r><w:t>新列表項 1</w:t></w:r>
</w:p>

<!-- 項目符號清單（第 2 層） -->
<w:p>
  <w:pPr>
    <w:pStyle w:val="ListParagraph"/>
    <w:numPr><w:ilvl w:val="1"/><w:numId w:val="1"/></w:numPr>
    <w:spacing w:before="240"/>
    <w:ind w:left="900"/>
  </w:pPr>
  <w:r><w:t>項目符號項</w:t></w:r>
</w:p>
```

### 表格
```xml
<w:tbl>
  <w:tblPr>
    <w:tblStyle w:val="TableGrid"/>
    <w:tblW w:w="0" w:type="auto"/>
  </w:tblPr>
  <w:tblGrid>
    <w:gridCol w:w="4675"/><w:gridCol w:w="4675"/>
  </w:tblGrid>
  <w:tr>
    <w:tc>
      <w:tcPr><w:tcW w:w="4675" w:type="dxa"/></w:tcPr>
      <w:p><w:r><w:t>儲存格 1</w:t></w:r></w:p>
    </w:tc>
    <w:tc>
      <w:tcPr><w:tcW w:w="4675" w:type="dxa"/></w:tcPr>
      <w:p><w:r><w:t>儲存格 2</w:t></w:r></w:p>
    </w:tc>
  </w:tr>
</w:tbl>
```

### 版面配置
```xml
<!-- 新章節前的分頁符號（常見模式） -->
<w:p>
  <w:r>
    <w:br w:type="page"/>
  </w:r>
</w:p>
<w:p>
  <w:pPr>
    <w:pStyle w:val="Heading1"/>
  </w:pPr>
  <w:r>
    <w:t>新章節標題</w:t>
  </w:r>
</w:p>

<!-- 置中段落 -->
<w:p>
  <w:pPr>
    <w:spacing w:before="240" w:after="0"/>
    <w:jc w:val="center"/>
  </w:pPr>
  <w:r><w:t>置中文字</w:t></w:r>
</w:p>

<!-- 字體變更 - 段落層級（套用至所有執行） -->
<w:p>
  <w:pPr>
    <w:rPr><w:rFonts w:ascii="Courier New" w:hAnsi="Courier New"/></w:rPr>
  </w:pPr>
  <w:r><w:t>等寬字體文字</w:t></w:r>
</w:p>

<!-- 字體變更 - 執行層級（僅限此文字） -->
<w:p>
  <w:r>
    <w:rPr><w:rFonts w:ascii="Courier New" w:hAnsi="Courier New"/></w:rPr>
    <w:t>此文字為 Courier New</w:t>
  </w:r>
  <w:r><w:t>，此文字使用預設字體</w:t></w:r>
</w:p>
```

## 檔案更新

新增內容時，更新這些檔案：

**`word/_rels/document.xml.rels`:**
```xml
<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/numbering" Target="numbering.xml"/>
<Relationship Id="rId5" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/image" Target="media/image1.png"/>
```

**`[Content_Types].xml`:**
```xml
<Default Extension="png" ContentType="image/png"/>
<Override PartName="/word/numbering.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.numbering+xml"/>
```

### 影像
**關鍵**：計算尺寸以防止頁面溢位並保持寬高比。

```xml
<!-- 最小必要結構 -->
<w:p>
  <w:r>
    <w:drawing>
      <wp:inline>
        <wp:extent cx="2743200" cy="1828800"/>
        <wp:docPr id="1" name="圖片 1"/>
        <a:graphic xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main">
          <a:graphicData uri="http://schemas.openxmlformats.org/drawingml/2006/picture">
            <pic:pic xmlns:pic="http://schemas.openxmlformats.org/drawingml/2006/picture">
              <pic:nvPicPr>
                <pic:cNvPr id="0" name="image1.png"/>
                <pic:cNvPicPr/>
              </pic:nvPicPr>
              <pic:blipFill>
                <a:blip r:embed="rId5"/>
                <!-- 新增以保持寬高比的延伸填充 -->
                <a:stretch>
                  <a:fillRect/>
                </a:stretch>
              </pic:blipFill>
              <pic:spPr>
                <a:xfrm>
                  <a:ext cx="2743200" cy="1828800"/>
                </a:xfrm>
                <a:prstGeom prst="rect"/>
              </pic:spPr>
            </pic:pic>
          </a:graphicData>
        </a:graphic>
      </wp:inline>
    </w:drawing>
  </w:r>
</w:p>
```

### 連結（超連結）

**重要**：所有超連結（內部和外部）都需要在 styles.xml 中定義 Hyperlink 樣式。若無此樣式，連結會以一般文字顯示，而非藍色帶底線的可點擊連結。

**外部連結：**
```xml
<!-- 在 document.xml 中 -->
<w:hyperlink r:id="rId5">
  <w:r>
    <w:rPr><w:rStyle w:val="Hyperlink"/></w:rPr>
    <w:t>連結文字</w:t>
  </w:r>
</w:hyperlink>

<!-- 在 word/_rels/document.xml.rels 中 -->
<Relationship Id="rId5" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/hyperlink"
              Target="https://www.example.com/" TargetMode="External"/>
```

**內部連結：**

```xml
<!-- 連結至書籤 -->
<w:hyperlink w:anchor="myBookmark">
  <w:r>
    <w:rPr><w:rStyle w:val="Hyperlink"/></w:rPr>
    <w:t>連結文字</w:t>
  </w:r>
</w:hyperlink>

<!-- 書籤目標 -->
<w:bookmarkStart w:id="0" w:name="myBookmark"/>
<w:r><w:t>目標內容</w:t></w:r>
<w:bookmarkEnd w:id="0"/>
```

**超連結樣式（styles.xml 中必需）：**
```xml
<w:style w:type="character" w:styleId="Hyperlink">
  <w:name w:val="Hyperlink"/>
  <w:basedOn w:val="DefaultParagraphFont"/>
  <w:uiPriority w:val="99"/>
  <w:unhideWhenUsed/>
  <w:rPr>
    <w:color w:val="467886" w:themeColor="hyperlink"/>
    <w:u w:val="single"/>
  </w:rPr>
</w:style>
```

## 文檔庫 (Python)

對所有追蹤變更和註解使用 `scripts/document.py` 中的 Document 類別。它會自動處理基礎設施設置（people.xml、RSID、settings.xml、註解檔案、關係、內容類型）。僅在庫不支援的複雜情況下才使用直接 XML 操作。

**使用 Unicode 和實體：**
- **搜尋**：實體標記法和 Unicode 字元都有效 - `contains="&#8220;Company"` 和 `contains="\u201cCompany"` 會找到相同的文字
- **取代**：使用實體 (`&#8220;`) 或 Unicode (`\u201c`) - 兩者都有效，並將根據檔案編碼適當轉換（ascii → 實體、utf-8 → Unicode）

### 初始化

**尋找 docx 技能根目錄**（包含 `scripts/` 和 `ooxml/` 的目錄）：
```bash
# 搜尋 document.py 以尋找技能根目錄
# 注意：此處以 /mnt/skills 為例；請檢查您的上下文以了解實際位置
find /mnt/skills -name "document.py" -path "*/docx/scripts/*" 2>/dev/null | head -1
# 範例輸出：/mnt/skills/docx/scripts/document.py
# 技能根目錄：/mnt/skills/docx
```

**執行您的指令碼時設定 PYTHONPATH** 為 docx 技能根目錄：
```bash
PYTHONPATH=/mnt/skills/docx python your_script.py
```

**在您的指令碼中**，從技能根目錄匯入：
```python
from scripts.document import Document, DocxXMLEditor

# 基本初始化（自動建立暫存副本並設置基礎設施）
doc = Document('unpacked')

# 自訂作者和首字母
doc = Document('unpacked', author="John Doe", initials="JD")

# 啟用追蹤修訂模式
doc = Document('unpacked', track_revisions=True)

# 指定自訂 RSID（若未提供，則自動產生）
doc = Document('unpacked', rsid="07DC5ECB")
```

### 建立追蹤變更

**關鍵**：僅標記實際變更的文字。將所有未變更的文字保持在 `<w:del>`/`<w:ins>` 標籤之外。標記未變更的文字會使編輯顯得不夠專業且更難審視。

**屬性處理**：Document 類別會自動將屬性（w:id、w:date、w:rsidR、w:rsidDel、w16du:dateUtc、xml:space）注入新元素中。保留原始文檔中的未變更文字時，複製包含現有屬性的原始 `<w:r>` 元素以維護文檔完整性。

**方法選擇指南**：
- **對一般文字新增您自己的變更**：搭配 `<w:del>`/`<w:ins>` 標籤使用 `replace_node()`，或使用 `suggest_deletion()` 移除整個 `<w:r>` 或 `<w:p>` 元素
- **部分修改另一個作者的追蹤變更**：使用 `replace_node()` 將您的變更巢狀嵌套在其 `<w:ins>`/`<w:del>` 中
- **完全拒絕另一個作者的插入**：在 `<w:ins>` 元素上使用 `revert_insertion()`（不是 `suggest_deletion()`）
- **完全拒絕另一個作者的刪除**：在 `<w:del>` 元素上使用 `revert_deletion()` 以使用追蹤變更還原已刪除的內容

```python
# 最小編輯 - 變更一個單字："The report is monthly" → "The report is quarterly"
# 原始：<w:r w:rsidR="00AB12CD"><w:rPr><w:rFonts w:ascii="Calibri"/></w:rPr><w:t>The report is monthly</w:t></w:r>
node = doc["word/document.xml"].get_node(tag="w:r", contains="The report is monthly")
rpr = tags[0].toxml() if (tags := node.getElementsByTagName("w:rPr")) else ""
replacement = f'<w:r w:rsidR="00AB12CD">{rpr}<w:t>The report is </w:t></w:r><w:del><w:r>{rpr}<w:delText>monthly</w:delText></w:r></w:del><w:ins><w:r>{rpr}<w:t>quarterly</w:t></w:r></w:ins>'
doc["word/document.xml"].replace_node(node, replacement)

# 最小編輯 - 變更數字："within 30 days" → "within 45 days"
# 原始：<w:r w:rsidR="00XYZ789"><w:rPr><w:rFonts w:ascii="Calibri"/></w:rPr><w:t>within 30 days</w:t></w:r>
node = doc["word/document.xml"].get_node(tag="w:r", contains="within 30 days")
rpr = tags[0].toxml() if (tags := node.getElementsByTagName("w:rPr")) else ""
replacement = f'<w:r w:rsidR="00XYZ789">{rpr}<w:t>within </w:t></w:r><w:del><w:r>{rpr}<w:delText>30</w:delText></w:r></w:del><w:ins><w:r>{rpr}<w:t>45</w:t></w:r></w:ins><w:r w:rsidR="00XYZ789">{rpr}<w:t> days</w:t></w:r>'
doc["word/document.xml"].replace_node(node, replacement)

# 完整取代 - 即使取代所有文字也保留格式
node = doc["word/document.xml"].get_node(tag="w:r", contains="apple")
rpr = tags[0].toxml() if (tags := node.getElementsByTagName("w:rPr")) else ""
replacement = f'<w:del><w:r>{rpr}<w:delText>apple</w:delText></w:r></w:del><w:ins><w:r>{rpr}<w:t>banana orange</w:t></w:r></w:ins>'
doc["word/document.xml"].replace_node(node, replacement)

# 插入新內容（不需要屬性 - 自動注入）
node = doc["word/document.xml"].get_node(tag="w:r", contains="existing text")
doc["word/document.xml"].insert_after(node, '<w:ins><w:r><w:t>new text</w:t></w:r></w:ins>')

# 部分刪除另一個作者的插入
# 原始：<w:ins w:author="Jane Smith" w:date="..."><w:r><w:t>quarterly financial report</w:t></w:r></w:ins>
# 目標：僅刪除 "financial" 以使其變為 "quarterly report"
node = doc["word/document.xml"].get_node(tag="w:ins", attrs={"w:id": "5"})
# 重要：保留外部 <w:ins> 上的 w:author="Jane Smith" 以維護作者身份
replacement = '''<w:ins w:author="Jane Smith" w:date="2025-01-15T10:00:00Z">
  <w:r><w:t>quarterly </w:t></w:r>
  <w:del><w:r><w:delText>financial </w:delText></w:r></w:del>
  <w:r><w:t>report</w:t></w:r>
</w:ins>'''
doc["word/document.xml"].replace_node(node, replacement)

# 變更另一個作者的插入的一部分
# 原始：<w:ins w:author="Jane Smith"><w:r><w:t>in silence, safe and sound</w:t></w:r></w:ins>
# 目標：變更 "safe and sound" 為 "soft and unbound"
node = doc["word/document.xml"].get_node(tag="w:ins", attrs={"w:id": "8"})
replacement = f'''<w:ins w:author="Jane Smith" w:date="2025-01-15T10:00:00Z">
  <w:r><w:t>in silence, </w:t></w:r>
</w:ins>
<w:ins>
  <w:r><w:t>soft and unbound</w:t></w:r>
</w:ins>
<w:ins w:author="Jane Smith" w:date="2025-01-15T10:00:00Z">
  <w:del><w:r><w:delText>safe and sound</w:delText></w:r></w:del>
</w:ins>'''
doc["word/document.xml"].replace_node(node, replacement)

# 刪除整個執行（僅在刪除所有內容時使用；部分刪除請使用 replace_node）
node = doc["word/document.xml"].get_node(tag="w:r", contains="text to delete")
doc["word/document.xml"].suggest_deletion(node)

# 刪除整個段落（原地處理，同時處理一般和編號清單段落）
para = doc["word/document.xml"].get_node(tag="w:p", contains="paragraph to delete")
doc["word/document.xml"].suggest_deletion(para)

# 新增編號清單項目
target_para = doc["word/document.xml"].get_node(tag="w:p", contains="existing list item")
pPr = tags[0].toxml() if (tags := target_para.getElementsByTagName("w:pPr")) else ""
new_item = f'<w:p>{pPr}<w:r><w:t>New item</w:t></w:r></w:p>'
tracked_para = DocxXMLEditor.suggest_paragraph(new_item)
doc["word/document.xml"].insert_after(target_para, tracked_para)
# 選用：在內容前新增間距段落以獲得更好的視覺分隔
# spacing = DocxXMLEditor.suggest_paragraph('<w:p><w:pPr><w:pStyle w:val="ListParagraph"/></w:pPr></w:p>')
# doc["word/document.xml"].insert_after(target_para, spacing + tracked_para)
```

### 新增註解

```python
# 新增跨越兩個現有追蹤變更的註解
# 注意：w:id 是自動產生的。僅在您從 XML 檢查中知道它時才按 w:id 搜尋
start_node = doc["word/document.xml"].get_node(tag="w:del", attrs={"w:id": "1"})
end_node = doc["word/document.xml"].get_node(tag="w:ins", attrs={"w:id": "2"})
doc.add_comment(start=start_node, end=end_node, text="Explanation of this change")

# 在段落上新增註解
para = doc["word/document.xml"].get_node(tag="w:p", contains="paragraph text")
doc.add_comment(start=para, end=para, text="Comment on this paragraph")

# 在新建立的追蹤變更上新增註解
# 首先建立追蹤變更
node = doc["word/document.xml"].get_node(tag="w:r", contains="old")
new_nodes = doc["word/document.xml"].replace_node(
    node,
    '<w:del><w:r><w:delText>old</w:delText></w:r></w:del><w:ins><w:r><w:t>new</w:t></w:r></w:ins>'
)
# 然後在新建立的元素上新增註解
# new_nodes[0] 是 <w:del>，new_nodes[1] 是 <w:ins>
doc.add_comment(start=new_nodes[0], end=new_nodes[1], text="Changed old to new per requirements")

# 回覆現有註解
doc.reply_to_comment(parent_comment_id=0, text="I agree with this change")
```

### 拒絕追蹤變更

**重要**：使用 `revert_insertion()` 拒絕插入，使用 `revert_deletion()` 以使用追蹤變更還原刪除。僅針對一般未標記內容使用 `suggest_deletion()`。

```python
# 拒絕插入（將其包裝在刪除中）
# 當另一個作者插入了您想刪除的文字時使用
ins = doc["word/document.xml"].get_node(tag="w:ins", attrs={"w:id": "5"})
nodes = doc["word/document.xml"].revert_insertion(ins)  # 傳回 [ins]

# 拒絕刪除（建立插入以還原已刪除的內容）
# 當另一個作者刪除了您想還原的文字時使用
del_elem = doc["word/document.xml"].get_node(tag="w:del", attrs={"w:id": "3"})
nodes = doc["word/document.xml"].revert_deletion(del_elem)  # 傳回 [del_elem, new_ins]

# 拒絕段落中的所有插入
para = doc["word/document.xml"].get_node(tag="w:p", contains="paragraph text")
nodes = doc["word/document.xml"].revert_insertion(para)  # 傳回 [para]

# 拒絕段落中的所有刪除
para = doc["word/document.xml"].get_node(tag="w:p", contains="paragraph text")
nodes = doc["word/document.xml"].revert_deletion(para)  # 傳回 [para]
```

### 插入影像

**關鍵**：Document 類別使用位於 `doc.unpacked_path` 的暫存副本。始終將影像複製到此暫存目錄，而非原始解壓縮資料夾。

```python
from PIL import Image
import shutil, os

# 首先初始化文檔
doc = Document('unpacked')

# 複製影像並計算具有寬高比的全寬度尺寸
media_dir = os.path.join(doc.unpacked_path, 'word/media')
os.makedirs(media_dir, exist_ok=True)
shutil.copy('image.png', os.path.join(media_dir, 'image1.png'))
img = Image.open(os.path.join(media_dir, 'image1.png'))
width_emus = int(6.5 * 914400)  # 6.5" 可用寬度，914400 EMU/英吋
height_emus = int(width_emus * img.size[1] / img.size[0])

# 新增關係和內容類型
rels_editor = doc['word/_rels/document.xml.rels']
next_rid = rels_editor.get_next_rid()
rels_editor.append_to(rels_editor.dom.documentElement,
    f'<Relationship Id="{next_rid}" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/image" Target="media/image1.png"/>')
doc['[Content_Types].xml'].append_to(doc['[Content_Types].xml'].dom.documentElement,
    '<Default Extension="png" ContentType="image/png"/>')

# 插入影像
node = doc["word/document.xml"].get_node(tag="w:p", line_number=100)
doc["word/document.xml"].insert_after(node, f'''<w:p>
  <w:r>
    <w:drawing>
      <wp:inline distT="0" distB="0" distL="0" distR="0">
        <wp:extent cx="{width_emus}" cy="{height_emus}"/>
        <wp:docPr id="1" name="圖片 1"/>
        <a:graphic xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main">
          <a:graphicData uri="http://schemas.openxmlformats.org/drawingml/2006/picture">
            <pic:pic xmlns:pic="http://schemas.openxmlformats.org/drawingml/2006/picture">
              <pic:nvPicPr><pic:cNvPr id="1" name="image1.png"/><pic:cNvPicPr/></pic:nvPicPr>
              <pic:blipFill><a:blip r:embed="{next_rid}"/><a:stretch><a:fillRect/></a:stretch></pic:blipFill>
              <pic:spPr><a:xfrm><a:ext cx="{width_emus}" cy="{height_emus}"/></a:xfrm><a:prstGeom prst="rect"><a:avLst/></a:prstGeom></pic:spPr>
            </pic:pic>
          </a:graphicData>
        </a:graphic>
      </wp:inline>
    </w:drawing>
  </w:r>
</w:p>''')
```

### 取得節點

```python
# 按文字內容
node = doc["word/document.xml"].get_node(tag="w:p", contains="specific text")

# 按行範圍
para = doc["word/document.xml"].get_node(tag="w:p", line_number=range(100, 150))

# 按屬性
node = doc["word/document.xml"].get_node(tag="w:del", attrs={"w:id": "1"})

# 按確切行號（必須是標籤開始的行號）
para = doc["word/document.xml"].get_node(tag="w:p", line_number=42)

# 合併篩選器
node = doc["word/document.xml"].get_node(tag="w:r", line_number=range(40, 60), contains="text")

# 當文字出現多次時去歧義 - 新增行號範圍
node = doc["word/document.xml"].get_node(tag="w:r", contains="Section", line_number=range(2400, 2500))
```

### 保存

```python
# 透過自動驗證進行保存（複製回原始目錄）
doc.save()  # 預設驗證，如果驗證失敗會引發錯誤

# 保存到不同位置
doc.save('modified-unpacked')

# 跳過驗證（僅供偵錯之用 - 在生產環境中需要此項表示有 XML 問題）
doc.save(validate=False)
```

### 直接 DOM 操作

針對庫不涵蓋的複雜情況：

```python
# 存取任何 XML 檔案
editor = doc["word/document.xml"]
editor = doc["word/comments.xml"]

# 直接 DOM 存取 (defusedxml.minidom.Document)
node = doc["word/document.xml"].get_node(tag="w:p", line_number=5)
parent = node.parentNode
parent.removeChild(node)
parent.appendChild(node)  # 移至末尾

# 一般文檔操作（不含追蹤變更）
old_node = doc["word/document.xml"].get_node(tag="w:p", contains="original text")
doc["word/document.xml"].replace_node(old_node, "<w:p><w:r><w:t>replacement text</w:t></w:r></w:p>")

# 多個插入 - 使用傳回值以維持順序
node = doc["word/document.xml"].get_node(tag="w:r", line_number=100)
nodes = doc["word/document.xml"].insert_after(node, "<w:r><w:t>A</w:t></w:r>")
nodes = doc["word/document.xml"].insert_after(nodes[-1], "<w:r><w:t>B</w:t></w:r>")
nodes = doc["word/document.xml"].insert_after(nodes[-1], "<w:r><w:t>C</w:t></w:r>")
# 結果：original_node、A、B、C
```

## 追蹤變更 (修訂標示)

**針對所有追蹤變更使用上述 Document 類別。** 以下模式用於建立取代 XML 字串時的參考。

### 驗證規則
驗證器檢查在還原 Claude 變更後文檔文字是否與原始版本相符。這意味著：
- **勿修改另一個作者的 `<w:ins>` 或 `<w:del>` 標籤內的文字**
- **始終使用巢狀刪除**來移除另一個作者的插入
- **每個編輯都必須正確追蹤**，使用 `<w:ins>` 或 `<w:del>` 標籤

### 追蹤變更模式

**關鍵規則**：
1. 永遠不要修改另一個作者的追蹤變更內部的內容。始終使用巢狀刪除。
2. **XML 結構**：始終在段落層級放置 `<w:del>` 和 `<w:ins>`，包含完整的 `<w:r>` 元素。切勿巢狀嵌套在 `<w:r>` 元素內 - 這會建立破壞文檔處理的無效 XML。

**文字插入：**
```xml
<w:ins w:id="1" w:author="Claude" w:date="2025-07-30T23:05:00Z" w16du:dateUtc="2025-07-31T06:05:00Z">
  <w:r w:rsidR="00792858">
    <w:t>inserted text</w:t>
  </w:r>
</w:ins>
```

**文字刪除：**
```xml
<w:del w:id="2" w:author="Claude" w:date="2025-07-30T23:05:00Z" w16du:dateUtc="2025-07-31T06:05:00Z">
  <w:r w:rsidDel="00792858">
    <w:delText>deleted text</w:delText>
  </w:r>
</w:del>
```

**刪除另一個作者的插入（必須使用巢狀結構）：**
```xml
<!-- 在原始插入內巢狀嵌套刪除 -->
<w:ins w:author="Jane Smith" w:id="16">
  <w:del w:author="Claude" w:id="40">
    <w:r><w:delText>monthly</w:delText></w:r>
  </w:del>
</w:ins>
<w:ins w:author="Claude" w:id="41">
  <w:r><w:t>weekly</w:t></w:r>
</w:ins>
```

**還原另一個作者的刪除：**
```xml
<!-- 讓他們的刪除保持不變，在其後新增新插入 -->
<w:del w:author="Jane Smith" w:id="50">
  <w:r><w:delText>within 30 days</w:delText></w:r>
</w:del>
<w:ins w:author="Claude" w:id="51">
  <w:r><w:t>within 30 days</w:t></w:r>
</w:ins>
```