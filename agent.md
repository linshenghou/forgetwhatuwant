# Linsheng Hou 個人網站維護指南

在 `index.html` 更新簡介、論文清單與個人經歷。網站採用單頁 HTML 與 CSS，頁首導覽連至 `#papers` 與 `#experience`。`README.md` 另供 GitHub 個人檔案顯示。

## 內容與素材

- 論文按正式出版年份由新到舊排列。依出版社紀錄核對完整標題、作者順序與期刊，將標題連到 DOI，另附 arXiv 開放版本。
- 個人經歷取自作者確認的工作、學歷與開源紀錄。只填有依據的日期與職稱，開源貢獻可連到對應 PR。
- `assets/microduck.svg` 是參考 [Pollen Robotics Microduck](https://pollen-robotics.com/microduck/) 繪製的原創雙足機器人插畫。保留像素邊緣與比例，並在手機寬度確認兩個姿勢都能辨識。
- `assets/site.css` 控制排版與顏色。標題使用 `assets/fonts/` 內的俐方體 11 號，更新字型時一併保留授權。

## 本機預覽與發布

從名為 `linshenghou` 的專案根目錄執行：

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory ..
```

開啟 <http://127.0.0.1:8000/linshenghou/>，在桌面與手機寬度檢查插畫、論文標題換行、頁內導覽和外部來源連結。GitHub Pages 從 `main` 根目錄發布，透過 `.nojekyll` 直接使用靜態檔案。站內資產採相對路徑，以支援正式站的 `/linshenghou/` 子路徑。
