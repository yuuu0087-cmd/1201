# 文創設計學系系網

以原生 HTML、CSS、JavaScript 製作的響應式系網範例，包含系所介紹、學習路徑，以及可搜尋、篩選與查看作品資訊的歷屆學生榮譽牆。

## 在本機預覽

直接用瀏覽器開啟 `index.html`，或使用任意靜態檔案伺服器預覽。

## 編輯榮譽牆作品

在 `script.js` 頂端的 `projects` 陣列新增或修改作品。每筆資料包含標題、作者、屆別年份、主題分類、關鍵字、作品介紹、圖片網址及圖片替代文字。年份和主題篩選選項會從作品資料自動產生。

## 上傳到 GitHub

在 GitHub 建立空白 repository，再於此資料夾執行：

```bash
git init
git add .
git commit -m "建立文創設計學系網站"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<repository名稱>.git
git push -u origin main
```

## 部署到 Render

Repository 根目錄已附 `render.yaml`。將 GitHub repository 連接至 Render，使用 **New → Blueprint** 建立服務並套用 Blueprint；Render 會以靜態網站發佈根目錄中的檔案。也可在 Render 選 **New → Static Site**，連接 repository，將 Build Command 留空、Publish Directory 設為 `.`。推送後續 commit 可觸發自動部署。

部署設定依照 [Render Blueprint 文件](https://render.com/docs/blueprint-spec) 的靜態網站格式。

## 上線前請替換

- `index.html` 裡示範用的校名、系名聯絡信箱與系所介紹。
- `script.js` 裡的示範學生作品、作者、年份與圖片。請確認學生資料與作品圖片已獲公開展示同意。
- 外部圖片目前使用 Unsplash 圖片網址；正式上線建議改用系所自有、具使用權的圖片。
