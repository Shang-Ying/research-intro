# CLAUDE.md — 115-1 資源工程概論網頁版簡報

這個 repo 只放 **115-1 資源工程概論的網頁版簡報**：根目錄的 `index.html`（單一檔案，圖形、字型、程式都寫在裡面）。
公開網址 `https://shang-ying.github.io/research-intro/`，嵌在 Google Sites 主站的 RESEARCH 頁。（2026-12 由 `subsurface-simulation-intro` 改名。）

個人與研究室網站的嵌入頁面（HOME、NEWS、MEMBERS、CV、LIFE）**不在這裡**：在 repo `Shang-Ying/shang-ying.github.io`（本機 `C:\Users\User\Desktop\Website`）。2026-12 已從這個 repo 移除那些資料夾。

請用繁體中文和使用者溝通。

## 發布規則（重要）

- **`main` 和 `gh-pages` 兩個分支必須保持一致。** 推送時兩個都要推：
  `git push origin main && git push origin main:gh-pages`
- 推上去等於網站立刻上線。**推送前先給使用者看改了什麼，等他同意再推。** 在本機改檔和 commit 不需要先問。
- commit 訊息用「範圍: 改了什麼」的格式，例如 `Slides: …`、`Docs: …`。

## 預覽

```bash
python3 -m http.server 8000
# 打開 http://localhost:8000/
```

簡報嵌在 Google Sites 的 iframe 裡顯示，手機和平板的版面也要檢查。

## 設計偏好（使用者明確說過的）

- 整體走**正式、精緻、有細節**的風格，不要圓潤可愛。之前把 NEWS、CV、MEMBERS 改成圓角可愛風格，被使用者認為太可愛，已經改回正式風格。
- 喜歡低調的 hover 細節，例如首頁研究領域磚塊滑過時微微轉灰。
- MEMBERS 頁：
  - 「博士生」「專題研究生」這兩組即使目前沒有人，也保留分組標題、內容留白。
  - 不要寫「尚無」「招募中」之類的佔位文字。
  - 不顯示人數。
- 每一頁的進場動畫要依視覺順序（由上到下、由左到右）逐一淡入。目前各頁已經統一，新增元素時要沿用同一套。頁首也要一起淡入（試過頁首直接顯示，使用者覺得原本的比較好）。節奏偏緊湊：每個元素間隔 50 ms、第一屏總長上限 0.45 秒、每個淡入 0.6 秒。

## 網站上會用到的基本資料

- 陳尚潁 Shang-Ying Chen，國立成功大學資源工程學系助理教授（2026/8 起）
- 研究室：地下資源與智慧計算研究室 Subsurface Resources and Intelligent Computing Laboratory
- 研究領域：地下資源工程數值模擬，包括地下水、地熱、碳封存、地下儲氣／儲氫、隧道、放射性廢棄物處置，涵蓋流體、熱傳與力學。專長是不確定性量化、資料同化、物理資訊神經網路（PINN）。
- 聯絡：shangying@gs.ncku.edu.tw｜資源新館四樓 43408｜06-2757575 ext. 62835
- Google Scholar `Kh6UKMAAAAAJ`｜ORCID 0000-0003-3036-0798｜ResearchGate `Shang-Ying-Chen`｜LinkedIn `shang-ying-chen-5b34351b9`
- 學歷與經歷：
  - 成大資源工程博士（2022/6）
  - 成大資源工程博士後（2022/8–2026/1）
  - Stanford Energy Science & Engineering 訪問博士後（2024/7–2025/7）
  - Stanford SUETRI-D 訪問研究員（2024/10–2025/4）
  - NSF/GEO 提案評審（2025）
  - 臺南大學綠色能源科技學系助理教授（2026/2–7）
