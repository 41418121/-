# 素嶼 SÙ YǓ｜極簡日常服裝展示網站

本專案為期末網頁實作展示網站，主打「品牌與網站介紹」及「服裝單品詳細資訊展示」（無實際金流結帳功能）。

## 檔案結構

- `index.html`：主網站（包含首頁橫幅、網站介紹、服飾單品篩選與詳細介紹彈窗、穿搭靈感、聯絡資訊、願望清單抽屜，以及內建「技術彙整」檢視切換）。圖片皆已內嵌，上傳 GitHub Pages 即可直接完整顯示。
- `tech.html`：加分項獨立彙整網頁，整理本網站運用的 8 項前端技術，並以錨點連結（如 `index.html#collection`）對應至主網站的實際應用位置。

## 部署至 GitHub Pages 步驟

1. 在 GitHub 建立新的 Repository（例如 `suyu-clothing-website`）。
2. 將 `index.html`、`tech.html` 與 `README.md` 上傳至 Repository 根目錄。
3. 前往 **Settings → Pages → Build and deployment**，Source 選擇 `Deploy from a branch`，Branch 選擇 `main` / `(root)`，按下 Save。
4. 等待約 1–2 分鐘後即可透過 GitHub Pages 網址開啟展示。
