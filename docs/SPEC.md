# Office Motto Web 開發規格

狀態：草案｜範圍：首版 HTML 與視窗功能驗證

## 1. 目標與交付

將 ESP32 Office Motto 改為可在瀏覽器獨立運作的辦公室標語顯示器。交付可直接雙擊開啟的單一 `index.html`，同一份檔案也能放在 HTTPS 靜態站台。HTML、CSS、JavaScript 與預設資料需隨檔提供，執行時無須安裝、建置、後端、CDN、登入或 ESP32。下載的 HTML 在斷網時仍能顯示、編輯與匯入／匯出。以近期桌面 Chrome、Edge、Firefox、Safari 為核心驗收目標，另驗證 Android Chrome 和 iOS Safari 的觸控操作；進階視窗能力以實際環境判定。

## 2. 功能需求

| 項目 | 首版行為 |
| --- | --- |
| 顯示 | 直接顯示第一組啟用標語。採原版白底、藍色 `#063F98`、紅色 `#810D24` 與粗體，中文、英文及常用標點可混排。320:170 為參考比例。各行水平置中，整組垂直置中，依可用寬高調整字級，保留手動分行，避免裁切和自動換行。 |
| 小首行 | 每組提供小首行開關。多行時首行約為其他行的 40%；單行時以原版 320×170 畫布的 50 px 字級為等比例上限。預覽與正式顯示共用排版。 |
| 切換與輪播 | 上一組、下一組、指定啟用標語、開始／暫停輪播。依排序循環並跳過停用組；只有一組時維持原頁。預設開啟、每 5 秒切換；可設 1–3600 秒。手動切換後重新計時，停止時保留目前頁面。瀏覽器暫停計時後恢復時，至多補切一次。 |
| 標語管理 | 首次使用載入原版 25 組預設標語。支援新增、編輯、刪除、排序、啟停、指定顯示與預覽。最多 50 組，至少一組啟用；每組 1–3 行，每行可選紅或藍。編輯及預覽不影響當前播放；儲存後若目前標語已刪除或停用，顯示第一組啟用標語。 |
| 操作 | 繁體中文介面，提供可鍵盤操作的按鈕及觸控操作。左右方向鍵切換，空白鍵播放／暫停，編輯欄位內保留原生按鍵行為。說明頁開啟時暫停輪播，關閉後依播放設定重新計時。純顯示模式的操作及退出方式見第 3 節。 |
| 裝置功能對應 | 實體按鍵改為畫面控制與快捷鍵；旋轉 180° 與亮度控制延後評估。亮度若移植，僅調整頁面視覺。AP／STA、設備密碼、GPIO、設備重啟及開機動畫不納入首版。 |
| 標語圖片 | 將開啟生成視窗時顯示的標語匯出為白底 PNG，保留文字配色、分行和小首行。可指定寬度或高度，另一邊依 320:170 比例四捨五入至整數像素。任一邊最多 4096 像素。 |
| 備份與重設 | 可匯入原 ESP32 v1 設定檔及 Web 匯出檔。匯入先驗證並顯示替換摘要，確認後整份套用。可匯出 UTF-8 JSON 並在確認後恢復 Web 預設值。 |

