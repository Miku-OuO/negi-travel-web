# 🧅 蔥蔥旅行 Negi Travel

用手機就能用的日本旅遊行程規劃網頁。選好城市、天數和旅伴類型，就會從地圖抓真實景點和餐廳，自動排出每天的行程，也可以讓 AI 幫你挑選、寫推薦語。

A mobile-first trip planner for Japan. Pick cities, days and who you're travelling with, and it builds a day-by-day itinerary from real OpenStreetMap places, with optional AI suggestions.

**👉 線上試用：https://miku-ouo.github.io/negi-travel-web/**

<img src="docs/screenshot.jpg" alt="蔥蔥旅行首頁" width="300">

## 功能

- **一鍵排行程**：依城市、天數、步調（悠閒／剛好／緊湊）和興趣標籤，自動排上午、午餐、下午、晚餐、晚上
- **依旅伴調整**：親子、長輩、朋友、情侶等不同族群，有不同的步行距離和景點安排
- **真實地點資料**：景點、餐廳來自 OpenStreetMap 和 Wikidata，不是 AI 憑空編出來的
- **AI 推薦（選用）**：可接 Gemini 或 Claude，從真實候選清單中挑選、排序、寫推薦語
- **行程照片**：每個行程項目旁邊顯示照片，景點用維基百科的照片，餐廳依料理種類顯示（拉麵細分約 30 種口味和各地拉麵，照片下方標示口味；看不出口味的拉麵顯示卡通圖）
- **地圖與路線**：每天的路線、交通方式、計程車費估算，可跳到 Google 地圖或 Yahoo!乗換案内
- **天氣預報**：每天顯示當天所在地方的天氣、氣溫和降雨機率（出發前 16 天內）
- **住宿與花費**：記錄住宿、每天花費、交通費，並試算周遊券划不划算
- **去過清單**：標記去過的地方
- **分享行程**：一鍵把每天的行程傳到 LINE 給旅伴
- **匯出 PDF**：把整趟行程印成漂亮的 A4 行程表
- **旅伴嚮導**：初音ミク、鏡音リン・レン、巡音ルカ、MEIKO、KAITO，或原創吉祥物「蔥蔥」陪你規劃

## 更新紀錄

| 版本 | 日期 | 內容 |
|---|---|---|
| v1.7.9 | 2026-12-11 | 修正：計數服務一時連不上時，首頁的人數不再消失（改顯示上次的數字，並自動重試） |
| v1.7.8 | 2026-12-05 | 讓 Google 等搜尋引擎找得到網站：加上網站說明、搜尋關鍵字、分享到 LINE／FB 的預覽資訊、網站地圖（sitemap.xml）；已登記 Google Search Console |
| v1.7.7 | 2026-12-05 | 首頁最下面顯示「已經有幾人用過・今天幾人」（網頁版＋App 版加總） |
| v1.7.6 | 2026-12-05 | 加上使用人數統計（網頁版、App 版分開算）：只記「有幾台裝置用過」和「每天有幾台打開」，不記任何個人資料 |
| v1.7.5 | 2026-12-05 | 修正郵遞區號打錯重打時，下面的地址不會跟著改（自己打的飯店名稱不會被蓋掉）；住宿「住幾晚」預設空白＝住到下一間住宿或最後一晚，不再固定 4 晚 |
| v1.7.4 | 2026-12-05 | 新增大家共用的「歇業清單」（data/closed.json）：清單上的店所有人排行程都會跳過，已經排進行程的會標「⚠️ 有人回報已歇業」；第一筆：住吉大社的麻幻 |
| v1.7.3 | 2026-12-05 | 餐廳不再每次都一樣：分數接近的店隨機挑，最近排過的店（手機記最近 200 間）會優先換掉；「換一間」也一樣 |
| v1.7.2 | 2026-12-05 | 修正郵遞區號查到地址卻「暫時定位不到」：日本地址改用國土地理院的地址搜尋定位（免費、最準），找不到再用其他方式，最後至少定位到區；排行程時找住宿位置也一樣 |
| v1.7.1 | 2026-12-05 | 航班依「那一天是星期幾」帶出時間（例如 AK179 週三 14:55 起飛，不是平常的 13:25）；修正回程日期在台灣時區會算成前一天；旅途中轉搭的航班也照當天日期查 |
| v1.7.0 | 2026-12-05 | 主題樂園（環球影城、迪士尼…）排一整天，園內設施（任天堂世界等）不另外排，門票顯示「門票另計」；時間改成 5 分鐘為單位；照片自動避開 Logo、地圖；新增「分享行程」可傳到 LINE；角色圖拆成獨立檔案，網頁版變快（1.48MB → 0.4MB）；網頁版可加入主畫面、沒網路也能打開 |
| v1.6.8 | 2026-12-03 | 修正披薩店等非日本料理顯示拉麵碗：新增披薩、漢堡、義大利麵、咖啡、麵包、中華、韓式、泰式、印度等料理的照片和圖示；每種料理左邊的小圖示也改成對應的（🍣🥩🍕☕…），看不出是什麼料理就用 🍽️ |
| v1.6.7 | 2026-12-03 | 看不出口味的拉麵改放原創卡通拉麵圖（標「拉麵」），不再放可能是錯口味的醬油拉麵照片 |
| v1.6.6 | 2026-12-03 | 天氣和氣溫改成每天用當天去的地方（多城市行程不再全用第一個城市）；拉麵細分約 30 種口味（豚骨、博多／久留米／熊本／鹿兒島、家系、二郎、沾麵、油拌麵、小魚乾、背脂、富山黑、喜多方等各地拉麵…），照片下方標示口味 |
| v1.6.5 | 2026-12-03 | 修正豚骨拉麵還是顯示醬油拉麵照片：維基百科「豚骨ラーメン」會轉到一般「ラーメン」頁，改用博多ラーメン等代表條目；口味照片若跟一般拉麵相同會自動換下一個 |
| v1.6.4 | 2026-12-03 | 拉麵照片依口味顯示（豚骨、醬油、味噌、鹽、家系、二郎、擔擔麵、雞白湯）；從店名認出拉麵店（らーめん、麺屋、中華そば、一蘭、無鉄砲等） |
| v1.6.3 | 2026-12-03 | 行程每一項右邊加上景點／料理照片 |
| v1.6.2 | 2026-11-30 | 四季主畫面、季節服裝角色、高畫質圖片 |

