# 技能

技能是 Claude 動態加載的指令、指令稿和資源資料夾，可提升在特定任務上的執行效能。技能教導 Claude 如何以可重複的方式完成特定任務，無論是根據貴公司的品牌指南建立文件、使用您組織的特定工作流程分析資料，或是自動化個人任務。

如需更多資訊，請參考以下內容：
- [什麼是技能？](https://support.claude.com/en/articles/12512176-what-are-skills)
- [在 Claude 中使用技能](https://support.claude.com/en/articles/12512180-using-skills-in-claude)
- [如何建立自訂技能](https://support.claude.com/en/articles/12512198-creating-custom-skills)
- [為真實世界配備智能體技能](https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)

# 關於本版本庫

本版本庫包含展示 Claude 技能系統可能性的範例技能。這些範例涵蓋從創意應用（藝術、音樂、設計）到技術任務（Web 應用測試、MCP 伺服器生成）再到企業工作流程（通訊、品牌等）的各個領域。

每個技能都獨立包含在自己的目錄中，包含一個 `SKILL.md` 檔案，其中包含 Claude 使用的指令和中繼資料。瀏覽這些範例可以為您自己的技能獲得靈感，或了解不同的模式和方法。

本版本庫中的範例技能採開源授權（Apache 2.0）。我們也在 [`document-skills/`](./document-skills/) 資料夾中包含了支援 [Claude 文件功能](https://www.anthropic.com/news/create-files)的文件建立和編輯技能。這些是原始碼可用的，而非開源，但我們希望與開發人員分享這些內容，作為在生產 AI 應用中主動使用的更複雜技能的參考。

**注意：** 這些是供靈感和學習用的參考範例。它們展示的是通用功能，而非組織特定的工作流程或敏感內容。

## 免責聲明

**這些技能僅供示範和教育之用。** 雖然其中某些功能可能在 Claude 中提供，但您從 Claude 收到的實現和行為可能與這些範例中所示的不同。這些範例旨在說明模式和可能性。在依賴技能執行關鍵任務前，請務必在您自己的環境中進行徹底測試。

# 範例技能

本版本庫包含展示不同功能的多樣化範例技能集合：

## 創意與設計
- **algorithmic-art** - 使用 p5.js 建立生成藝術作品，包含種子隨機性、流場和粒子系統
- **canvas-design** - 使用設計理念在 .png 和 .pdf 格式中設計精美的視覺藝術
- **slack-gif-creator** - 建立針對 Slack 尺寸限制最佳化的動畫 GIF

## 開發與技術
- **artifacts-builder** - 使用 React、Tailwind CSS 和 shadcn/ui 組件建置複雜的 claude.ai HTML 製件
- **mcp-server** - 建立高品質 MCP 伺服器以整合外部 API 和服務的指南
- **webapp-testing** - 使用 Playwright 測試本機 Web 應用以進行 UI 驗證和除錯

## 企業與通訊
- **brand-guidelines** - 將 Anthropic 的官方品牌色彩和字體套用到製件
- **internal-comms** - 撰寫內部通訊，例如狀態報告、電子報和常見問題集
- **theme-factory** - 使用 10 個預設的專業佈景主題樣式化製件，或即時產生自訂佈景主題

## 中繼技能
- **skill-creator** - 建立有效技能以擴展 Claude 功能的指南
- **template-skill** - 用作新技能起點的基本範本

# 文件技能

`document-skills/` 子目錄包含 Anthropic 為協助 Claude 建立各種文件檔案格式而開發的技能。這些技能展示了處理複雜檔案格式和二進制資料的進階模式：

- **docx** - 建立、編輯和分析 Word 文件，支援追蹤變更、註解、格式保留和文字擷取
- **pdf** - 全面的 PDF 操作工具套件，用於擷取文字和表格、建立新 PDF、合併/分割文件和處理表單
- **pptx** - 建立、編輯和分析 PowerPoint 簡報，支援版面配置、範本、圖表和自動化投影片生成
- **xlsx** - 建立、編輯和分析 Excel 試算表，支援公式、格式設定、資料分析和視覺化

**重要免責聲明：** 這些文件技能是特定時間點的快照，不會主動維護或更新。這些技能的版本隨附於 Claude 中。它們主要作為參考範例，用以說明 Anthropic 如何開發更複雜的技能，以處理二進制檔案格式和文件結構。

# 在 Claude Code、Claude.ai 和 API 中試用

## Claude Code
您可以在 Claude Code 中執行以下命令，將此版本庫註冊為 Claude Code 外掛程式市集：
```
/plugin marketplace add anthropics/skills
```

接著，要安裝特定的技能集合：
1. 選擇 `Browse and install plugins`
2. 選擇 `anthropic-agent-skills`
3. 選擇 `document-skills` 或 `example-skills`
4. 選擇 `Install now`

或者，直接透過以下方式安裝其中任一個外掛程式：
```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

安裝外掛程式後，您可以直接提及該技能即可使用。例如，如果您從市集安裝 `document-skills` 外掛程式，可以要求 Claude Code 執行此類操作：「使用 PDF 技能從 path/to/some-file.pdf 擷取表單欄位」

## Claude.ai

這些範例技能在 Claude.ai 付費方案中已全部可用。

要使用此版本庫中的任何技能或上傳自訂技能，請遵循 [在 Claude 中使用技能](https://support.claude.com/en/articles/12512180-using-skills-in-claude#h_a4222fa77b)中的指示。

## Claude API

您可以透過 Claude API 使用 Anthropic 的預先建置技能和上傳自訂技能。如需更多資訊，請參閱 [技能 API 快速入門](https://docs.claude.com/en/api/skills-guide#creating-a-skill)。

# 建立基本技能

技能建立方式很簡單，只需建立一個包含 YAML 前置資料和指令的 `SKILL.md` 檔案的資料夾。您可以使用本版本庫中的 **template-skill** 作為起點：

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

前置資料只需要兩個欄位：
- `name` - 技能的唯一識別碼（小寫，空格用連字號表示）
- `description` - 技能的功能及使用時機的完整說明

下方的 Markdown 內容包含 Claude 將遵循的指令、範例和指導方針。如需更多詳細資訊，請參閱[如何建立自訂技能](https://support.claude.com/en/articles/12512198-creating-custom-skills)。

# 夥伴技能

技能是教導 Claude 更好地使用特定軟體的絕佳方式。當我們看到來自夥伴的優秀範例技能時，可能會在此突顯其中一些：

- **Notion** - [Claude 的 Notion 技能](https://www.notion.so/notiondevs/Notion-Skills-for-Claude-28da4445d27180c7af1df7d8615723d0)