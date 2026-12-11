# 台電饋線自動化系統 (SCADA) 訊息紀錄分析儀表板 v3.1

純靜態前端網頁工具（Single-File HTML5 + Vanilla JS），專為分析電力系統自動化開關（SCADA）訊息文字紀錄檔設計，可免費託管於 **GitHub Pages**，讓不同電腦透過瀏覽器網址即可直接使用。

## 🔒 資料安全與隱私架構（零上傳保證）

- **100% 本機運算**：所有 `.msg`、`.txt`、`.log`、`.csv` 檔案皆透過瀏覽器內建的 `FileReader` API 在使用者電腦的本機記憶體中直接讀取與解析。
- **無後端伺服器**：本專案不包含任何後端程式、資料庫、外部 CDN 或追蹤腳本，檔案資料**絕對不會**傳送至 GitHub 或任何第三方伺服器。
- **支援斷網離線使用**：開啟網頁後即可關閉網路連線進行檔案分析；亦可直接將 `index.html` 下載至本機雙擊開啟。

## ✨ 主要功能

- **多檔案批次分析**：支援同時點選或拖拉多份月度紀錄檔（如 `YYYY_MM.msg` / `.txt`），可疊加合併統計。
- **編碼切換支援**：預設 `UTF-8`，另支援 `Big5 (繁中 ANSI)`，解決舊版 Windows 匯出紀錄檔亂碼問題。
- **精準日期篩選**：自動辨識紀錄內的西元年（`YYYY/MM/DD`、`YYYY-MM-DD`、`YYYYMMDD`）與民國年（`YYY/MM/DD`），可依單日篩選並即時重算 KPI 與統計表。
- **圖號座標群組統計**：自動萃取 `(` 前且以 `B` 開頭的圖號座標與第 3 個 `,` 後的異狀類型，依同座標群組排列。
- **明細彈窗與 CSV 匯出**：點選圖號座標可檢視該座標全部異狀，點選「展開」可檢視單一異狀原始列，並支援匯出含 UTF-8 BOM 的 `.csv` 報表（Excel 開啟不亂碼）。

## 🚀 如何免費部署到 GitHub Pages（3 分鐘完成）

1. **建立公開儲存庫（Repository）**
   - 登入 GitHub，點擊右上角 `+` → **New repository**。
   - 輸入名稱（例如 `scada-analyzer`），選擇 **Public**（免費版 GitHub Pages 需使用公開儲存庫，**公開的僅是網頁程式碼本身，您日後上傳分析的紀錄檔完全不會留在 GitHub**）。
2. **上傳檔案**
   - 將本套件內的 `index.html`、`README.md`、`.nojekyll`、`LICENSE` 上傳至儲存庫根目錄並 Commit。
3. **開啟 GitHub Pages**
   - 進入儲存庫的 **Settings** → 左側選單 **Pages**。
   - **Source** 選擇 `Deploy from a branch`，**Branch** 選擇 `main` / `/ (root)`，點擊 **Save**。
   - 等待約 1～2 分鐘，頁面頂端會顯示專屬網址（格式為 `https://<您的帳號>.github.io/scada-analyzer/`），之後在任何電腦打開該網址即可使用。

## 📁 專案結構

```text
scada-analyzer-github/
├── index.html   # 儀表板主程式（單檔純靜態，無外部依賴）
├── Tool.html   # 工作站導覽管理
├── README.md    # 說明文件與 GitHub Pages 部署教學
├── .nojekyll    # 停用 GitHub Pages Jekyll 編譯，確保靜態檔案直接輸出
└── LICENSE      # MIT 開源授權條款
```
