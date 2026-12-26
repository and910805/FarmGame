# FarmGame｜看天氣種田

這是一款用 React 製作的農場小遊戲。選一種作物，找塊空地播種，觀察天氣對生長的影響，成熟後收成。

## 第一次玩

1. 選擇種子，在農地上種下第一株作物。
2. 留意畫面上的季節和天氣。下雨時作物會自動澆水，晴天時多數作物長得更快。
3. 收成後查看收入，再決定下一輪要種什麼。

## 本機開發

先安裝 Node.js 與 npm，再從專案根目錄執行下列指令。

```sh
npm install
npm run dev
```

使用終端機顯示的網址開啟遊戲。想調整成長條件或天氣效果，可從 [FarmGame.jsx](src/FarmGame.jsx) 開始。

## 預覽建置結果

```sh
npm run build
npm run preview
```

靜態檔案會輸出到 `dist/`。儲存庫另附 [Netlify](netlify.toml) 和 [Vercel](vercel.json) 的部署設定。
