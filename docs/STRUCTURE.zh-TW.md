# 專案架構說明

[English](./STRUCTURE.md) | **繁體中文**

本文件說明專案的資料夾結構、命名規則，以及背後的設計決策。

---

## 目錄

- [整體架構](#整體架構)
- [核心目錄說明](#核心目錄說明)
- [SEO 分析流程](#seo-分析流程)
- [IPC 通訊模型](#ipc-通訊模型)
- [命名規則](#命名規則)
- [設計決策](#設計決策)

---

## 整體架構

```
web-vitals-inspector/
├── .github/workflows/                  # CI、發布與驗證工作流程
├── docs/                               # 專案文件
├── build/                              # Electron 建置資源
│   ├── afterSign.js                    # macOS 的 ad-hoc 程式碼簽章
│   ├── before-build.js                 # 缺少 .puppeteer-cache/ 時自動下載 Chrome
│   ├── entitlements.mac.plist          # macOS 權限設定 (JIT、可執行記憶體)
│   └── icon.{icns,ico,png}             # 應用程式圖示
├── resources/                          # 應用程式靜態資源 (圖示等)
├── scripts/stress/                     # 壓力測試用的模擬網站與 URL 產生器
├── src/
│   ├── main/                           # Electron 主行程
│   │   ├── index.ts                    # 應用程式進入點 — 視窗建立與生命週期
│   │   ├── ipc-handlers.ts             # 所有 IPC 頻道處理器
│   │   └── seo/                        # SEO 分析流程
│   │       ├── analyzer.ts             # Lighthouse + Puppeteer 元資料擷取
│   │       ├── chrome.ts               # Chrome 執行檔路徑 (開發與打包環境)
│   │       ├── crawler.ts              # URL 探索與去重
│   │       ├── i18n.ts                 # 雙語報告內容
│   │       ├── report-generator.ts     # Excel 報告產生器 (6 個工作表)
│   │       ├── stress-test.ts          # 無介面的壓力測試模式 (--stress-test)
│   │       ├── types.ts                # 共用 TypeScript 型別定義
│   │       └── url-checker.ts          # 檢查上傳清單與單一 URL 的 HTTP 狀態
│   ├── preload/
│   │   ├── index.ts                    # Context Bridge — 向 renderer 公開 API
│   │   └── index.d.ts                  # window.api 的 TypeScript 型別宣告
│   ├── renderer/
│   │   ├── index.html                  # HTML 進入點
│   │   └── src/
│   │       ├── App.tsx                 # 根元件 — 步驟式工作流程
│   │       ├── main.tsx                # React 進入點
│   │       ├── env.d.ts                # 環境型別宣告
│   │       ├── components/
│   │       │   ├── ThemeToggle.tsx     # 深色/淺色主題切換按鈕
│   │       │   └── HelpModal.tsx       # 應用程式內建說明對話框
│   │       ├── hooks/
│   │       │   └── useTheme.ts         # 主題管理 Custom Hook
│   │       ├── i18n/
│   │       │   └── index.ts            # UI 翻譯字串 (中文 / 英文)
│   │       └── styles/                 # 全域 CSS 樣式
│   └── shared/
│       └── ipc.ts                      # IPC 回傳型別與 URL 驗證
├── electron-builder.yml                # 發布打包設定 (asar: false，內含 Chrome)
├── .puppeteerrc.cjs                    # 指定 Puppeteer 將 Chrome 快取到 .puppeteer-cache/
├── .puppeteer-cache/                   # 本機 Chromium 下載目錄 (已列入 .gitignore；執行 npm install 時產生)
├── electron.vite.config.ts             # 三個行程共用的 Vite 建置設定
├── package.json
├── tsconfig.json                       # 基礎 TypeScript 設定
├── tsconfig.node.json                  # 主行程 + preload 的 tsconfig
├── tsconfig.web.json                   # renderer 的 tsconfig
└── README.md
```

---

## 核心目錄說明

### `/src/main` — Electron 主行程

**職責：** Node.js 環境；所有需要特權的操作都在這裡執行，包括檔案系統存取、原生對話框、透過 Puppeteer 控制的 Chrome，以及 Lighthouse 稽核。

**為什麼這樣設計：**
- Electron 的安全模型要求所有系統層級的工作都留在主行程
- 主行程不接觸 DOM；所有 UI 更新透過 IPC 事件傳送到 renderer

---

#### `index.ts` — 應用程式進入點

建立 `BrowserWindow`、設定帶有 preload 腳本的 `webPreferences`，並在 app ready 時註冊所有 IPC 處理器。

主要決策：
- `autoHideMenuBar: true` — 保持 UI 簡潔；按 `Alt` 鍵可顯示選單列
- `contextIsolation: true`、`nodeIntegration: false`、`sandbox: true` — renderer 無法存取 Node.js；preload 腳本只用到 `contextBridge` 與 `ipcRenderer`，在沙箱中也能運作
- 外部連結不論是開新視窗還是直接導覽，都會透過 `shell.openExternal` 在預設瀏覽器開啟，而且只接受 `http(s)` URL；應用程式視窗本身不會被導離
- 除非 `NODE_OPTIONS` 已經設定 heap 大小，否則啟動時會加上 `--max-old-space-size=16384 --expose-gc`，讓長時間任務有足夠的 heap，分析器也能主動觸發 GC
- 以 `--stress-test` 參數啟動時，會執行無介面的壓力測試，不開啟視窗

---

#### `ipc-handlers.ts` — IPC 頻道註冊中心

**職責：** 定義並註冊每個 `ipcMain.handle` 頻道。renderer 與主行程之間的所有通訊都經過這裡。

**頻道一覽：**

| 頻道 | 方向 | 說明 |
|------|------|------|
| `seo:start-crawl` | Renderer → Main | 爬取網站並回傳發現的 URL |
| `seo:parse-urls-file` | Renderer → Main | 開啟原生檔案對話框並解析 `.txt` URL 清單 (最大 5 MB、10,000 個 URL) |
| `seo:start-analysis` | Renderer → Main | URL 若不是來自本次爬取，先檢查 HTTP 狀態，再執行 Lighthouse + Puppeteer |
| `seo:save-report` | Renderer → Main | 開啟儲存對話框並寫入 `.xlsx` 檔案 |
| `seo:download-urls` | Renderer → Main | 將爬取的 URL 清單儲存為 `.txt` |
| `seo:abort` | Renderer → Main | 發出中止目前操作的訊號 |
| `seo:progress` | Main → Renderer | 爬取/分析期間的即時進度事件 |

**共用狀態：**
模組層級變數 (`lastCrawlUrlStatus`、`lastAnalysisResults` 等) 會在多步驟流程中累積資料，避免透過 IPC 來回傳送大量資料。

---

### `/src/main/seo` — SEO 分析流程

核心業務邏輯分成以下幾個職責明確的模組：

---

#### `types.ts` — 共用型別定義

整個流程中所有資料結構的唯一來源。主要型別：

| 型別 | 說明 |
|------|------|
| `CrawlResult` | URL 探索的輸出：`seoUrls`、`allUrls`、`urlStatusData` |
| `UrlStatusEntry` | 每個 URL 的 HTTP 狀態、重新導向目標和分類標籤 |
| `AnalysisResult` | 合併後的輸出：Lighthouse `lhr`、Puppeteer `meta` 和 `tech` 檢查 |
| `LhrSlim` | 完整 Lighthouse 報告的輕量子集 |
| `SeoMeta` | 從頁面擷取的完整 SEO 元資料 |
| `TechChecks` | HTTPS、robots.txt 和 Sitemap 可用性旗標 |
| `Locale` | `'en' \| 'zh'` — 控制報告語言 |

---

#### `crawler.ts` — URL 探索

**職責：** 探索指定根網域的所有可爬取 URL，判斷是否與 SEO 相關、檢查 HTTP 狀態，並回傳去重後的清單。

**探索來源 (依序)：**
1. XML Sitemap 候選路徑 (`/sitemap.xml`、`/sitemap_index.xml`、`/wp-sitemap.xml` 等)，巢狀的 Sitemap 索引最多往下追 4 層
2. Wayback Machine CDX API (歷史 URL 快照)，與 Sitemap 同時抓取
3. 搜尋引擎查詢 (Google/Bing `site:` 運算子，透過 Puppeteer 擷取)
4. Puppeteer 遞迴連結擷取，一次 3 個頁面，最多 10,000 頁

**URL 過濾：**
- 使用 `ParamAnalyzer` 去除雜訊查詢參數 (UTM、追蹤 ID、Session Token)
- 保留有意義的參數 (`category`、`page`、`id`、`slug` 等)
- 排除靜態資源、管理路徑、驗證路徑、API 端點和 WordPress 內部路徑
- 偵測並跳過登入牆，避免爬取需要登入的內容

**輸出：**
- `seoUrls` — 適合 Lighthouse 稽核的頁面 (HTML 頁面，不含靜態資源與管理頁面)
- `allUrls` — 每個發現的 URL，包含非 HTML 內容

---

#### `analyzer.ts` — Lighthouse 與 Puppeteer 分析

**職責：** 對每個 URL 執行 Lighthouse 稽核，並透過 Puppeteer 擷取 SEO 元資料，再合併結果。

**Lighthouse 執行：**
- 以動態 `import()` 載入 Lighthouse (Lighthouse 13 只提供 ESM)，在 Electron 內建的 Node.js 中呼叫它的 Node API
- 稽核在 3 個 headless Chrome 組成的池中執行，Lighthouse 直接連到各個 Chrome 的遠端除錯埠
- 所有 Lighthouse 稽核共用一個佇列，同一時間只跑一個；其他 worker 在這段時間擷取元資料
- 每次嘗試的逾時為 150 秒；每個 URL 最多嘗試 3 次，間隔分別為 3 秒與 6 秒
- 嘗試失敗的 Chrome 會被回收，每個 Chrome 完成 25 次稽核後也會回收：連同子行程強制結束，再啟動新的 Chrome
- 每次嘗試前，若主行程的 heap 用量達到上限的 80% 就先暫停，降到 60% 以下才繼續
- 只保留報告的精簡版本 (`LhrSlim`)，完整報告 (常見 5–15 MB) 立即清除
- 設定 headless Chrome 使用 `--no-sandbox` 和 `--disable-gpu`，以相容伺服器環境

**Puppeteer 元資料擷取 (`getSEOData`)：**
- 每頁擷取 20+ 個元資料欄位 (標題、描述、Canonical、OG 標籤、hreflang、Schema 類型等)
- 使用一個與 Lighthouse 池分開的共用瀏覽器，沒有回應時會自動重新啟動
- 頁面逾時設為 60 秒，避免被慢速網站卡住

**技術檢查 (`getTechChecks`)：**
- HTTPS — URL 是否使用 `https://`
- `robots.txt` — 對 `/robots.txt` 發出 `HEAD` 請求，狀態碼低於 400 即通過
- Sitemap — 對 `/sitemap.xml` 發出 `HEAD` 請求，狀態碼低於 400 即通過

---

#### `chrome.ts` — Chrome 執行檔

**職責：** 為所有需要啟動 Chrome 的模組找出執行檔。開發環境使用 `puppeteer.executablePath()`，會依照 `.puppeteerrc.cjs` 的設定；打包後的應用程式會在 `resources/puppeteer-cache/` 尋找透過 `extraResources` 打包的 Chrome，找不到時改用系統安裝的 Chrome。

---

#### `url-checker.ts` — URL 狀態檢查

**職責：** 上傳的清單與單一 URL 不經過爬蟲，因此由這個模組用 Puppeteer 逐一載入 (一次 5 個、逾時 15 秒、最多重試 2 次)，記錄 HTTP 狀態與重新導向目標，供 URL 狀態工作表使用。

---

#### `stress-test.ts` — 壓力測試模式

**職責：** 應用程式以 `--stress-test` 啟動時，不開啟介面直接執行分析器。它會讀取 URL 檔案、分段分析，每段完成後寫入 checkpoint 讓 `--resume` 可以接續，最後輸出 JSON 與 Markdown 報告。

---

#### `report-generator.ts` — Excel 報告

**職責：** 使用 ExcelJS 將所有分析資料組裝成含有 6 個工作表的 `.xlsx` 活頁簿。

**工作表一覽：**

| # | 工作表 | 內容 |
|---|--------|------|
| 1 | URL 狀態 | 每個爬取的 URL，含 HTTP 狀態碼、重新導向目標和分類標籤 |
| 2 | 主管摘要 | 單頁概覽：總數、P0–P3 問題數、平均分數與前 5 大問題 |
| 3 | 高頻問題 | 最常出現的問題 (最多 20 個) 及其商業影響 |
| 4 | 問題明細 | 完整的逐頁問題清單，含優先度 (P0–P3) 與建議修正方式 |
| 5 | 每頁數據 | 完整的逐頁資料：所有 Lighthouse 分數、CWV 指標和 SEO 欄位 |
| 6 | 術語解釋 | 所有欄位、指標與優先度的定義 |

**優先度分類：**

| 優先度 | 類別 | 範例 |
|--------|------|------|
| P0 | 索引問題 | Lighthouse 無法稽核該頁、缺少標題或 Canonical、設有 `noindex` 或全頁 `nofollow` |
| P1 | 技術問題 | 無 HTTPS、缺少 `robots.txt` 或 `sitemap.xml`、缺少 viewport、Lighthouse 中得分為 0 的項目與關鍵 SEO 項目 |
| P2 | 頁面問題 | 缺少描述、H1 或 H2、標題/描述長度、多個 H1、圖片缺少 alt、內容過少、標題/描述重複、Lighthouse 中得分低於 50 的項目 |
| P3 | 進階 | 缺少 Schema、OG 標籤、`lang` 或 hreflang、沒有內部連結、其他 Lighthouse 警告 |

---

#### `i18n.ts` — 報告翻譯

**職責：** 提供 Excel 報告的所有雙語字串，包括工作表名稱、欄位標頭、標籤、解決方案文字、術語解釋條目等。

所有匯出函式接受 `Locale` 參數 (`'en'` 或 `'zh'`) 並回傳對應字串，讓報告產生器保持簡潔，不必在程式中夾雜翻譯邏輯。

---

### `/src/preload` — Context Bridge

**職責：** 透過 Electron 的 `contextBridge`，安全地向 renderer 行程公開有型別的 `window.api` 物件。

**為什麼這樣設計：**
- `contextBridge` 防止 renderer 程式碼直接存取 Node.js API
- API 刻意保持精簡，只包含 UI 實際需要的 7 個頻道
- `onProgress` 函式回傳清理函式，正確移除 IPC 監聽器，防止記憶體洩漏

**公開的 API：**

```typescript
window.api = {
  startCrawl(rootUrl: string, locale?: 'en' | 'zh'): Promise<{ seoUrls: string[]; allUrls: string[] }>
  parseUrlsFile(): Promise<ParseUrlsFileResult>
  startAnalysis(urls: string[]): Promise<unknown[]>
  saveReport(locale: 'en' | 'zh'): Promise<SaveReportResult>
  downloadUrls(type: 'seo' | 'all'): Promise<DownloadUrlsResult>
  abort(): Promise<boolean>
  onProgress(callback: (data: Record<string, unknown>) => void): () => void
}
```

回傳型別定義在 `src/shared/ipc.ts`，主行程、preload 與 renderer 共用同一份。

---

### `/src/renderer` — React 前端

**職責：** 使用者看到的應用程式介面，在 Chromium renderer 行程中執行，無法直接存取 Node.js。

---

#### `App.tsx` — 步驟式工作流程

整個應用程式 UI 是單一元件，引導使用者依序完成 5 個步驟：

```
input → urls → settings → running → done
```

| 步驟 | 說明 |
|------|------|
| `input` | 選擇分析模式 (爬取、單一或上傳) 並輸入 URL |
| `urls` | 檢視找到的 URL、下載清單並確認選擇 |
| `settings` | 選擇報告語言 (中/英) 並檢視分析摘要 |
| `running` | 即時進度紀錄，可隨時中止 |
| `done` | 儲存報告按鈕、結果摘要、工作表內容說明 |

**狀態管理：** 所有狀態透過 `useState` 存放在 `App.tsx` 中。不使用外部狀態管理函式庫，因為流程簡單且是線性的，把狀態放在根元件就夠了。

---

#### `components/ThemeToggle.tsx`

單一按鈕元件，呼叫 `useTheme().toggle()`。依目前主題顯示太陽或月亮圖示。

---

#### `components/HelpModal.tsx`

使用者點擊說明按鈕時顯示的對話框，說明 3 種輸入模式與 `.txt` 檔案格式，所有文字都透過 `t()` 翻譯。

---

#### `hooks/useTheme.ts`

Custom Hook，功能如下：
1. 從 `localStorage` 讀取初始主題 (以 `prefers-color-scheme` 為備用)
2. 主題變更時在 `<html>` 上套用 `dark` class
3. 把選擇以 `wvi-theme` 為鍵儲存到 `localStorage`

---

#### `i18n/index.ts`

以簡單的鍵值物件存放所有 UI 字串，支援 `'en'` 與 `'zh'`。UI 字串不多也很少變動，用一般物件就夠了，不需要外部 i18n 函式庫。

---

## SEO 分析流程

完整的端對端流程：

```
使用者輸入
    │
    ▼
[爬蟲模組]
    ├── 讀取 XML Sitemap 候選路徑
    ├── 查詢 Wayback Machine CDX API
    ├── 擷取搜尋引擎「site:」結果
    └── Puppeteer 遞迴連結擷取
    │
    ▼
URL 去重與過濾
    ├── 去除雜訊參數 (UTM、追蹤 Token)
    ├── 保留有意義的參數 (category、page、id、slug)
    ├── 排除資源、管理路徑、驗證路徑、API 端點
    └── 檢查每個 URL 的 HTTP 狀態
    │
    ▼
[分析器模組] — 3 個 worker；1,000 個以上的 URL 每 200 個分成一段
    ├── Lighthouse Node API (使用 Chrome 池) → LhrSlim
    ├── Puppeteer 頁面評估 → SeoMeta
    └── HEAD 請求 → TechChecks
    │
    ▼
[報告產生器]
    └── ExcelJS 活頁簿 → 6 個工作表的 .xlsx 檔案
```

上傳的清單與單一 URL 不經過爬蟲，由 `url-checker.ts` 在分析前記錄 HTTP 狀態與重新導向。

---

## IPC 通訊模型

```
Renderer (React)
    │  window.api.startCrawl(url)
    │  window.api.onProgress(callback)      ◄─── seo:progress 事件
    ▼
Preload (Context Bridge)
    │  ipcRenderer.invoke / ipcRenderer.on
    ▼
主行程 (ipc-handlers.ts)
    │
    ├── crawlUrls()                 [crawler.ts]
    ├── analyzeUrls()               [analyzer.ts]
    └── generateExcelReport()       [report-generator.ts]
```

renderer 從不接觸檔案系統，也不會啟動行程。所有需要特權的工作都在 `ipc-handlers.ts` 處理，再交給 SEO 流程模組。

---

## 命名規則

### 檔案
- **主行程與 preload：** kebab-case (`ipc-handlers.ts`、`report-generator.ts`)
- **React 元件：** PascalCase (`ThemeToggle.tsx`、`HelpModal.tsx`)
- **Hooks：** camelCase 加 `use` 前綴 (`useTheme.ts`)
- **工具 / 模組：** kebab-case (`report-generator.ts`、`types.ts`)

### TypeScript
- **介面與型別：** PascalCase (`AnalysisResult`、`SeoMeta`)
- **聯合型別：** PascalCase (`Locale`、`UILocale`、`Mode`、`Step`)
- **常數：** SCREAMING_SNAKE_CASE (`EXCLUDE_EXTENSIONS`、`NOISE_PARAMS`、`LH_RETRY`)
- **函式：** camelCase (`analyzeUrls`、`generateExcelReport`)

---

## 設計決策

### 為什麼選擇 Electron？
應用程式要透過 Puppeteer 控制多個 Chrome，並在 Node.js 中執行 Lighthouse，這些在網頁應用程式裡做不到。Electron 把這些包成桌面應用程式，提供原生檔案對話框與檔案系統存取，使用者不必操作命令列，一套程式碼也能同時支援 Windows 與 macOS。

### 為什麼選擇 electron-vite？
`electron-vite` 以 Vite 為基礎，用一個設定檔處理 Electron 的三種行程 (main、preload、renderer)，開發期間為 renderer 提供快速的 HMR，不需要自訂 webpack 設定。

### 為什麼使用 Lighthouse Node API 而非 CLI？
Lighthouse CLI 本身是 Node.js 腳本，要另外啟動它，使用者的 PATH 裡就必須有獨立安裝的 `node`。沒有安裝 Node.js 的電腦上，每次稽核都會在沒有任何錯誤訊息的情況下失敗。Node API 直接在 Electron 內建的 Node.js 中執行，Lighthouse 也能連到 Chrome 池裡的 Chrome，不必自己再啟動一個。

### 為什麼不使用 Redux / Zustand？
應用程式的流程是簡單的線性狀態機 (5 個步驟)，所有狀態都放在 `App.tsx`。這麼單純的流程，引入狀態管理函式庫只會增加不必要的複雜度。

### 為什麼選擇 ExcelJS？
ExcelJS 能完整控制儲存格格式、顏色、框線、欄寬與多個工作表，這些都是有樣式的報告需要的功能。`xlsx` / `SheetJS` 等函式庫的開源版本，樣式 API 較弱。
