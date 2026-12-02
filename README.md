<p align="center">
  <img src="assets/planenote-logo.png" alt="PlaneNote" width="128" />
</p>

# PlaneNote

**藏在螢幕上方的 Windows 工作筆記。文字、圖片、Markdown 與待辦，隨手記、隨時看。**

**Windows notes within reach. Capture text, images, Markdown, and tasks in a workspace that folds away at the top of your screen.**

[繁體中文](#繁體中文) · [English](#english) · [下載 / Download](https://github.com/abcjoe61115-github/PlaneNote/releases/latest) · [問題回報 / Issues](https://github.com/abcjoe61115-github/PlaneNote/issues)

## 示範影片 / Demo

25 秒實際操作：上方收合、編輯筆記、Markdown 與圖片整理。繁體中文、靜音，使用獨立示範資料。

A 25-second walkthrough of the actual app: foldaway mode, note editing, Markdown, and images. Traditional Chinese, silent, and recorded with sample data.

[![PlaneNote 操作示範 / Product demonstration](assets/demo/PlaneNote-demo-preview.gif)](https://github.com/abcjoe61115-github/PlaneNote/blob/main/assets/demo/PlaneNote-demo-zh-TW.mp4)

**[觀看 MP4 / Watch MP4](https://github.com/abcjoe61115-github/PlaneNote/blob/main/assets/demo/PlaneNote-demo-zh-TW.mp4)** · **[下載 1080p MP4 / Download 1080p MP4](https://github.com/abcjoe61115-github/PlaneNote/releases/download/v1.0.0/PlaneNote-demo-zh-TW.mp4)**

## 功能截圖 / Screenshots

點擊截圖可查看原圖。畫面均為示範資料，不包含個人筆記。

Click a screenshot to view it at full size. All screens use sample data, without personal notes.

| 筆記編輯 / Note editing | Markdown 即時預覽 / Live Markdown preview |
| --- | --- |
| [![筆記編輯 / Note editing](assets/screenshots/note-editor.png)](assets/screenshots/note-editor.png) | [![Markdown 即時預覽 / Live Markdown preview](assets/screenshots/markdown-editor.png)](assets/screenshots/markdown-editor.png) |
| **圖片整理 / Image organization** | **大圖預覽 / Image preview** |
| [![圖片整理 / Image organization](assets/screenshots/image-library.png)](assets/screenshots/image-library.png) | [![大圖預覽 / Image preview](assets/screenshots/image-preview.png)](assets/screenshots/image-preview.png) |

---

## 繁體中文

### 關於 PlaneNote

PlaneNote 是由 **XieChengZhe** 開發的 Windows 桌面便利貼與筆記工具。目前版本為 **1.0.0**，支援 Windows 10／11 x64。

適合在工作、研究或學習時記錄待辦、整理截圖、保存程式碼片段，並在需要時快速查看。可使用一般視窗，也能收合到螢幕上方；筆記資料儲存在本機，不需要雲端帳號。

本儲存庫提供產品介紹、安裝檔下載與問題追蹤。應用程式原始碼保存在私人儲存庫，未於此公開，也未以開源授權釋出。

### 主要功能

| 功能 | 說明 |
| --- | --- |
| 上方收合模式 | 收合到螢幕上方的小條，滑鼠移入展開、移出收回；位置可拖曳並保存。 |
| 前景顯示 | 可獨立設定顯示在其他視窗前方。 |
| 筆記整理 | 群組、釘選、重要度、多分頁、卡片／清單目錄與搜尋定位。 |
| 一般編輯 | 標題、粗體、斜體、清單、待辦、引用、程式碼、連結及可編輯表格。 |
| Markdown 編輯 | 語法上色、行號、搜尋、即時預覽；可調整雙欄比例，游標與預覽段落對應。 |
| 圖片整理 | 拖入圖片、裁切、重新命名、排序、編號引用與懸停預覽；大圖可縮放及平移。 |
| 匯入與匯出 | 匯入 Markdown；匯出 Markdown、Word、UTF-8 TXT，以及包含圖片的完整 JSON 資料。 |
| 提醒 | 筆記提醒與 Windows 通知；程式完全關閉時不會提醒。 |
| 外觀設定 | 五種筆記色、深淺主題、介面字體、筆記字級與側邊欄切換。 |
| 備份與還原 | 手動與保護備份、備份清單管理、回收筒，以及載入失敗時的救援介面。 |
| 資料管理 | 查看圖片／備份用量，預覽並確認清理未使用圖片與舊備份。 |
| 本機資料夾副本 | 自動將筆記、回收筒與引用圖片單向輸出到程式旁的 `library/`。 |

### 下載與安裝

1. 前往 [最新版本](https://github.com/abcjoe61115-github/PlaneNote/releases/latest)。
2. 在 **Assets** 下載 `PlaneNote.Setup.1.0.0.exe`；GitHub 自動提供的 Source code 壓縮檔僅含本產品頁文件，不含應用程式原始碼。
3. 如需核對檔案，下載同一版本的 `SHA256SUMS-1.0.0.txt`，比較 SHA-256。
4. 執行安裝程式，選擇安裝位置，完成後啟動 PlaneNote。

目前安裝檔**未使用程式碼簽章**，Windows 可能顯示「未知發行者」或 SmartScreen 提示。請先核對下載來源與檔案；SHA-256 可協助確認檔案與公布版本一致，不能取代發行者身分驗證或安全掃描。不要關閉系統防護來安裝。

PowerShell 檔案核對範例：

```powershell
Get-FileHash -LiteralPath '.\PlaneNote.Setup.1.0.0.exe' -Algorithm SHA256
```

更新前請先匯出完整 JSON 或建立備份，並完全關閉程式後再執行新版安裝程式。

### 快速開始

1. 新增便利貼，輸入標題與內容，使用群組或釘選整理工作。
2. 由編輯工具列切換一般編輯／MD 編輯；每張筆記會記住自己的模式。
3. 將圖片拖入圖片區，依需要裁切、排序或插入編號引用。
4. 從上方列或設定切換收合模式，需要時移入展開查看。
5. 在「設定 → 資料管理」查看同步位置、備份與資料用量。

### 資料與隱私

- 筆記、群組、圖片、設定與備份保存在本機使用者資料目錄，通常為 `%APPDATA%\PlaneNote`。
- 1.0.0 不提供雲端同步、分析追蹤或遙測；資料目前**未加密**。
- 程式旁 `library/` 是另一份未加密的單向副本。修改其中的檔案不會回寫程式，也不能以它取代完整備份。
- 刪除筆記不代表刪除所有歷史備份；完整 JSON 匯出可能包含私人文字與圖片。
- 提醒可能在桌面或 Windows 通知中顯示筆記標題與內容。
- 更多內容見 [中英文隱私說明](PRIVACY.md)。

### 已知限制

- 目前提供 Windows x64 版本；未提供 macOS、Linux、手機版或跨裝置同步。
- 支援基本 Markdown 與 GFM，不解析 Obsidian 擴充語法、數學公式或 Mermaid。
- 一般編輯與 MD 編輯共用 Markdown；視覺編輯後，空白或語法寫法可能正規化。
- 遠端圖片網址與相對圖片路徑可保留在原文，但不會自動下載遠端圖片或讀取外部相對路徑圖片。
- `library/` 輸出需要程式目錄可寫入；權限不足時會顯示同步失敗，主資料仍保存在使用者資料目錄，可修復權限後重試。
- 程式完全關閉時不會發送提醒。

### 問題回報與授權

請透過 [GitHub Issues](https://github.com/abcjoe61115-github/PlaneNote/issues) 提供版本、Windows 版本、重現步驟、預期結果與實際結果。畫面截圖請先遮蔽私人內容，**不要上傳自己的筆記、完整備份或使用者設定檔**。

Copyright © 2026 XieChengZhe。應用程式原始碼未以開源授權釋出；公開產品頁及安裝檔不代表授予原始碼的再利用授權。第三方元件依各自授權條款使用，見 [第三方聲明](THIRD_PARTY_NOTICES.md)。

---

## English

### About PlaneNote

PlaneNote is a Windows desktop sticky notes and note-taking application by **XieChengZhe**. The current version is **1.0.0**, targeting Windows 10/11 x64.

Keep tasks, research notes, screenshots, and code snippets close to your work. Use a regular window or fold the workspace into a small bar at the top of your screen. Notes are stored locally, with no cloud account required.

This repository hosts product documentation, installer downloads, and issue tracking. Application source code is maintained in a private repository and is not published here or released under an open-source license.

### Features

| Feature | Details |
| --- | --- |
| Top-edge foldaway mode | Hover over the top bar to expand, move away to collapse, and drag the bar to save its position. |
| Always on top | Keep the workspace above other windows with a separate setting. |
| Note organization | Groups, pinned notes, priorities, multiple tabs, card/list views, and search navigation. |
| Visual editing | Headings, bold, italic, lists, tasks, quotes, code blocks, links, and editable tables. |
| Markdown editing | Syntax highlighting, line numbers, search, live preview, resizable panes, and cursor-linked preview navigation. |
| Images | Drag and drop, crop, rename, reorder, numbered references, hover previews, and a zoomable, pannable viewer. |
| Import and export | Import Markdown; export Markdown, Word, UTF-8 TXT, and complete JSON data including images. |
| Reminders | Note reminders and Windows notifications while the application is running. |
| Appearance | Five note colors, light/dark themes, interface fonts, note font sizes, and a collapsible sidebar. |
| Backup and recovery | Manual and protective backups, backup management, a recycle bin, and recovery when loading fails. |
| Storage management | Review image/backup usage and confirm cleanup of unused images and older backups. |
| Local folder copy | One-way output of notes, recycled notes, and referenced images to `library/` next to the application. |

### Download and install

1. Open the [latest release](https://github.com/abcjoe61115-github/PlaneNote/releases/latest).
2. Under **Assets**, download `PlaneNote.Setup.1.0.0.exe`. GitHub's automatic Source code archives contain only this product repository's documentation, not application source code.
3. To verify file integrity, download `SHA256SUMS-1.0.0.txt` from the same release and compare the SHA-256 hash.
4. Run the installer, choose an installation location, and launch PlaneNote.

The installer is currently **unsigned**. Windows may show an unknown publisher or SmartScreen prompt. Verify the download source and file before proceeding. A SHA-256 match confirms consistency with the published file; it does not replace publisher identity verification or a security scan. Do not disable system protections to install the app.

PowerShell verification example:

```powershell
Get-FileHash -LiteralPath '.\PlaneNote.Setup.1.0.0.exe' -Algorithm SHA256
```

Before updating, export a complete JSON backup or create a backup, then fully close the application before running the newer installer.

### Getting started

1. Create a note, enter a title and content, and organize it with groups or pins.
2. Switch between visual and Markdown editing in the editor toolbar. Each note remembers its mode.
3. Drop images into the image pane, then crop, reorder, or insert numbered references.
4. Enable foldaway mode from the top bar or settings; hover over the bar when you need your notes.
5. Open Settings → Data Management to review the folder copy location, backups, and storage usage.

### Data and privacy

- Notes, groups, images, settings, and backups are stored in the current Windows user's local application data directory, normally `%APPDATA%\PlaneNote`.
- Version 1.0.0 has no cloud sync, analytics tracking, or telemetry. Stored data is currently **not encrypted**.
- `library/` is an additional unencrypted one-way local copy. Editing its files does not update the app, and it is not a substitute for a complete backup.
- Deleting a note does not erase all historical backups. Complete JSON exports can include private text and images.
- Reminders may display note titles and content in desktop or Windows notifications.
- See the [bilingual privacy notice](PRIVACY.md) for details.

### Known limitations

- Windows x64 only. There are no macOS, Linux, mobile, or cross-device sync versions at this time.
- Basic Markdown and GFM are supported; Obsidian extensions, math formulas, and Mermaid are not parsed.
- Visual and Markdown editing share Markdown content. Visual edits may normalize whitespace or syntax.
- Remote image URLs and relative image paths can remain in the source, but remote images and external relative-path images are not automatically fetched or read.
- The `library/` copy requires write access to the application directory. If unavailable, the app reports an output failure while preserving primary data in the user data directory. Retry after resolving permissions.
- Reminders do not run when the application is fully closed.

### Support and licensing

Report problems through [GitHub Issues](https://github.com/abcjoe61115-github/PlaneNote/issues). Include the application version, Windows version, reproduction steps, expected behavior, and actual behavior. Redact screenshots and **do not upload personal notes, full backups, or user profiles**.

Copyright © 2026 XieChengZhe. Application source code is not released under an open-source license. Publishing a product page and installers does not grant a source code reuse license. Third-party components remain subject to their respective licenses; see [third-party notices](THIRD_PARTY_NOTICES.md).
