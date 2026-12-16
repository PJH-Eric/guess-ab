# 密碼鎖 1A2B — YouTube Playables 版

從原遊戲 `public/` 額外整理出的獨立 Playables 版，放在原始專案的 `playables/` 資料夾；原網站版未被修改。

## 保留內容

- 經典模式、自由猜題（五段難度、數字／字母／寶石／圖案包／混合）、闖關 50 關、每日挑戰（五難度各一題）、統計、教學、設定、繁中／简中／English。
- 觸控、滑鼠、鍵盤輸入；筆記板、提示、碼錶、結果結算。

## 主要修改

- `index.html` 位於 ZIP 根目錄，YouTube Playables SDK script 放在 `<head>` 最前面。
- `js/playables.js` bridge（與其他 Playables 版共用）：`firstFrameReady` → `loadData` → 主畫面可互動後 `gameReady`；雲端存檔 `loadData`/`saveData` 節流合併、`onPause` 立即 flush、版本化 JSON `{version:1,data:{save:{...}}}`、解析失敗回預設值；語言由 `getLanguage()` 決定且不寫入存檔；本機 fallback 只用記憶體。
- 存檔改走 bridge：設定、闖關星數、每日挑戰、戰績統計都存雲端；不使用 `localStorage`／`sessionStorage`／IndexedDB。
- 移除線上對戰／競速／互相出題／房間／觀戰／聊天入口與相關程式（online、online-ui、lobby-chat、latency、server-outage、config），首頁只剩單機與教學。
- 移除 Google Analytics、回遊戲大廳、贊助連結、結果分享／`navigator.share`／html2canvas、SEO/canonical/OG/JSON-LD、robots/sitemap 與 cover/seo 圖片。
- 移除 Page Visibility API；SDK `onPause` 凍結碼錶與輸入（倒數中則停倒數、恢復重跑剩餘秒數）、停音樂；`onResume` 恢復。音訊尊重 `isAudioEnabled()`／`onAudioEnabledChange`。
- 所有資源相對路徑；唯一外部 script 是官方 Playables SDK（SVG namespace 除外）。

## 本機測試

```sh
python3 -m http.server 8000
```

開啟 `http://127.0.0.1:8000/`。本機模式可遊玩，進度只存在記憶體。

## 已做驗證

- 靜態掃描：無 localStorage/sessionStorage/IndexedDB、Page Visibility、分享 API、WebSocket、fetch；外部 URL 只剩官方 SDK 與 SVG namespace。
- 全部 JavaScript 通過 `node --check`。
- ytgame stub 驗證 callback 順序 `firstFrameReady → loadData → gameReady`、存檔節流合併、`onPause` flush、pause/resume 音訊狀態、`onAudioEnabledChange`、語言讀取、存檔不含語言、既有雲端存檔可載入（暱稱／星數）。
- 核心 1A2B 判定驗證：4A0B、1A2B、0A0B、重複符號案例、tierSpec/secretFor。
- 本地靜態伺服器入口與主要資源 200；ZIP `unzip -t` 通過。

## 尚未驗證／後續事項

- 尚未在 Developer Portal／官方 Test Suite 驗證，未做四平台實機測試。
- interest form、IARC、Portal metadata、縮圖正式規格待確認；本包不代表已通過 YouTube 審查。
- 國旗／地標主題圖素材權利請上架前自查。
