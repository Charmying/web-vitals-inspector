# 依賴套件參考

[English](./DEPENDENCIES.md) | **繁體中文**

本文件說明專案中使用的所有 npm 套件，包含其用途、選擇理由和考慮過的替代方案。

---

## 目錄

- [執行時期依賴](#執行時期依賴)
- [開發時期依賴](#開發時期依賴)
- [依賴關係圖](#依賴關係圖)

---

## 執行時期依賴

這些套件會打包進正式版，或是 Electron 主行程在執行時需要。

---

### Electron

| 項目 | 內容 |
|------|------|
| **套件** | `electron` |
| **版本** | `^39.2.6` |
| **環境** | devDependency (但為應用程式核心) |
| **用途** | 跨平台桌面應用程式殼層 |
| **為什麼選擇** | • Node.js 桌面應用程式的業界標準 <br> • 提供原生檔案對話框和 OS 整合 <br> • 內建的 Node.js 可以執行 Puppeteer 與 Lighthouse Node API <br> • 透過 `@electron-toolkit` 提供優秀的 TypeScript 支援 |
| **替代方案** | • Tauri — 更輕量，但後端是 Rust，沒有 Node.js 執行環境 <br> • NW.js — 較舊，社群較小 <br> • neutralinojs — 非常輕量但原生 API 有限 |

---

### Puppeteer

| 項目 | 內容 |
|------|------|
| **套件** | `puppeteer` |
| **版本** | `^24.40.0` |
| **環境** | `dependencies` |
| **用途** | headless Chromium 瀏覽器，用於 URL 爬取和 SEO 元資料擷取 |
| **為什麼選擇** | • 完整的瀏覽器自動化，可處理 JavaScript 渲染的頁面 <br> • 可擷取動態內容 (SPA 渲染的元資料、Schema) <br> • 使用 DOM 選擇器進行可靠的登入牆偵測 <br> • 同一個 Chromium 實例可供同時進行的多個頁面分析共用 |
| **替代方案** | • Playwright — 更強大但體積更大，設定更複雜 <br> • Cheerio + Axios — 更快但只能處理伺服器渲染的 HTML，無法擷取 JS 渲染的內容 <br> • jsdom — 非真實瀏覽器環境，對現代網站不可靠 |
| **主要用途** | • `crawler.ts` — 遞迴連結擷取、搜尋引擎擷取 <br> • `analyzer.ts` — 逐頁元資料擷取 (標題、描述、OG 標籤等) <br> • `url-checker.ts` — 檢查上傳清單與單一 URL 的 HTTP 狀態 |

---

### Lighthouse

| 項目 | 內容 |
|------|------|
| **套件** | `lighthouse` |
| **版本** | `^13.1.0` |
| **環境** | `dependencies` |
| **用途** | 自動稽核效能、無障礙、最佳做法與 SEO |
| **為什麼選擇** | • Google 官方的稽核工具，分數是業界標準 <br> • 同時稽核 4 個類別 (效能、無障礙、最佳做法、SEO) <br> • 測量 LCP、CLS、TBT、FCP、Speed Index 等實驗室指標 <br> • 維護良好，Node API 可以直接使用現有的 Chrome 執行稽核 |
| **替代方案** | • WebPageTest — 雲端服務，無法離線使用 <br> • axe-core — 僅限無障礙，無效能指標 <br> • 自訂 Puppeteer 檢查 — 需要自行重新實作數百個稽核項目 |
| **主要用途** | `analyzer.ts` — 以動態 `import()` 載入，透過 Node API 在 Chrome 池中執行稽核；每份報告都精簡為 `LhrSlim` |
| **注意** | Lighthouse 13 只提供 ESM。`electron.vite.config.ts` 將它設為 external，並保留原生的動態 `import()`，因為轉成 `require()` 會拋出 `ERR_REQUIRE_ESM` |

---

### ExcelJS

| 項目 | 內容 |
|------|------|
| **套件** | `exceljs` |
| **版本** | `^4.4.0` |
| **環境** | `dependencies` |
| **用途** | 產生帶有樣式、包含多個工作表的 Excel 活頁簿 (`.xlsx`) |
| **為什麼選擇** | • 完全控制儲存格格式：字型、顏色、框線、填滿、對齊 <br> • 單一活頁簿中可有多個工作表 <br> • 純 JavaScript，沒有需要為 Electron 重新編譯的原生模組 <br> • 持續維護，TypeScript 型別定義完整 |
| **替代方案** | • SheetJS (xlsx) — 開源社群版缺少樣式 API <br> • node-xlsx — 非常基本，無樣式控制 <br> • csv-writer — 僅限 CSV，無 Excel 格式 |
| **主要用途** | `report-generator.ts` — 建立包含 6 個工作表的 `.xlsx` 活頁簿，標題列帶有樣式，儲存格依條件上色 |

---

### Axios

| 項目 | 內容 |
|------|------|
| **套件** | `axios` |
| **版本** | `^1.16.0` |
| **環境** | `dependencies` |
| **用途** | HTTP 用戶端，用於擷取 Sitemap 和 Wayback Machine 資料 |
| **為什麼選擇** | • 以 Promise 為基礎的簡潔 API，可設定逾時 <br> • 自動解析回應 (XML / JSON / text) <br> • 在 Node.js 中的錯誤處理比原生 `fetch` 簡單 <br> • 不同回應型別都使用一致的 API |
| **替代方案** | • Node.js `fetch` (原生) — Node 18 起可用，但少了一些好用的功能 <br> • `node-fetch` — 已大多被原生 `fetch` 取代 <br> • `got` — 功能豐富，但 API 比實際需要的龐大 |
| **主要用途** | `crawler.ts` — 擷取 Sitemap XML 與 Wayback Machine CDX API |

---

### @electron-toolkit/preload

| 項目 | 內容 |
|------|------|
| **套件** | `@electron-toolkit/preload` |
| **版本** | `^3.0.2` |
| **環境** | `dependencies` |
| **用途** | Electron preload 腳本的工具輔助函式 |
| **狀態** | 目前沒有任何地方匯入：preload 腳本只透過 `contextBridge` 暴露應用程式自己的 `window.api` |

---

### @electron-toolkit/utils

| 項目 | 內容 |
|------|------|
| **套件** | `@electron-toolkit/utils` |
| **版本** | `^4.0.0` |
| **環境** | `dependencies` |
| **用途** | Electron 主行程的工具函式 |
| **為什麼選擇** | • 以 `is.dev` 旗標簡潔地判斷開發模式 <br> • 以 `electronApp.setAppUserModelId` 設定 Windows 工作列行為 <br> • 以 `optimizer.watchWindowShortcuts` 提供開發用快速鍵 (F12 等) |

---

## 開發時期依賴

這些套件僅在開發、型別檢查和建置期間使用。

---

### electron-vite

| 項目 | 內容 |
|------|------|
| **套件** | `electron-vite` |
| **版本** | `^5.0.0` |
| **用途** | 以 Vite 為基礎，為 Electron 三個行程進行建置的工具 |
| **為什麼選擇** | • 單一設定處理 main、preload 和 renderer <br> • 開發期間為 renderer 提供 HMR <br> • 正確處理 Electron 內建模組的 `externals` <br> • electron-toolkit 生態系官方推薦的建置工具 |
| **替代方案** | • 單獨使用 Vite — 每個行程都需要一份設定 <br> • webpack + electron-webpack — 設定更繁瑣 <br> • 直接使用 Rollup — 沒有 HMR，手動工作更多 |
| **關鍵設定** | `electron.vite.config.ts` — 外部套件 (`puppeteer`、`lighthouse`、`exceljs`、`axios`) 不會打包進主行程 |

---

### electron-builder

| 項目 | 內容 |
|------|------|
| **套件** | `electron-builder` |
| **版本** | `^26.0.12` |
| **用途** | 跨平台 Electron 應用程式打包和發布 |
| **為什麼選擇** | • 為 Windows (NSIS)、macOS (DMG) 和 Linux (AppImage/deb/snap) 產生安裝程式 <br> • 使用 `asar: false`，讓 Lighthouse 在執行時能從 `node_modules` 載入自己的模組 <br> • `extraResources` 將本機的 `.puppeteer-cache/` Chromium 打包進 App <br> • 透過 `afterSign` hook 在 macOS 加上免費的 ad-hoc 簽章 (未經公證) |
| **替代方案** | • Electron Forge — 更簡單，但打包選項較少 <br> • Squirrel — 僅限 Windows |

---

### React & React DOM

| 項目 | 內容 |
|------|------|
| **套件** | `react`、`react-dom` |
| **版本** | `^19.2.1` |
| **用途** | renderer 行程的 UI 函式庫 |
| **為什麼選擇** | • React 19 的並行功能 <br> • 龐大的生態系 <br> • 優秀的 TypeScript 支援 <br> • 成熟的元件模型，適合步驟式工作流程 UI |
| **替代方案** | • Vue — 開發模式不同，在 Electron 上的生態系較小 <br> • Svelte — 更輕量但工具生態系較小 <br> • 原生 JS — 簡單 UI 可行但難以大規模維護 |

---

### TypeScript

| 項目 | 內容 |
|------|------|
| **套件** | `typescript` |
| **版本** | `^5.9.3` |
| **用途** | 為所有原始碼加上型別的 JavaScript 超集 |
| **為什麼選擇** | • 在編譯時期就抓出 Electron 行程之間的型別不一致 <br> • VS Code 的自動完成與重構 <br> • 啟用嚴格模式，盡可能提高型別安全 <br> • 根目錄的 `tsconfig.json` 參照兩份設定：一份給 main + preload，一份給 renderer |
| **關鍵設定** | • 所有設定都啟用 `strict: true` <br> • `tsconfig.node.json` — main + preload (Node.js 型別) <br> • `tsconfig.web.json` — renderer (瀏覽器型別 + React JSX) |

---

### Tailwind CSS v4

| 項目 | 內容 |
|------|------|
| **套件** | `tailwindcss`、`@tailwindcss/postcss` |
| **版本** | `^4.2.2` |
| **用途** | renderer UI 使用的 utility-first CSS 框架 |
| **為什麼選擇** | • 使用一致的設計 token 快速開發 UI <br> • v4 速度大幅提升，也不需要 `tailwind.config.js` <br> • 透過 `dark:` 變體和 `class` 策略提供優秀的深色模式支援 <br> • 只產生實際用到的 class，讓正式版的 CSS 保持精簡 |
| **替代方案** | • CSS Modules — 更明確但迭代更慢 <br> • styled-components — 有執行時期開銷 <br> • UnoCSS — 更快但生態系較小 |
| **v4 注意事項** | 使用 `@tailwindcss/postcss` 作為 PostCSS 外掛。沒有 `tailwind.config.js`；樣式表以 `@import 'tailwindcss'` 載入 Tailwind，並自行宣告以 class 切換的 `dark` variant |

---

### ESLint

| 項目 | 內容 |
|------|------|
| **套件** | `eslint`、`eslint-plugin-react`、`eslint-plugin-react-hooks`、`eslint-plugin-react-refresh` |
| **版本** | `^9.39.1` |
| **用途** | JavaScript 和 TypeScript 的靜態程式碼分析 |
| **為什麼選擇** | • ESLint 9 的 flat config，更簡單也更快 <br> • React hooks 規則能抓出常見錯誤 (`react-hooks/rules-of-hooks`、`react-hooks/exhaustive-deps`) <br> • `react-refresh` 外掛避免開發時的 HMR 問題 <br> • `@electron-toolkit/eslint-config-ts` 提供適用於 Electron 情境的正確規則 |
| **設定** | 根目錄的 `eslint.config.mjs` |

---

### Vite

| 項目 | 內容 |
|------|------|
| **套件** | `vite` |
| **版本** | `^7.2.6` |
| **用途** | electron-vite 使用的底層建置引擎 |
| **注意** | 不直接設定，所有設定都透過 `electron.vite.config.ts` 進行 |

---

### @vitejs/plugin-react

| 項目 | 內容 |
|------|------|
| **套件** | `@vitejs/plugin-react` |
| **版本** | `^5.1.1` |
| **用途** | 為 renderer 啟用 React Fast Refresh 和 JSX 轉換的 Vite 外掛 |
| **為什麼選擇** | Vite 官方的 React 外掛，負責以 Babel 進行 JSX 轉換與 HMR |

---

### autoprefixer

| 項目 | 內容 |
|------|------|
| **套件** | `autoprefixer` |
| **版本** | `^10.4.27` |
| **用途** | 自動為 CSS 規則加上瀏覽器廠商前綴的 PostCSS 外掛 |
| **注意** | Tailwind v4 已透過 Lightning CSS 加上廠商前綴，這個外掛是多餘的，可以移除 |

---

### cross-env

| 項目 | 內容 |
|------|------|
| **套件** | `cross-env` |
| **版本** | `^7.0.3` |
| **用途** | 為 `dev` 與壓力測試指令設定 `NODE_OPTIONS` |
| **為什麼選擇** | Windows 的 shell 不支援 `VAR=value command` 寫法；cross-env 讓同一個指令在 Windows 與 macOS 都能執行 |

---

## 依賴關係圖

```
應用程式執行時期
├── electron                        ← 桌面殼層
│   ├── @electron-toolkit/preload   ← 目前未匯入
│   └── @electron-toolkit/utils
├── puppeteer                       ← headless 瀏覽器
│   └── (內建 Chromium)
├── lighthouse                      ← 網頁稽核 (Node API，僅 ESM)
│   └── (需要 Chrome)
├── exceljs                         ← 報告產生
└── axios                           ← HTTP 請求

UI (renderer 行程)
├── react
├── react-dom
└── tailwindcss (僅建置時期)

建置工具鏈
├── electron-vite
│   └── vite
│       ├── @vitejs/plugin-react
│       ├── @tailwindcss/postcss
│       └── autoprefixer
├── electron-builder
└── cross-env                       ← npm 指令中的環境變數

型別系統與 Linting
├── typescript
│   ├── @electron-toolkit/tsconfig
│   ├── @types/node
│   ├── @types/react
│   └── @types/react-dom
└── eslint
    ├── @electron-toolkit/eslint-config-ts
    ├── eslint-plugin-react
    ├── eslint-plugin-react-hooks
    └── eslint-plugin-react-refresh
```
