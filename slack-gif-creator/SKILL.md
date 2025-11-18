---
name: slack-gif-creator
description: 用於創作針對 Slack 優化動畫 GIF 的知識和工具。提供限制條件、驗證工具和動畫概念。當使用者要求為 Slack 創作動畫 GIF 時使用，例如「為 Slack 創作 X 做 Y 的 GIF」。
license: Complete terms in LICENSE.txt
---

# Slack GIF 創作工具

提供實用工具和知識，用於創作針對 Slack 優化的動畫 GIF。

## Slack 需求

**尺寸：**
- Emoji GIF：128x128（建議）
- 訊息 GIF：480x480

**參數：**
- FPS：10-30（較低的值會產生較小的檔案）
- 色彩：48-128（色彩數越少，檔案越小）
- 時長：Emoji GIF 應保持在 3 秒以內

## 核心工作流程

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

# 1. 建立 builder
builder = GIFBuilder(width=128, height=128, fps=10)

# 2. 生成幀
for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)

    # 使用 PIL 基本功能繪製動畫
    # （圓形、多邊形、線條等）

    builder.add_frame(frame)

# 3. 儲存並優化
builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

## 繪製圖形

### 使用使用者上傳的圖片
如果使用者上傳圖片，請考慮他們想要：
- **直接使用圖片**（例如「動畫化這個」、「將其分割成多個幀」）
- **以此作為靈感**（例如「做類似這樣的東西」）

使用 PIL 載入和處理圖片：
```python
from PIL import Image

uploaded = Image.open('file.png')
# 直接使用，或僅作為色彩/風格參考
```

### 從零開始繪製
從零開始繪製圖形時，使用 PIL ImageDraw 的基本功能：

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)

# 圓形/橢圓形
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)

# 星形、三角形、任何多邊形
points = [(x1, y1), (x2, y2), (x3, y3), ...]
draw.polygon(points, fill=(r, g, b), outline=(r, g, b), width=3)

# 線條
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)

# 矩形
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

**不要使用：** Emoji 字體（在不同平台上不可靠）或假設此技能中存在預先打包的圖形。

### 讓圖形看起來美觀

圖形應該看起來精美有創意，而不是基本的。以下是方法：

**使用較粗的線條** - 對於輪廓和線條，始終設置 `width=2` 或更高。細線（width=1）看起來不流暢且不專業。

**添加視覺深度**：
- 為背景使用漸層（`create_gradient_background`）
- 堆疊多個形狀以增加複雜度（例如，一個星形內有一個較小的星形）

**讓形狀更有趣**：
- 不要只是畫一個簡單的圓形 - 添加高光、環或圖案
- 星形可以有光暈（在後面繪製較大的半透明版本）
- 結合多個形狀（星形 + 閃光、圓形 + 環）

**注意色彩**：
- 使用鮮豔、互補的色彩
- 添加對比（淺色形狀上的深色輪廓，深色形狀上的淺色輪廓）
- 考慮整體構圖

**對於複雜形狀**（心形、雪花等）：
- 使用多邊形和橢圓的組合
- 仔細計算點以確保對稱性
- 添加細節（心形可以有高光曲線，雪花有複雜的分支）

發揮創意並注重細節！好的 Slack GIF 應該看起來精美，而不是像佔位圖形。

## 可用工具

### GIFBuilder（`core.gif_builder`）
組裝幀並針對 Slack 進行優化：
```python
builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)  # 添加 PIL 圖像
builder.add_frames(frames)  # 添加幀的清單
builder.save('out.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

### 驗證工具（`core.validators`）
檢查 GIF 是否符合 Slack 需求：
```python
from core.validators import validate_gif, is_slack_ready

# 詳細驗證
passes, info = validate_gif('my.gif', is_emoji=True, verbose=True)

# 快速檢查
if is_slack_ready('my.gif'):
    print("準備好了！")
```

### 緩動函數（`core.easing`）
平滑動作而不是線性動作：
```python
from core.easing import interpolate

# 進度從 0.0 到 1.0
t = i / (num_frames - 1)

