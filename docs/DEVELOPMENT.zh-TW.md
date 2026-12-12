# 開發指南

[English](./DEVELOPMENT.md) | **繁體中文**

本文件說明專案的開發環境設定、開發規範與疑難排解。

---

## 目錄

- [環境需求](#環境需求)
- [快速開始](#快速開始)
- [專案指令](#專案指令)
- [開發流程](#開發流程)
- [開發規範](#開發規範)
- [打包發布](#打包發布)
- [疑難排解](#疑難排解)

---

## 環境需求

### 必要工具

| 工具 | 版本 | 備註 |
|------|------|------|
| Node.js | 20.19+ 或 22.12+ | Vite 7 與 electron-vite 5 所需；執行時 Electron 使用內建的 Node.js |
| npm | >= 10.0.0 | 與 Node.js 一起安裝 |
| Git | >= 2.0.0 | 版本控制 |

### 推薦的 VS Code 擴充功能

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

### 系統函式庫

Puppeteer 在 `npm install` 時會自動下載 Chromium。在 Linux 上，可能需要額外的系統函式庫：

```bash
# Debian / Ubuntu
sudo apt-get install -y \
  libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 \
  libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 \
  libxrandr2 libgbm1 libasound2
```

---

## 快速開始

### 1. Clone 專案

```bash
git clone https://github.com/Charmying/web-vitals-inspector.git
cd web-vitals-inspector
```

### 2. 安裝依賴

```bash
npm install
```

> 此步驟安裝所有套件，**並**透過 `postinstall` 觸發 `electron-builder install-app-deps`，下載平台原生 Electron 執行檔並重新建置原生模組。

### 3. 啟動開發模式

```bash
npm run dev
```

App 會以開發模式自動啟動，並使用 `electron-vite` 的 HMR：`src/renderer/` 的變更即時反映；`src/main/` 或 `src/preload/` 的變更需重新啟動開發指令。

### 4. 驗證環境

確認視窗開啟後：
- ✅ UI 以選擇的語言正常顯示
- ✅ 主題按鈕可以切換深色與淺色
- ✅ 說明對話框可正常開關
- ✅ URL 輸入框和模式選擇器可正常互動

---

## 專案指令

| 指令 | 說明 |
|------|------|
| `npm run dev` | 以開發模式啟動 Electron 應用程式 (含 HMR) |
| `npm run build` | 執行型別檢查，然後建置三個行程 (main、preload、renderer) |
| `npm run typecheck` | 對 `node` 和 `web` 設定執行 `tsc --noEmit` |
| `npm run typecheck:node` | 型別檢查主行程 + preload |
| `npm run typecheck:web` | 型別檢查 renderer |
| `npm run lint` | 對整個專案執行 ESLint |
| `npm run start` | 預覽上次的正式版建置 |
| `npm run build:unpack` | 建置但不產生安裝檔 (方便除錯) |
| `npm run build:win` | 建置 Windows 安裝程式 (`.exe`，NSIS) |
| `npm run build:mac` | 建置 macOS 磁碟映像 (`.dmg`，需 macOS 主機) |
| `npm run build:linux` | 建置 Linux 套件 (AppImage、snap、deb) |
| `npm run stress:mock-site` | 啟動壓力測試用的本機 mock 網站 |
| `npm run stress:prepare-urls` | 產生 320 個本機 URL，用於 300+ URL 壓力測試 |
| `npm run stress:prepare-urls:1200` | 產生 1,200 個本機 URL，用於大量 URL 的穩定性測試 |
| `npm run stress:analyzer -- --urls-file=...` | 執行分析器壓力測試並輸出 JSON/Markdown 報告 |
| `npm run stress:analyzer:resume -- --urls-file=...` | 壓力測試中斷後從 checkpoint 續跑 |

---

## 開發流程

### 日常流程

```bash
# 1. 拉取最新變更
git pull origin master

# 2. 安裝新的依賴 (如果有)
npm install

# 3. 啟動開發模式
npm run dev

# 4. 完成後，提交前執行 lint
npm run lint

# 5. 型別檢查
npm run typecheck

# 6. 提交
git add .
git commit -m "feat: 描述變更內容"
git push
```

### Git 分支策略

```
master                  # 隨時可發布的程式碼
  ├─ feature/xxx        # 新功能開發
  ├─ fix/xxx            # 錯誤修復
  └─ docs/xxx           # 文件更新
```

### Commit 訊息規範

格式：`<type>: <description>`

| 類型 | 適用時機 |
|------|---------|
| `feat` | 新功能或功能改進 |
| `fix` | 錯誤修復 |
| `docs` | 僅文件變更 |
| `refactor` | 不是新功能也不是修正的程式碼變更 |
| `perf` | 效能改善 |
| `build` | 建置或打包相關變更 |
| `style` | 只調整格式，不改邏輯 |
| `chore` | 依賴更新、設定變更 |

```bash
# 好的範例
feat: 在分析步驟新增中止按鈕
fix: 移除上傳 URL 清單開頭的 UTF-8 BOM
docs: 在 DEVELOPMENT.md 新增疑難排解章節
chore: 更新 Puppeteer 至 24.x

# 不好的範例
Update code
Fix bug
WIP
```

---

## 開發規範

### TypeScript

```typescript
// ✅ 函式簽章使用明確型別
async function analyzeUrl(url: string): Promise<AnalysisResult> { ... }

// ✅ 物件結構使用 interface
interface CrawlOptions {
  maxDepth: number
  timeout: number
}

// ✅ 優先使用 union type，而不是 enum
type Locale = 'en' | 'zh'
type Step = 'input' | 'urls' | 'settings' | 'running' | 'done'

// ✅ 使用可選串連與空值合併運算子
const title = meta?.title ?? ''

// ❌ 避免使用 `any`
const data: any = {}       // 不好
const data: unknown = {}   // 好，再用型別守衛縮小型別
```

### React 元件

```typescript
// ✅ 為 props 定義型別
interface Props {
  locale: UILocale
  onClose: () => void
}

// ✅ 使用具名匯出 (不使用預設匯出)
export function HelpModal({ locale, onClose }: Props): React.JSX.Element {
  return ( ... )
}

// ✅ 元件保持專注，只負責一件事
// ✅ 把狀態提升到最近的共同父元件 (App.tsx)
// ✅ 以 props 傳遞的事件處理函式使用 useCallback
```

### IPC 處理器

```typescript
// ✅ 每個處理器必須在 ipc-handlers.ts 中註冊
// ✅ 使用 ipcMain.handle (不用 ipcMain.on) 處理請求/回應模式
// ✅ 回傳可序列化的純值，不要回傳 class 實例或函式
// ✅ 處理器保持精簡，邏輯交給 seo/ 模組
ipcMain.handle('seo:start-crawl', async (event, rootUrl: string) => {
  // 在邊界驗證輸入
  // 交給領域模組處理
  // 回傳可序列化的結果
})
```

### 新增 IPC 頻道

1. 在 `src/main/ipc-handlers.ts` 新增頻道處理器
2. 在 `src/preload/index.ts` 新增呼叫函式
3. 更新 `src/preload/index.d.ts` 中的型別宣告，與主行程共用的回傳型別則放在 `src/shared/ipc.ts`
4. 從 renderer 呼叫 `window.api.<newMethod>()`

### Tailwind CSS / 樣式

此專案使用 Tailwind CSS v4。class 直接寫在 JSX 中，全域樣式放在 `src/renderer/src/styles/`。

```tsx
// ✅ 直接使用 Tailwind 的 utility class
<button className="rounded-md bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
  送出
</button>

// ✅ 主題使用 CSS 變數 (定義在 `styles/index.css`)
// ✅ `<html>` 上的 `dark` class 觸發深色模式
```

---

## 打包發布

### 前置條件

- macOS 建置需要 macOS 主機
- Windows 建置可在 Windows 或 CI 上進行
- Linux 建置可在 Linux 上進行，目前沒有 CI 工作流程會建置 Linux 版本
- macOS 版本由 `build/afterSign.js` 加上免費的 ad-hoc 簽章；沒有 Developer ID 簽章與公證，Windows 版本也未簽章
- **建置時需要 Chrome。** 若 `.puppeteer-cache/` 不存在，`build/before-build.js` (`electron-builder` 的 `beforeBuild` hook) 會在打包前自動執行 `npx puppeteer browsers install chrome`，無需手動操作。

### 建置輸出

執行建置指令後，產出會放在 `dist/`：

```
dist/
├── win-unpacked/                           # 未打包的 Windows 應用程式
├── web-vitals-inspector-1.0.0-setup.exe    # Windows 安裝程式
├── web-vitals-inspector-1.0.0-<arch>.dmg   # macOS 磁碟映像 (arm64 或 x64)
└── web-vitals-inspector-1.0.0.AppImage     # Linux AppImage
```

### 設定說明

發布設定位於 `electron-builder.yml`，主要設定如下：

| 設定 | 值 | 備註 |
|------|-----|------|
| `appId` | `com.webvitalsinspector.app` | 同時在 `src/main/index.ts` 設為 Windows 的 AppUserModelID |
| `productName` | `Web Vitals Inspector` | 顯示在作業系統的安裝對話框 |
| `asar` | `false` | 讓 Lighthouse 在執行時能從 `node_modules` 載入自己的模組 |
| `extraResources` | `.puppeteer-cache` → `puppeteer-cache` | 將 Chrome 打包進 App |
| `beforeBuild` / `afterSign` | `build/before-build.js` / `build/afterSign.js` | 缺少 Chrome 時自動下載；為 macOS App 加上 ad-hoc 簽章 |
| `nsis.createDesktopShortcut` | `always` | 僅限 Windows |

### 執行時期的外部依賴

`puppeteer`、`lighthouse`、`exceljs` 與 `axios` 不會被打包進主行程的建置結果。`electron.vite.config.ts` 的 `rollupOptions.external` 讓它們在執行時才載入，加上 `asar: false`，它們會以一般的 `node_modules` 形式放在打包後的 App 裡。

Lighthouse 13 只提供 ESM，所以分析器以動態 `import()` 載入它。設定中的 `dynamicImportInCjs: true` 讓這個呼叫維持原生的 `import()`；如果被轉成 `require()`，會拋出 `ERR_REQUIRE_ESM`，所有分數都會變成 N/A。

### 透過 GitHub Actions 自動發布

推送 semver tag 即可觸發 `release.yml` 工作流程，自動建置 Windows 與 macOS 安裝檔並發布 GitHub Release：

```bash
git tag v1.2.3
git push origin v1.2.3
```

工作流程會快取 Puppeteer 的 Chrome 執行檔 (以 `.puppeteerrc.cjs` + `package-lock.json` 作為快取鍵)，加快建置速度。

也可以透過 `workflow_dispatch` 手動發布：
- 到 Actions 執行 `Build and Release`
- 輸入 `version` (例如 `1.2.3`，workflow 會自動轉成 `v1.2.3`)

### Verification 工作流程 (macOS 與 300+ URL 壓力測試)

手動執行 `Verification` workflow，會一次完成以下檢查並保留 artifacts：
- 在 macOS 執行 `npm run build:mac`
- 掛載 DMG、確認 `.app` 存在，並執行 `codesign --verify`
- 在 Windows 以 320 個 URL 進行壓力測試
- 上傳壓力測試報告 (`reports/stress/*.json` 與 `*.md`)

若要在 CI 驗證大量 URL 的情境，可在手動執行 `Verification` 時設定 `stress_url_count`：
- 例如設為 `1200`，測試 1,000+ 個 URL 的執行
- workflow 會依輸入數量產生 URL，並分段執行壓力測試

### 本機 1,000+ 個 URL 的穩定性測試

建議指令 (Windows)：

```bash
# 終端機 A
npm run stress:mock-site

# 終端機 B
npm run stress:prepare-urls -- --count=1200
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# 若中斷，從 checkpoint 續跑
npm run stress:analyzer:resume -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# 從頭開始 (清除 checkpoint)
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200 --clear-checkpoint
```

#### Checkpoint 行為

- 每個分段完成後都會更新 `reports/stress/<label>.checkpoint.json`。
- 續跑模式 (`--resume`) 只會略過 Lighthouse 成功完成的 URL，未成功的 URL 仍會在後續續跑中重試。
- 使用 `--clear-checkpoint` 清除 checkpoint，以同一個標籤從頭開始。
- 壓力測試報告會明確區分 `processed`、`successful` 與 `failed` URL，避免部分失敗被誤判為成功。

#### Mock Site 測試夾具

- `npm run stress:mock-site` 會為任何正整數頁碼提供動態 `/page/<n>` 路由。
- `STRESS_MOCK_PAGES` 只控制 sitemap 的長度，不影響路由是否有效。
- 因此即使產生 1,000 個以上的 URL，也不會測到 404 頁面而讓結果失真。

#### Chrome 池架構

分析器使用 **固定 3 個 Chrome 實例的池**，在 1,000+ 個 URL 的執行中限制記憶體成長。主要參數依實測調整：

| 參數 | 數值 | 原因 |
|------|------|------|
| `PARALLEL_WORKERS` | 3 | 權衡吞吐量與記憶體；3× Lighthouse Chrome + 1× 元資料 Chrome = 16 GB 主機上的最佳設定 |
| `RECYCLE_AFTER_USES` | 25 | Chrome 內的 V8 堆積會累積頁面垃圾；每 25 次就回收，可避免堆積碎片無限制成長 |
| `PAUSE_HEAP_FRACTION` | 0.80 | 當 Node.js 堆積超過 `--max-old-space-size` 上限的 80% 時，先暫停取用新的 URL 並觸發 GC |
| `RESUME_HEAP_FRACTION` | 0.60 | 堆積降到 60% 以下時繼續取用 |
| 分析分段大小 | 200 (1,000 個以上的 URL) | 每個分段結束後的 GC 可回收每個 5–15 MB 的 LHR 物件；每段 200 個 URL 讓記憶體峰值維持在 1.5 GB 以下 |

**記憶體回收流程：**
1. 若堆積 ≥ 80%，池在分配 Chrome 之前會先呼叫 `waitForMemoryBudget()`。
2. LHR (Lighthouse 報告) 物件在擷取精簡資料後立即捨棄 (每個 LHR 可達 5–15 MB)。
3. 每處理 `PARALLEL_WORKERS` 個 URL，以及每個分段完成後，都會觸發 GC。
4. Chrome 實例達到 `RECYCLE_AFTER_USES` (25 次) 或稽核失敗時，會在作業系統層級強制結束整個行程樹 (不等待正常關閉)，確保不留下孤兒子行程。

---

## 疑難排解

### `npm install` 下載 Electron 執行檔失敗

在網路緩慢或受限的環境中，下載 Electron 執行檔可能會失敗。

```bash
# 使用鏡像站 (中國大陸)
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ npm install

# 或永久寫入 .npmrc
echo "electron_mirror=https://npmmirror.com/mirrors/electron/" >> .npmrc
```

### Puppeteer 找不到 Chrome

此專案透過 `.puppeteerrc.cjs` 設定 Puppeteer，把 Chromium 下載到專案內的 `.puppeteer-cache/`，而不是預設的 `~/.cache/puppeteer`，讓打包後的 App 能透過 `extraResources` 一併包含這個執行檔。

```bash
# 將 Chromium 下載到 .puppeteer-cache/ (clone 後執行一次即可)
npm install

# 若仍找不到 Chromium，強制重新下載
npx puppeteer browsers install chrome
```

> **注意：** `.puppeteer-cache/` 已列入 `.gitignore`，每位開發者 clone 後都必須先執行 `npm install` 產生這個目錄，才能建置或打包。

若在沙箱環境中執行，Puppeteer 的啟動參數已包含 `--no-sandbox`，不需另外加上。

### Lighthouse 分數全部是 N/A

分析器以動態 `import()` 載入 Lighthouse。載入失敗時，終端機會出現 `[analyzer] Failed to load Lighthouse`，所有 URL 都不會有分數。

```bash
# 確認 Lighthouse 已安裝
npm ls lighthouse

# 若沒有安裝，重新安裝依賴
npm install
```

也請確認 `electron.vite.config.ts` 中的 `dynamicImportInCjs` 仍為 `true`。

### 拉取後出現型別錯誤

```bash
# 清除 TypeScript 快取並重新檢查
npx tsc --build --clean
npm run typecheck
```

### 開發模式下視窗沒有開啟

```bash
# 終止任何卡住的 Electron 行程
# Windows
taskkill /f /im electron.exe

# macOS / Linux
pkill -f electron

# 然後重新啟動
npm run dev
```

### Excel 報告是空的或已損毀

這通常表示分析步驟已完成但沒有儲存 `AnalysisResult` 資料。`seo:start-analysis` 處理器在主行程執行，錯誤會印在執行 `npm run dev` 的終端機 (找 `[ipc]` 與 `[analyzer]` 開頭的訊息)，不會出現在視窗的開發者工具。

### 更新依賴後 ESLint 顯示大量錯誤

```bash
# 清除 ESLint 快取
# macOS / Linux
rm .eslintcache

# Windows
del .eslintcache

npm run lint
```
