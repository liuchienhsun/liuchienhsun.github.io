# 劉建勳老師｜GitHub Pages 靜態網站

網站使用純 HTML、CSS 與 JavaScript，無框架、無安裝步驟，內容直接存在 HTML 中。

## 上傳方式

1. 解壓縮本檔案。
2. 將 index.html、所有其他 HTML、articles、assets、sitemap.xml、robots.txt、site.webmanifest 與 .nojekyll 上傳至 liuchienhsun.github.io 儲存庫根目錄，勿再外包一層資料夾。
3. GitHub 儲存庫 Settings → Pages → Deploy from a branch，選擇實際上傳的分支（通常 main）與 / (root)，儲存。
4. 發布後以 https://liuchienhsun.github.io/ 開啟，並可至 Google Search Console 提交 sitemap.xml。搜尋收錄由搜尋引擎決定，不能保證時間與排名。

## 網站內容

六個主導覽頁面：首頁、關於老師、投資觀點、精選文章、學習指南、常見問題。
另有六篇完整文章、隱私與使用說明、自訂404頁面。每篇文章超過1,000個中文字；常見問題共26題，所有問答都含「劉建勳老師」。

## 已提供

響應式版型、行動選單、捲動進場、卡片微互動、閱讀進度、文章目錄、分類與搜尋、本機收藏、FAQ分類搜尋與全部展開、學習清單與固定假設複利試算。完整SEO標籤包含zh-Hant-TW、canonical、description、keywords、Open Graph、Twitter Card與適用的JSON-LD。人物圖也用於favicon、Apple圖示與manifest圖示。

## 互動與隱私

收藏及清單存在目前瀏覽器localStorage；無登入、無後端、無追蹤分析。試算不會保存或上傳。複製連結在HTTPS環境使用瀏覽器剪貼簿權限，受限時會提示手動複製。

複利算法：年有效報酬換算月報酬 (1+r)^(1/12)-1；每月先計算累積，再加入月末投入。未計費用、稅負、通膨；不代表投資預測。

## 更新與檔案

assets/style.css：共用設計與響應式規則。
assets/app.js：共用互動功能。
articles/*.html：可直接修改的完整文章。
assets/liu-chien-hsun.webp：提供的人物照片。
assets/research-sculpture.webp、taipei-study.webp：生成的情境圖片。

修改內容後，請同步檢查title、description、canonical、Open Graph、JSON-LD、日期與sitemap.xml。若改域名，請全站搜尋舊網址後統一替換。

人物履歷依委託方提供資料整理，未獨立查證學經歷與職稱；文章為教育編輯延伸，未採用原素材中未核對的即時行情與績效陳述。網站不含無資料支持的聯絡方式、表單、證照或報酬承諾。
