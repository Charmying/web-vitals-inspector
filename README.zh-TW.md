# Web Vitals Inspector

[English](./README.md) | **繁體中文**

[功能導覽](./docs/page-function-description/page-function-description.zh-TW.md) — 各畫面的功能說明

一次檢測整個網站 SEO 與 Core Web Vitals 的桌面應用程式。以 Electron 打造，會找出網站的頁面、逐頁執行 Lighthouse，再把結果匯出成多工作表的 Excel 報告。介面與報告都支援英文與繁體中文。

---

## 📥 下載

每次推送版本 tag，GitHub Actions 都會自動建置並發布安裝檔。
點擊下方按鈕即可前往最新 Release 下載：

| 平台 | 下載 |
| :---: | :---: |
| Windows | [![Windows](https://img.shields.io/badge/下載-Windows-0078D4?style=for-the-badge&logo=windows)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |
| macOS (Apple Silicon) | [![macOS arm64](https://img.shields.io/badge/下載-macOS_arm64-000000?style=for-the-badge&logo=apple)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |
| macOS (Intel) | [![macOS x64](https://img.shields.io/badge/下載-macOS_x64-000000?style=for-the-badge&logo=apple)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |

### 💡 安裝提示
- **Windows：** 若出現 SmartScreen 警告，請點擊 **「其他資訊」→「仍要執行」**。
- **macOS：** 下載後將 App 拖移至 **應用程式** 資料夾。若提示「無法驗證開發者」，請至
  **系統設定 → 隱私權與安全性**，點擊 **「強制打開」**。

---

## 功能特色

- **3 種輸入模式** — 爬取整個網站、分析單一 URL，或匯入自訂 URL 清單 (`.txt`)
- **URL 探索** — 透過 Sitemap、Wayback Machine、Google 與 Bing 搜尋結果，以及 Puppeteer 遞迴爬取找出 URL，並略過只有追蹤參數等雜訊不同的重複 URL
- **Lighthouse 稽核** — 透過 Lighthouse Node API 稽核效能、無障礙、最佳做法與 SEO 四個類別，每個 URL 最多嘗試 3 次
- **元資料擷取** — 以 Puppeteer 擷取標題、Meta 描述、Canonical、OG 標籤、標題結構、圖片、hreflang、Schema 等資訊
- **6 工作表 Excel 報告** — URL 狀態、主管摘要、高頻問題、問題明細、每頁數據、術語解釋
- **雙語支援** — UI 與報告皆支援中文與英文
- **深色 / 淺色主題** — 記住你的主題偏好
- **記憶體安全架構** — 固定 3 個 Chrome 實例執行 Lighthouse，另有 1 個負責擷取元資料；池中的 Chrome 每完成 25 次分析或分析失敗時，會連同子行程一起強制結束並重新啟動，讓 300+ URL 的任務穩定執行
- **支援 1,000+ 個 URL** — 1,000 個以上的 URL 會自動分段分析，每段 200 個 (可用 `SEO_ANALYSIS_CHUNK_SIZE` 調整)，並在段落間觸發 GC，確保長時間任務穩定

---

## 快速開始

### 環境需求

| 工具 | 版本 |
|------|------|
| Node.js | 20.19+ 或 22.12+ |
| npm | >= 10.0.0 |
| Git | >= 2.0.0 |

### 安裝與執行

```bash
# Clone 專案
git clone https://github.com/Charmying/web-vitals-inspector.git
cd web-vitals-inspector

# 安裝依賴 (同時下載 Electron 執行檔)
npm install

# 以開發模式啟動
npm run dev
```

### 打包發布

```bash
npm run build:win     # Windows 安裝程式 (.exe)
npm run build:mac     # macOS 磁碟映像 (.dmg，需在 macOS 主機執行)
npm run build:linux   # AppImage / deb / snap
```

平台說明：
- `build:mac` 只能在 macOS 執行 (`electron-builder` 的限制)。
- `build:win` 已在 Windows 與 CI 驗證可用。
- 若要一次建置各平台的安裝檔，請使用下方的 release workflow。

---

## 文件

| 文件 | English | 繁體中文 |
|------|---------|---------|
| 專案架構說明 | [STRUCTURE.md](./docs/STRUCTURE.md) | [STRUCTURE.zh-TW.md](./docs/STRUCTURE.zh-TW.md) |
| 開發指南 | [DEVELOPMENT.md](./docs/DEVELOPMENT.md) | [DEVELOPMENT.zh-TW.md](./docs/DEVELOPMENT.zh-TW.md) |
| 依賴套件參考 | [DEPENDENCIES.md](./docs/DEPENDENCIES.md) | [DEPENDENCIES.zh-TW.md](./docs/DEPENDENCIES.zh-TW.md) |

---

## 技術堆疊

| 層級 | 技術 |
|------|-----|
| 桌面殼層 | Electron |
| 建置工具 | electron-vite |
| UI 框架 | React 19 |
| 程式語言 | TypeScript |
| 樣式 | Tailwind CSS v4 |
| 網頁爬取 | Puppeteer |
| 網站稽核 | Lighthouse (Node API) |
| 報告產生 | ExcelJS |
| HTTP 請求 | Axios |

---

## CI / CD

專案包含三個 GitHub Actions 工作流程：

| 工作流程 | 觸發條件 | 用途 |
|----------|---------|------|
| `ci.yml` | 推送至 `master`、`develop`、`feature/**`、`fix/**`；PR 至 `master`、`develop` | 型別檢查、Vite 建置與 ESLint |
| `release.yml` | 推送 semver tag `v*.*.*` | 建置 Windows 與 macOS (x64 與 arm64) 安裝檔並發布 GitHub Release |
| `verification.yml` | 手動觸發 | 在 macOS 執行 `build:mac` 並確認 DMG 可以安裝，再於 Windows 以 300+ 個 URL 進行壓力測試 |

發布新版本時，建立並推送 tag：

```bash
git tag v1.2.3
git push origin v1.2.3
```

GitHub Actions 會自動建置 Windows 與 macOS 安裝檔，並附加至新的 GitHub Release。

手動發布 (不需推送 tag)：
- 到 Actions 執行 `Build and Release`，輸入 `version` (例如 `1.2.3`)。

完整驗證流程 (手動)：
- 到 Actions 執行 `Verification`，會執行：
  - 在 macOS 執行 `npm run build:mac`，並檢查 DMG 能否掛載與簽章
  - 在 Windows 以 320 個 URL 進行壓力測試，並把報告上傳為 artifact

本機 300+ 個 URL 壓力測試 (Windows)：
```bash
# 終端機 A
npm run stress:mock-site

# 終端機 B
npm run stress:prepare-urls
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-320
```

本機 1,000+ 個 URL 壓力測試 (建議，支援續跑)：
```bash
# 終端機 A
npm run stress:mock-site

# 終端機 B
npm run stress:prepare-urls -- --count=1200
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# 若中斷，可從 checkpoint 續跑
npm run stress:analyzer:resume -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200
```

說明：
- 每個分段完成後會寫入 checkpoint：`reports/stress/<label>.checkpoint.json`。
- 續跑模式只會略過已成功產生 Lighthouse 結果的 URL。
- `npm run stress:mock-site` 會提供動態 `/page/<n>` 路由，即使產生超過 1,000 個 URL，每個也都對應到實際頁面。
- 要在 CI 驗證大量 URL 的情境，可在 `Verification` workflow 設定 `stress_url_count` (例如 `1200`)。
