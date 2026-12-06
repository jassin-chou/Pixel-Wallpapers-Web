# 像素動態桌布 · Pixel Live Wallpapers

9 款像素風 Windows 動態桌布的下載頁。每款都能即時顯示正在播放的音樂與專輯封面，支援 Lively Wallpaper 與 Wallpaper Engine。

## 資料夾
- `index.html`：下載頁本體
- `downloads/`：9 個桌布 zip（直接給使用者下載）
- `previews/`：卡片上的預覽圖
- `live/`：每款桌布解壓縮後的版本，用來在網頁上「即時預覽」
- `cubic11-font.js`、`OFL-Cubic11.txt`：俐方體 11 號字型與授權

## 部署到 GitHub Pages
1. 把這個資料夾裡的所有檔案（包含 `.nojekyll`）推到 repo 的 `main` 分支根目錄。
2. Repo → Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
3. 等一兩分鐘，網址會是 `https://<你的帳號>.github.io/<repo 名稱>/`。

## 新增一款桌布
1. 把 zip 放進 `downloads/`、解壓縮後的 `index.html` 和 `cubic11-font.js` 放進 `live/<名稱>/`、預覽圖（960×540 jpg）放進 `previews/`。
2. 在 `index.html` 的 `W` 陣列加一筆資料，並在 `SIZES` 加上檔案大小。

字型：俐方體 11 號 Cubic 11（SIL OFL 1.1）。
