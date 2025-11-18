---
name: web-artifacts-builder
description: 用於建立複雜多元件 claude.ai HTML 製件的工具套件，採用現代前端網頁技術（React、Tailwind CSS、shadcn/ui）。適用於需要狀態管理、路由或 shadcn/ui 元件的複雜製件 - 不適合簡單的單檔案 HTML/JSX 製件。
license: 完整條款請見 LICENSE.txt
---

# Web Artifacts Builder

若要建立強大的前端 claude.ai 製件，請遵循以下步驟：
1. 使用 `scripts/init-artifact.sh` 初始化前端儲存庫
2. 透過編輯產生的程式碼來開發您的製件
3. 使用 `scripts/bundle-artifact.sh` 將所有程式碼打包成單一 HTML 檔案
4. 將製件顯示給使用者
5. （選用）測試製件

**技術堆疊**：React 18 + TypeScript + Vite + Parcel（打包）+ Tailwind CSS + shadcn/ui

## 設計與樣式指南

非常重要：為了避免所謂的「AI 垃圾」，應避免使用過度置中的版面、紫色漸層、均勻的圓角和 Inter 字型。

## 快速開始

### 步驟 1：初始化專案

執行初始化指令稿以建立新的 React 專案：
```bash
bash scripts/init-artifact.sh <project-name>
cd <project-name>
```

這會建立一個完全設定好的專案，包含：
- ✅ React + TypeScript（透過 Vite）
- ✅ Tailwind CSS 3.4.1 搭配 shadcn/ui 佈景主題系統
- ✅ 已設定路徑別名（`@/`）
- ✅ 預先安裝 40 多個 shadcn/ui 元件
- ✅ 包含所有 Radix UI 相依套件
- ✅ 已設定 Parcel 打包（透過 .parcelrc）
- ✅ Node 18+ 相容性（自動偵測並固定 Vite 版本）

### 步驟 2：開發您的製件

若要建立製件，請編輯產生的檔案。如需指導，請參閱下方**常見開發工作**。

### 步驟 3：打包成單一 HTML 檔案

若要將 React 應用程式打包成單一 HTML 製件：
```bash
bash scripts/bundle-artifact.sh
```

這會建立 `bundle.html` - 一個獨立的製件，內含所有 JavaScript、CSS 和相依套件。此檔案可直接在 Claude 對話中作為製件分享。

**需求**：您的專案必須在根目錄中有 `index.html`。

**指令稿的功能**：
- 安裝打包相依套件（parcel、@parcel/config-default、parcel-resolver-tspaths、html-inline）
- 使用路徑別名支援建立 `.parcelrc` 設定
- 使用 Parcel 建置（無來源對應）
- 使用 html-inline 將所有資產內嵌至單一 HTML

### 步驟 4：與使用者分享製件

最後，在對話中分享打包後的 HTML 檔案，讓使用者可以將其檢視為製件。

### 步驟 5：測試/視覺化製件（選用）

注意：這是一個完全選用的步驟。只有在必要或被要求時才執行。

若要測試/視覺化製件，請使用可用的工具（包括其他技能或內建工具，如 Playwright 或 Puppeteer）。一般來說，應避免事前測試製件，因為這會增加要求與完成製件之間的延遲時間。如有必要或出現問題，請在呈現製件後進行測試。

## 參考資料

- **shadcn/ui 元件**：https://ui.shadcn.com/docs/components