來源：[原專案 README](https://github.com/chiakai/esp32-office_motto/blob/main/README.md)、[原專案 SRS](https://github.com/chiakai/esp32-office_motto/blob/main/docs/SRS.md)、[預設資料](https://github.com/chiakai/esp32-office_motto/blob/main/docs/sample.json)。

## 3. 視窗能力評估

「置頂」指切換到其他桌面應用程式時，標語小窗仍可見。「完全無邊框」指小窗沒有作業系統或瀏覽器的標題列及視窗控制。

| 方案 | 置頂 | 無邊框 | 使用者調整大小 |
| --- | --- | --- | --- |
| 一般分頁／純顯示模式 | 網頁無法要求作業系統置頂 | 可移除頁內介面及邊框，保留瀏覽器外框 | 桌面可拖曳瀏覽器視窗，內容隨可用空間縮放 |
| Fullscreen API | 全螢幕顯示，無桌面小窗置頂 | 可全螢幕顯示標語 | 佔用螢幕，退出後才能調整成小窗 |
| Document Picture-in-Picture | 支援的桌面 Chrome、Edge 列入驗證；由瀏覽器提供置頂 | 無一般網址列，外框與系統按鈕由瀏覽器控制 | 瀏覽器允許時可拖曳，初始尺寸可請求，實際尺寸及限制由瀏覽器決定 |
| `window.open()` | 無置頂能力 | 可請求精簡介面，可能仍顯示網址列或以分頁開啟 | 可請求初始寬高；能否開成可拖曳的小窗由瀏覽器決定 |
| PWA standalone | 無通用置頂能力 | 安裝後可隱藏一般網址列，仍有系統／瀏覽器控制 | 桌面通常可手動調整，取決於平台 |

### 首版置頂小窗

- 頁面載入時以執行環境偵測能力。當安全情境中的 `window.documentPictureInPicture.requestWindow` 可呼叫時，顯示「置頂小窗」按鈕。HTTPS、localhost 與直接開啟的 HTML 使用相同判斷。由使用者點擊或鍵盤啟動按鈕時直接請求開窗。
- API 不可用時隱藏置頂入口，保留純顯示模式及支援時的全螢幕。開窗遭拒或失敗時，在主頁顯示提示，保留當前播放並允許重試。
- 主頁與小窗共用播放狀態、計時器及排版。關閉小窗後主頁繼續播放，離開主頁時小窗隨之關閉。

### 純顯示模式

- 置頂小窗預設只顯示標語。一般分頁也可切換至純顯示模式。隱藏頁面自有的控制列、資訊列、播放狀態和管理面板，收起後不占空間。
- 提供「顯示控制」與「隱藏控制」。隱藏時，滑鼠移到顯示區、按 Tab 聚焦或點一下標語區可叫出暫時操作入口。使用者可透過該入口恢復控制列，或在主頁退出純顯示模式。小窗可透過瀏覽器提供的關閉按鈕退出。
- 瀏覽器或作業系統繪製的外框及按鈕依平台保留。獨立 popup 與 PWA 安裝不列入首版。若必須同時提供系統置頂、完全無邊框與可縮放，另評估需要安裝的桌面封裝。

來源：[Chrome Document PiP](https://developer.chrome.com/docs/web-platform/document-picture-in-picture)、[MDN Document PiP](https://developer.mozilla.org/en-US/docs/Web/API/Document_Picture-in-Picture_API)、[MDN Fullscreen](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API)、[MDN Window.open](https://developer.mozilla.org/en-US/docs/Web/API/Window/open)、[MDN PWA standalone](https://developer.mozilla.org/en-US/docs/Progressive_web_apps/How_to/Create_a_standalone_app)。

## 4. 資料與實作

- 以 `{format:"office-motto-web", schemaVersion:1, slideshow:{enabled,intervalSeconds}, pages:[{id,enabled,smallFirstLine,lines:[{text,color}]}]}` 為 Web 備份結構。ID 為不重複的正整數。每行為非空且無換行的文字，上限 256 UTF-8 bytes；JSON 上限 64 KiB。內容以純文字渲染。
- ESP32 v1 匯入映射 `slideshow` 與 `pages`，檢查 `lineCount` 與實際行數一致。忽略裝置名稱、網路、亮度、方向與憑證欄位。Web 匯出使用 Web 格式。無效版本、格式或欄位須提示位置及原因，保留當前資料。
- 同一來源以 `localStorage` 儲存整份版本化設定；目前播放頁及計時器留在記憶體。儲存無法使用時維持當次操作並顯示可匯出備份的提示。本機 `file://` 儲存依瀏覽器而異，備份可用於搬移檔案或跨裝置還原。
- 以 HTML/CSS/JavaScript 實作，採本機系統字型與繁中粗體後備字型。以實際可用尺寸重新排版並維持內容可讀。沿用原專案素材前確認授權與必要標示。

來源：[MDN localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)、[原專案授權與第三方聲明](https://github.com/chiakai/esp32-office_motto#文件與授權)。

## 5. 開發與驗收

1. **核心播放與排版**。用 `file://` 斷網開啟，確認第一組可立即顯示且 25 組可輪播。驗證循環、暫停、手動切換重新計時，以及 320×170、窄直式、桌面大尺寸的雙語與三行排版。以鍵盤及觸控驗證純顯示模式的退出操作。
2. **標語管理與備份**。驗證編輯、預覽、排序、刪除及啟停，覆蓋 50 組上限與只剩一組啟用的情況。匯入原版 `docs/sample.json`，確認順序、行文、顏色、啟停及輪播設定。Web 匯出後重新匯入應還原同樣的設定。畸形 JSON、重複 ID、無啟用組、超過上限及儲存失敗須有明確提示。
3. **跨瀏覽器與進階視窗**。在前述桌面與行動目標驗證核心功能。在桌面 Chrome、Edge 分別記錄 HTTPS／localhost 和本機檔案的 PiP 結果。成功開窗後切換至另一個桌面應用程式，驗證置頂、拖曳縮放、瀏覽器保留的外框與按鈕、輪播一致，以及關閉小窗和主頁的行為。驗證 API 可用時顯示置頂入口，API 不可用時隱藏入口，請求遭拒時顯示提示且保持播放。確認小窗開啟後預設只顯示標語，隱藏控制列及資訊列後沒有留白，並可用滑鼠、鍵盤或觸控恢復操作。記錄實測的瀏覽器與作業系統版本。

