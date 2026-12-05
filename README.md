# 湯旅手帖・溫泉瀑布單車

**中文／English 雙語**。用**公共交通**排台灣小旅行的網頁小工具：泡溫泉、看瀑布、輕鬆騎腳踏車。手機和電腦都能用，也可以加到手機主畫面當 App。

**線上使用：https://biancaliu.github.io/Taiwan-easy-travel/**

## English

A bilingual (Chinese / English) web app for planning easy trips around Taiwan **by public transport**: hot springs, waterfalls and relaxed bike rides. Tap **English** at the top right to switch languages. Every spot also has a short local history you can read or listen to. It works on phones and computers, can be installed to your home screen, and keeps your trips only in your own browser (use Export / Import to move them between devices). Timetables are estimates; always check the latest schedules before you go.

## 可以做什麼

- **三種玩法切換**：泡溫泉（14 處）、看瀑布（5 處）、輕鬆騎腳踏車（7 條車站旁就能租車的平緩路線）
- **建議行程**：點一下就變成你的行程，再自己調整；在景點卡片按右鍵（手機長按）可以挑更多建議
- **從台北出發的時刻表**：幾點、在哪裡、搭哪一班車、坐多久，固定班次（像太平山專車 08:00）會自動往前推出發時間
- **大行程／詳細行程**兩種檢視，每段交通都有 Google 地圖大眾運輸路線連結
- **出發地可選**：台北、桃園、新竹、台中、嘉義、台南、高雄、宜蘭、花蓮、台東
- **季節表**：每個景點哪幾個月最適合
- **天氣預報**：填上出發日期，出發前一週內會顯示當地天氣
- **建議攜帶清單**：依地點、季節、天氣自動列出，可以打勾
- **注意事項**：每個景點的交通與安全提醒
- **歷史簡介與動人故事**：每個景點都有一段歷史簡介和一篇以人物、事件為主的故事，可以看文字，也可以按播放用語音聽（中文、英文都有）
- **多個行程**：每個行程有自己的名稱與日期，可拖拉排序、想去順序、去過打勾
- **匯出／匯入**：把行程帶到另一台裝置
- **中英文切換**：右上角按 English／中文

## 加到手機主畫面

- **iPhone（Safari）**：打開網址 → 分享按鈕 → 加入主畫面
- **Android（Chrome）**：打開網址 → 右上角選單 → 安裝應用程式／加到主畫面

## 資料與隱私

- 你的行程、打勾、想去順序都只存在**你自己的瀏覽器**裡，不會上傳。換裝置請用「匯出全部行程」→「匯入行程」。
- 景點消息與天氣（`data/weather.json`、`data/meta.json`）每週更新一次。
- 時刻與車程是依班次推算的**建議**，班次、票價、園區開放狀況常會變動，出發前請再到台鐵、高鐵、各客運與風景區官網確認。

## 自己架一份

整個網站就是靜態檔案，fork 之後在 Settings → Pages 選 `main` 分支的根目錄即可。

```
index.html            主程式（單一檔案）
manifest.webmanifest  手機安裝設定
sw.js                 離線快取
data/weather.json     天氣預報
data/meta.json        資料更新時間
icons/                App 圖示
```

## 授權

MIT License。溫泉名單參考風傳媒〈網路聲量十大溫泉〉，其餘景點與交通資訊整理自各地觀光單位與新聞報導。
