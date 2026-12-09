# Marco Pokédex · 馬高寶可夢圖鑑

![Marco Pokédex icon](marco-icon-192.png)

以單一 HTML 打造的擬真「寶可夢圖鑑機」網頁 App，支援 iPhone Duo 雙螢幕（7.6 吋雙欄）與 5.4 吋封面螢幕自適應版面；收錄全國圖鑑 1,025 隻寶可夢與 326 種形態。

**目前版本：v0.1.3**

## 功能

- **全國圖鑑**：1,025 隻寶可夢、326 種形態，搜尋 / 世代 / 屬性 / 蛋群 / 捕獲狀態篩選與排序
- **詳情頁**：種族值六角雷達圖、進化鏈（含進化等級）、特性、弱點與抗性、代表招式（可點開招式說明）、繁體中文圖鑑文字
- **Voice Dex 語音播報**：進入寶可夢詳情時自動播放「叫聲 + 名稱 + 屬性 + 圖鑑文字」，按「語音播報」可重播；朗讀使用瀏覽器內建粵語語音（zh-HK，例如 macOS 的 Sinji），若系統未安裝粵語語音則自動改用中文語音（Web Speech API）
- **AR 相機辨識**：以本機視覺特徵索引比對圖鑑庫（從右下浮動選單 →「AR 掃描」進入）
- **快速瀏覽**：點選左欄寶可夢即時更新右欄詳情，並自動跳回詳情頂部
- **我的隊伍 / 捕獲追蹤 / 招式庫 / 招式學習器 TM**
- **種族值比較器 / 能力值（IV・EV）計算器**
- **右上角刷新鍵**：第一次按進入全屏並刷新圖鑑資料，再按一次退出全屏並刷新
- **版本號**：顯示於右上角（手機詳情頁會自動隱藏避免擠壓版面）與設定頁

## 使用方式

直接用瀏覽器開啟 `index.html` 即可（需要連線載入 PokéAPI 資料與 Tailwind CDN；無網路時會使用內建精選離線資料）。

線上版本：<https://m4rcode01.github.io/Marco-Pokedex/>

## 版本紀錄

| 版本 | 內容 |
| --- | --- |
| v0.1.3 | 語音播報自動播放（叫聲＋名稱＋屬性＋圖鑑文字）、右上刷新鍵全屏切換＋刷新、版本號顯示、favicon |
| v0.1.2 | 既有版本 |
| v0.1.1 | 既有版本 |
| v0.1.0 | 初版 |

## 技術

- 單檔 HTML / CSS / JavaScript（無建置流程）
- Tailwind CSS（CDN）
- [PokéAPI](https://pokeapi.co/)（GraphQL v1beta2 / REST）
- Web Speech API（語音合成）、Fullscreen API、MediaDevices（AR 相機）

## 檔案

- `index.html` — 主要應用程式
- `marco-icon-32.png` / `marco-icon-180.png` / `marco-icon-192.png` — favicon 與主畫面圖示
- `marco icon.png` — 原始高解析度圖示（2048×2048）

## 聲明

寶可夢（Pokémon）與所有相關名稱、圖像、叫聲之版權屬於任天堂 / The Pokémon Company / GAME FREAK。本專案為個人學習與非商業用途之粉絲作品。
