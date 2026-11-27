# 單字花園

「單字花園」是一款看圖拼英文單字的網頁小遊戲。玩家根據彩色插圖輸入英文單字或片語，答對後即可收集花朵，逐關完成練習。

## 線上預覽

[開啟 GitHub Pages 預覽](https://hsuchihting.github.io/garden/)

## 開始遊戲

遊戲是靜態網頁，無需安裝或登入。下載或複製本專案後，直接用瀏覽器開啟 `dist/index.html` 即可遊玩。

## 遊戲功能

- 看圖輸入英文單字或片語
- 以關卡分組練習，查看每關答題進度
- 使用中文提示或聆聽英文發音
- 答對後收集花朵，並可重玩或挑戰下一關
- 支援桌面與手機版面，以及減少動態效果的系統偏好

## 專案結構

```text
.
├── .github/workflows/
│   └── deploy-pages.yml  # 自動發布到 GitHub Pages
├── .openai/hosting.json  # 靜態網站發布設定
├── dist/
│   └── index.html        # 遊戲網頁（包含圖片與題庫資料）
└── LICENSE
```

## 本機預覽

直接以瀏覽器開啟 `dist/index.html` 即可遊玩。若要透過本機 HTTP 伺服器預覽，可在專案目錄執行：

```bash
python -m http.server 8000 --directory dist
```

接著開啟 <http://localhost:8000>。

## 發布

網站檔案位於 `dist/`。首次發布前，請先到 repo 的 **Settings → Pages → Build and deployment**，將來源設為 **GitHub Actions**。完成設定後，推送到 `main` 分支時 GitHub Actions 會自動發布；也可在 Actions 頁面手動執行部署工作流程。

## 授權

請參閱 [LICENSE](LICENSE)。
