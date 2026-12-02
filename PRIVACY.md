# 隱私與本機資料

PlaneNote 1.0.0 不提供雲端同步、分析追蹤或遙測。便利貼文字、群組、圖片、設定及備份儲存在目前 Windows 使用者的本機應用程式資料目錄。資料未加密；同一使用者帳戶下可存取該目錄的程式可能讀到內容。

程式會另外將便利貼、回收筒及引用圖片單向同步至程式旁的 `library/` 資料夾。這是另一份未加密的本機副本；放在共用或雲端同步目錄時，該目錄的權限與同步服務也會影響誰能讀取內容。直接修改這份副本不會匯入程式。舊位置的副本不會自動刪除。

Markdown 與貼上內容中的遠端圖片網址會保留於筆記原文，但不會自動載入。開啟、編輯、預覽與匯出筆記不會為了取得這些圖片連線到外部主機；本機匯入的圖片與內嵌圖片仍可顯示。

程式處理外部連結時，只有在使用者明確操作開啟 HTTP／HTTPS 連結後，才交給系統瀏覽器。瀏覽器及目的網站依其自身政策處理資料。提醒可顯示便利貼標題與內容於桌面／Windows 通知。

備份與圖片資源可能保留已刪除便利貼的內容，以支援還原及復原。刪除便利貼不等於抹除所有歷史備份；可在設定中管理備份。匯出 JSON 包含便利貼與圖片，請自行選擇保存與分享對象。

顯示程序異常停止時，程式會在本機 diagnostics.log 記錄時間、事件、原因與結束碼，不記錄便利貼標題或內容，也不自動上傳。

若需人工支援，可先提供不含私人內容的錯誤描述及版本；完整設定檔、匯出 JSON 與備份可能包含私人資料。

---

# Privacy and local data

PlaneNote 1.0.0 does not provide cloud sync, analytics tracking, or telemetry. Notes, groups, images, settings, and backups are stored in the current Windows user's local application data directory. Data is not encrypted; programs with access to that directory under the same user account may read it.

The app also writes a one-way copy of notes, recycled notes, and referenced images to the library/ folder next to the application. This is another unencrypted copy. Placing it in a shared or cloud-synced folder exposes it to that folder's permissions and sync service. Editing this copy does not update the app. Copies at older locations are not automatically deleted.

Remote image URLs in Markdown and pasted content are preserved but not automatically loaded. Opening, editing, previewing, and exporting notes does not contact external hosts to fetch those images. Imported local images and embedded images can still be displayed.

HTTP/HTTPS links are sent to the system browser only after an explicit user action. The browser and destination site apply their own data policies. Reminders can expose note titles and content in desktop or Windows notifications.

Backups and image assets may preserve deleted note content to support recovery and undo. Deleting a note does not erase all historical backups; manage backups in settings. JSON exports include notes and images, so choose storage and sharing destinations carefully.

If the renderer stops unexpectedly, the app records the time, event, reason, and exit code in a local diagnostics.log. It does not record note titles or bodies in that log or automatically upload it.

For support, start with a redacted error description and application version. Full user profiles, JSON exports, and backups may contain private information.
