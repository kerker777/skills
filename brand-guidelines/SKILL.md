---
name: brand-guidelines
description: 將 Anthropic 官方品牌色彩和排版套用至任何可受益於 Anthropic 視覺風格的成果物。當適用品牌色彩、風格指南、視覺格式或企業設計標準時使用。
license: Complete terms in LICENSE.txt
---

# Anthropic 品牌風格設定

## 概述

使用此技能來存取 Anthropic 官方品牌識別和風格資源。

**關鍵字**：品牌、企業識別、視覺識別、後期處理、風格設定、品牌色彩、排版、Anthropic 品牌、視覺格式、視覺設計

## 品牌指南

### 色彩

**主要色彩**：

- Dark: `#141413` - 主要文字和深色背景
- Light: `#faf9f5` - 淺色背景和淺色文字
- Mid Gray: `#b0aea5` - 次要元素
- Light Gray: `#e8e6dc` - 細微背景

**強調色**：

- Orange: `#d97757` - 主要強調色
- Blue: `#6a9bcc` - 次要強調色
- Green: `#788c5d` - 第三強調色

### 排版

- **標題**：Poppins（備用 Arial）
- **內文**：Lora（備用 Georgia）
- **注意**：為獲得最佳效果，應在您的環境中預先安裝字型

## 功能特性

### 智慧字型套用

- 將 Poppins 字型套用至標題（24pt 以上）
- 將 Lora 字型套用至內文
- 無法使用自訂字型時自動返回使用 Arial/Georgia
- 在所有系統中保持可讀性

### 文字風格設定

- 標題（24pt 以上）：Poppins 字型
- 內文：Lora 字型
- 根據背景進行智慧色彩選擇
- 保持文字階層結構和格式

### 圖形和強調色

- 非文字圖形使用強調色
- 循環使用橙色、藍色和綠色強調色
- 維持視覺趣味的同時保持品牌統一

## 技術細節

### 字型管理

- 可用時使用系統安裝的 Poppins 和 Lora 字型
- 自動返回使用 Arial（標題）和 Georgia（內文）
- 無需安裝字型 - 適用於現有系統字型
- 為獲得最佳效果，請在環境中預先安裝 Poppins 和 Lora 字型

### 色彩套用

- 使用 RGB 色彩值以實現精確的品牌匹配
- 透過 python-pptx 的 RGBColor 類別套用
- 在不同系統中維持色彩保真度
