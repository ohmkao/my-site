# 資深後端架構師 · 研發主管｜行動版優先 RWD 一頁式履歷網站

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla%20JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-0f766e?style=flat-square)
![Mobile First](https://img.shields.io/badge/Design-Mobile%20First%20RWD-1d4ed8?style=flat-square)

這是一個專為資深後端系統架構師與研發主管設計的 **單一檔案（Single-File）RWD 一頁式個人履歷網站**。全程採用純原生 HTML、CSS 與 JavaScript 開發，**零外部函式庫、無需打包建置（Zero Build）**，可直接部署於 GitHub Pages 或任何靜態網頁託管服務。

---

## ✨ 核心功能特色

### 1. 行動版優先（Mobile-First）與現代互動體驗
* **完整 RWD 版面**：手機版採單欄卡片與收合式抽屜選單（Mobile Drawer），平板與桌機自動展開為多欄網格與置頂毛玻璃導覽列。
* **白／黑模式切換**：支援純白／純黑高對比主題切換，自動偵測作業系統深淺色偏好並透過 `localStorage` 記憶選擇。
* **背景音樂播放器**：導覽列內建音樂開關與動態音波指示器，點擊即可循環播放／暫停背景音軌。
* **流暢閱讀輔助**：包含頂部閱讀進度條、導覽列 ScrollSpy 區塊追蹤、捲動進場動畫、負責項目分類篩選、一鍵複製信箱、Toast 提示訊息與回到頂部按鈕。
* **列印／匯出 PDF 友善**：內建 `@media print` 樣式，列印或另存 PDF 時自動隱藏導覽列、按鈕與表單並展開所有經歷項目。

### 2. 完整 SEO / GEO / AEO 架構與內建檢測工具
* **SEO（傳統搜尋引擎優化）**：語意化標籤、單一 `H1` 結構、完整 Meta Tags、Open Graph 與 Twitter Card 社群分享設定。
* **GEO（生成式 AI 搜尋優化）**：內嵌 Schema.org `@graph` JSON-LD（`ProfilePage` + `Person`），透過 `sameAs`、`knowsAbout`、`seeks` 強化 AI 搜尋引擎的實體識別與引用準確度。
* **AEO（答案引擎優化）**：頁面提供原生 `<details>`/`<summary>` 常見問答區塊，並與 `<head>` 中的 `FAQPage` 結構化資料逐題 100% 同步。
* **內建即時自檢面板**：無需安裝外掛，直接在網址加上 `?audit=1` 或於 Console 執行 `runSeoAudit()` 即可驗證所有 SEO / GEO / AEO 指標。

### 3. 無伺服器「聯絡我表單」（Google 試算表串接）
* **原生表單驗證**：支援姓名、Email 格式與訊息字數即時檢查。
* **避開 CORS 預檢錯誤**：使用 `Content-Type: text/plain;charset=utf-8` 搭配 `redirect: "follow"` 送出 JSON，解決 Google Apps Script 不支援 `OPTIONS` 預檢的問題。
* **安全與穩定設計**：搭配 `gas_setup.md` 中的 `@OnlyCurrentDoc` 最小權限宣告、`LockService` 防併發寫入、公式注入過濾與 Honeypot 隱藏防機器人欄位。
* **自動備援機制**：若網路異常或尚未設定後端網址，系統會保留使用者輸入並提供「開啟郵件軟體寄送」與「一鍵複製完整訊息」按鈕。

---

## 📁 檔案結構

```text
.
├── index.html      # 完整的一頁式 RWD 網站（含所有 HTML、CSS 與原生 JavaScript）
├── gas_setup.md    # Google Apps Script (Code.gs) 程式碼與試算表串接設定指南
└── README.md       # 專案說明文件
```

---

## 🚀 快速開始與部署

### 本機預覽
本專案不依賴 Node.js 或任何建置工具，下載後直接以瀏覽器開啟 `index.html` 即可預覽；或使用任意本地靜態伺服器啟動：

```bash
# 使用 Python 內建伺服器
python3 -m http.server 8080
```
接著開啟瀏覽器前往 `http://localhost:8080`。

### 部署至 GitHub Pages
1. 將專案推送至您的 GitHub Public Repository。
2. 前往 Repository 的 **Settings → Pages**。
3. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**，Branch 選擇 `main`（目錄選 `/ (root)`）後點擊 **Save**。
4. 等待數分鐘即可透過 `https://<你的帳號>.github.io/<專案名稱>/` 瀏覽。

> **💡 上線後 SEO 建議**：取得正式網址後，建議在 `index.html` 的 `<head>` 補上 `<link rel="canonical" href="您的正式網址">` 與 `<meta property="og:url" content="您的正式網址">`，以確保搜尋引擎收錄最完整。

---

## 📊 聯絡我表單串接 Google 試算表

表單資料透過 Google Apps Script 寫入指定試算表的「聯絡紀錄」工作表。完整的 `Code.gs` 程式碼、欄位對應表與部署步驟請參閱：

👉 **[Google 試算表與 GAS 串接設定指南 (`gas_setup.md`)](./gas_setup.md)**

> **🔒 Public Repo 安全提醒**：  
> `index.html` 中的 `GAS_WEB_APP_URL` 僅為公開接收表單的端點網址，搭配 `@OnlyCurrentDoc` 與 Honeypot 機制設計；但若不希望任何人透過公開程式碼看到您的部署網址，亦可自行改為私有環境或加上網域驗證／速率限制。

---

## 🔍 SEO / GEO / AEO 驗證方式

### 1. 內建即時檢測（本機或線上皆可用）
* **網址參數**：在網址後方加上 `?audit=1`（例如 `https://ohmkao.github.io/.../?audit=1`），右下角將顯示即時檢測報告。
* **開發者工具**：按 `F12` 開啟 Console，輸入 `runSeoAudit()` 並按 Enter，即可於 Console 表格與頁面面板檢視結果。

### 2. 官方外部工具驗證
* [Google 複合式搜尋結果測試 (Rich Results Test)](https://search.google.com/test/rich-results)：驗證 `ProfilePage` 與 `FAQPage` 結構化資料。
* [Schema.org Markup Validator](https://validator.schema.org/)：驗證 JSON-LD `@graph` 實體語意與欄位完整性。
* [PageSpeed Insights](https://pagespeed.web.dev/)：檢測行動版效能、無障礙與 SEO 分數。

---

## 🛠️ 如何客製化修改

所有內容皆集中於 `index.html` 單一檔案中：
* **配色與字體**：修改 `<style>` 最上方的 `:root`（白模式）與 `[data-theme="dark"]`（黑模式）CSS 變數。
* **個人形象照與背景音樂**：替換 `.hero-avatar` 的 `src` 與 `#bgMusic` 內的 `<source>` 網址。
* **聯絡表單端點**：修改 `<script>` 頂端的 `GAS_WEB_APP_URL` 變數。
* **常見問答（AEO）**：修改 `#faq` 區塊文字時，請同步更新 `<head>` 中的 `FAQPage` JSON-LD 以保持 100% 一致。

---

## 📬 聯絡方式

* **Email**：[ohm.kao@gmail.com](mailto:ohm.kao@gmail.com)
* **LinkedIn**：[linkedin.com/in/kao-han-chun](https://www.linkedin.com/in/kao-han-chun/)
* **GitHub**：[github.com/ohmkao](https://github.com/ohmkao)

---

## 📄 授權條款

本專案程式碼架構歡迎參考與修改使用；個人履歷經歷與形象素材版權歸原作者所有。
