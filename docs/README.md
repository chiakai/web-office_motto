# Office Motto Web

雙擊根目錄的 [index.html](../index.html) 即可離線顯示、編輯及輪播標語。也可以直接將該檔放到 HTTPS 靜態網站。

有提供 Document Picture-in-Picture 的瀏覽器會顯示「置頂小窗」。小窗預設只顯示標語，移動滑鼠、按 Tab 或點一下標語即可叫出操作入口。

## 下載標語圖片

在主畫面按「生成圖片」，指定寬度或高度（像素），另一邊會依 320:170 比例自動換算。按「生成並下載 PNG」即可下載目前標語。

## 畫面截圖

### 主畫面與標語管理

![Web 版主畫面，顯示標語、輪播控制與管理清單](screenshots/overview-with-png-export.png)

### 編輯與即時預覽

![編輯標語視窗，顯示即時預覽、各行文字與顏色設定](screenshots/editor-with-png-export.png)

### 生成與下載 PNG

![生成標語圖片視窗，指定寬度 1280 px 後自動換算為 1280 × 680 px，可下載 PNG](screenshots/image-export.png)

### 純顯示模式

以下兩組是內建標語。點選圖片可查看原尺寸。

| 意見接受，態度照舊 | 十隻橘貓九隻胖，另一隻特別胖 |
| --- | --- |
| [![Don't Advise Me，意見接受，態度照舊](screenshots/motto-01.png)](screenshots/motto-01.png) | [![Fat Cat，十隻橘貓九隻胖，另一隻特別胖](screenshots/motto-20.png)](screenshots/motto-20.png) |

## 檔案

網站的樣式、程式與預設標語皆包含在 HTML 內。可直接編輯 HTML，儲存後重新開啟即可查看修改。

功能與驗收範圍請見 [開發規格](SPEC.md)。

## 來源與授權

預設標語源自 [chiakai/esp32-office_motto](https://github.com/chiakai/esp32-office_motto/blob/main/docs/sample.json)。專案依 [GPL-3.0-only](../LICENSE) 提供。

## 開發協作聲明

作者規劃 Web 版的使用情境與功能需求，包括單一 HTML 離線執行、置頂小窗及可收起控制列的純顯示模式。OpenAI Codex 協助撰寫規格、實作標語播放及管理介面、驗證瀏覽器行為，並整理文件與截圖。

已在 Windows 的 Chrome 與 Edge 無頭模式驗證播放、編輯、匯入及小窗開關。跨桌面應用程式置頂、手動拖曳縮放，以及 Firefox、Safari 和行動瀏覽器仍待實測。驗收項目見 [開發規格](SPEC.md#5-開發與驗收)。