## 使用方式

不用安裝，直接打開上面的網址就能用。手機上可以「加入主畫面」，會有自己的圖示、全螢幕開啟，沒網路時也能打開看行程。

在自己電腦上執行：

```bash
git clone https://github.com/Miku-OuO/negi-travel-web.git
cd negi-travel-web
# 直接用瀏覽器打開 index.html，或啟動一個本機伺服器：
python3 -m http.server 8000
# 然後打開 http://localhost:8000
```

### 設定 AI（選用）

不設定 AI 也能排行程。想讓 AI 幫忙挑選和寫推薦語：

1. 到 [Google AI Studio](https://aistudio.google.com/apikey) 用 Google 帳號登入，建立一把 API 金鑰
2. 在 App 的「🤖 AI 設定」貼上金鑰

金鑰只存在你自己瀏覽器的 localStorage，不會上傳到其他地方。

## 技術說明

- 主程式是單一 `index.html`（純 HTML／CSS／JavaScript，不需要建置步驟），角色圖片在 `img/`，加入主畫面用的設定在 `manifest.webmanifest`、`sw.js`
- 資料都存在瀏覽器的 localStorage
- 使用的公開服務：
  - [OpenStreetMap](https://www.openstreetmap.org/)（Overpass API、Nominatim）：景點與餐廳
  - [Photon](https://photon.komoot.io/)：地點搜尋
  - [國土地理院 地址搜尋](https://msearch.gsi.go.jp/)：日本地址定位
  - [zipcloud](https://zipcloud.ibsnet.co.jp/)：郵遞區號查地址
  - [Wikidata](https://www.wikidata.org/)：景點補充資料
  - [OSRM](https://project-osrm.org/)：路線
  - [Open-Meteo](https://open-meteo.com/)：天氣
  - [Leaflet](https://leafletjs.com/)、國土地理院地圖：地圖顯示

## 使用人數統計

為了知道有多少人在用，網頁版（github.io）和 App 版會在每台裝置**第一次打開**、以及**每天第一次打開**時，向免費計數服務 [Abacus](https://abacus.jasoncameron.dev) 送出一次請求，讓計數 +1。首頁最下面會顯示總人數和今天的人數。只記次數，不記名字、帳號、行程或位置；計數服務本身會看到連線的 IP（所有網路請求都會）。

## 回報歇業的店

發現 App 排到已經關掉的店，可以[開一個 Issue](https://github.com/Miku-OuO/negi-travel-web/issues/new?title=%E6%AD%87%E6%A5%AD%E5%9B%9E%E5%A0%B1%EF%BC%9A&body=%E5%BA%97%E5%90%8D%EF%BC%9A%0A%E5%9C%B0%E9%BB%9E%EF%BC%88%E5%9F%8E%E5%B8%82%E6%88%96%E9%99%84%E8%BF%91%E7%9A%84%E8%BB%8A%E7%AB%99%EF%BC%89%EF%BC%9A%0AGoogle%20%E5%9C%B0%E5%9C%96%E7%B6%B2%E5%9D%80%EF%BC%88%E5%8F%AF%E4%BB%A5%E4%B8%8D%E5%A1%AB%EF%BC%89%EF%BC%9A)告訴我們。確認後會加進 [`data/closed.json`](data/closed.json)，所有人排行程都會自動跳過這間店。

## 參與貢獻

歡迎提 [Issue](https://github.com/Miku-OuO/negi-travel-web/issues) 回報問題或建議新功能，也歡迎送 Pull Request。

## 授權

- 程式碼以 [MIT License](LICENSE) 授權。
- 初音ミク等角色圖片與名稱屬於 © Crypton Future Media, INC.（[piapro.net](https://piapro.net)），依其[角色使用規範](https://piapro.net/intl/en_for_creators.html)以非商業方式使用，**不包含**在 MIT 授權內。
- 地圖資料 © OpenStreetMap contributors。