# 應用緩動
y = interpolate(start=0, end=400, t=t, easing='ease_out')

# 可用選項：linear、ease_in、ease_out、ease_in_out、
#           bounce_out、elastic_out、back_out
```

### 幀輔助工具（`core.frame_composer`）
常見需求的便利函數：
```python
from core.frame_composer import (
    create_blank_frame,         # 純色背景
    create_gradient_background,  # 垂直漸層
    draw_circle,                # 圓形輔助函數
    draw_text,                  # 簡單文字呈現
    draw_star                   # 五角星
)
```

## 動畫概念

### 搖晃/震動
透過振盪偏移物件位置：
- 使用 `math.sin()` 或 `math.cos()` 搭配幀索引
- 添加小的隨機變化以呈現自然感
- 應用於 x 和/或 y 位置

### 脈衝/心跳
有節奏地縮放物件大小：
- 使用 `math.sin(t * frequency * 2 * math.pi)` 實現平滑脈衝
- 對於心跳：兩個快速脈衝後暫停（調整正弦波）
- 縮放範圍在基礎大小的 0.8 到 1.2 倍之間

### 彈跳
物件下落並彈跳：
- 使用 `interpolate()` 搭配 `easing='bounce_out'` 實現著陸
- 使用 `easing='ease_in'` 實現下落（加速）
- 通過每幀增加 y 速度來應用重力

### 旋轉
繞中心旋轉物件：
- PIL：`image.rotate(angle, resample=Image.BICUBIC)`
- 對於搖晃：使用正弦波作為角度而不是線性

### 淡入/淡出
逐漸出現或消失：
- 建立 RGBA 圖像，調整 Alpha 通道
- 或使用 `Image.blend(image1, image2, alpha)`
- 淡入：Alpha 從 0 到 1
- 淡出：Alpha 從 1 到 0

### 滑動
將物件從螢幕外移動到位置：
- 起始位置：幀邊界外
- 結束位置：目標位置
- 使用 `interpolate()` 搭配 `easing='ease_out'` 實現平滑停止
- 對於過衝：使用 `easing='back_out'`

### 縮放
縮放和定位以實現縮放效果：
- 放大：從 0.1 縮放到 2.0，裁切中心
- 縮小：從 2.0 縮放到 1.0
- 可以添加運動模糊以增加戲劇效果（PIL 濾鏡）

### 爆炸/粒子爆裂
建立向外發散的粒子：
- 使用隨機角度和速度生成粒子
- 更新每個粒子：`x += vx`、`y += vy`
- 添加重力：`vy += gravity_constant`
- 粒子隨時間淡出（降低 Alpha）

## 優化策略

只有在要求縮小檔案大小時，才實施以下幾種方法之一：

1. **減少幀數** - 降低 FPS（10 而不是 20）或縮短時長
2. **減少色彩** - `num_colors=48` 而不是 128
3. **較小的尺寸** - 128x128 而不是 480x480
4. **移除重複** - 在 save() 中使用 `remove_duplicates=True`
5. **Emoji 模式** - `optimize_for_emoji=True` 自動優化

```python
# Emoji 的最大優化
builder.save(
    'emoji.gif',
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True
)
```

## 設計理念

此技能提供：
- **知識**：Slack 的需求和動畫概念
- **工具**：GIFBuilder、驗證工具、緩動函數
- **靈活性**：使用 PIL 基本功能建立動畫邏輯

它不提供：
- 僵化的動畫範本或預製函數
- Emoji 字體呈現（在不同平台上不可靠）
- 內置在技能中的預先打包圖形庫

**關於使用者上傳的說明**：此技能不包括預先構建的圖形，但如果使用者上傳圖片，請使用 PIL 載入並處理它 - 根據他們的請求進行解釋，以判斷他們是否希望直接使用或僅作為靈感參考。

發揮創意！結合概念（彈跳 + 旋轉、脈衝 + 滑動等）並使用 PIL 的全部功能。

## 相依性

```bash
pip install pillow imageio numpy
```
