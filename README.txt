WEI STOCK - iPhone 可安裝網頁 App 原型

內容：
- index.html：App 介面與功能
- manifest.webmanifest：安裝資訊
- sw.js：基本離線快取

目前功能：
新增/編輯/刪除商品、現貨/已售出狀態、實際成交價、利潤與營運統計、搜尋、JSON 備份/還原。
資料儲存在本機瀏覽器 localStorage；請定期匯出備份。

在 iPhone 安裝：
1. 將整個資料夾部署到支援 HTTPS 的靜態網站空間（例如 GitHub Pages）。
2. 用 iPhone Safari 開啟網站。
3. 點分享 -> 加入主畫面。

注意：
這是可安裝的 PWA 原型，不是已上架 App Store 的原生 iOS App。
iOS 主畫面原生小工具需另以 SwiftUI WidgetKit 製作，並配置 App Group/共享資料，
不能由這個網頁檔案直接產生。若要真正桌面小工具，需要後續建立原生 iOS 專案並簽署安裝。
