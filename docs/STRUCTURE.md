# Project Architecture

**English** | [繁體中文](./STRUCTURE.zh-TW.md)

This document explains the project's folder structure, naming conventions, and the design decisions behind them.

---

## Table of Contents

- [Overall Architecture](#overall-architecture)
- [Core Directory Descriptions](#core-directory-descriptions)
- [SEO Analysis Pipeline](#seo-analysis-pipeline)
- [IPC Communication Model](#ipc-communication-model)
- [Naming Conventions](#naming-conventions)
- [Design Decisions](#design-decisions)

---

## Overall Architecture

```
web-vitals-inspector/
├── .github/workflows/                  # CI, release, and verification workflows
├── docs/                               # Project documentation
├── build/                              # Electron build resources
│   ├── afterSign.js                    # Ad-hoc code signing on macOS
│   ├── before-build.js                 # Downloads Chrome if .puppeteer-cache/ is missing
│   ├── entitlements.mac.plist          # macOS entitlements (JIT, executable memory)
│   └── icon.{icns,ico,png}             # App icons
├── resources/                          # App static assets (icons, etc.)
├── scripts/stress/                     # Mock site and URL generator for stress tests
├── src/
│   ├── main/                           # Electron main process
│   │   ├── index.ts                    # App entry — window creation & lifecycle
│   │   ├── ipc-handlers.ts             # All IPC channel handlers
│   │   └── seo/                        # SEO analysis pipeline
│   │       ├── analyzer.ts             # Lighthouse + Puppeteer metadata extraction
│   │       ├── chrome.ts               # Chrome executable path (dev and packaged)
│   │       ├── crawler.ts              # URL discovery & deduplication
│   │       ├── i18n.ts                 # Bilingual report content
│   │       ├── report-generator.ts     # Excel report generation (6 sheets)
│   │       ├── stress-test.ts          # Headless stress-test mode (--stress-test)
│   │       ├── types.ts                # Shared TypeScript type definitions
│   │       └── url-checker.ts          # HTTP status checks for uploaded and single URLs
│   ├── preload/
│   │   ├── index.ts                    # Context bridge — exposes API to renderer
│   │   └── index.d.ts                  # TypeScript declarations for window.api
│   ├── renderer/
│   │   ├── index.html                  # HTML entry point
│   │   └── src/
│   │       ├── App.tsx                 # Root component — step-based workflow
│   │       ├── main.tsx                # React entry point
│   │       ├── env.d.ts                # Environment type declarations
│   │       ├── components/
│   │       │   ├── ThemeToggle.tsx     # Dark/light theme toggle button
│   │       │   └── HelpModal.tsx       # In-app help dialog
│   │       ├── hooks/
│   │       │   └── useTheme.ts         # Custom hook for theme management
│   │       ├── i18n/
│   │       │   └── index.ts            # UI translation strings (EN / ZH)
│   │       └── styles/                 # Global CSS styles
│   └── shared/
│       └── ipc.ts                      # IPC result types and URL validation
├── electron-builder.yml                # Distribution packaging config (asar: false, bundles Chrome)
├── .puppeteerrc.cjs                    # Directs Puppeteer to cache Chrome in .puppeteer-cache/
├── .puppeteer-cache/                   # Local Chromium download (gitignored; populated by npm install)
├── electron.vite.config.ts             # Vite build config for all 3 processes
├── package.json
├── tsconfig.json                       # Base TypeScript config
├── tsconfig.node.json                  # tsconfig for main + preload
├── tsconfig.web.json                   # tsconfig for renderer
└── README.md
```

---

## Core Directory Descriptions

### `/src/main` — Electron Main Process

**Responsibility:** Node.js environment; all privileged operations run here — filesystem access, native dialogs, Chrome instances driven by Puppeteer, and Lighthouse audits.

**Why this design:**
- Electron's security model requires all system-level work to stay in the main process
- The main process never touches the DOM; all UI updates are sent to the renderer via IPC events

---

#### `index.ts` — Application Entry Point

Creates the `BrowserWindow`, configures `webPreferences` with a preload script, and registers all IPC handlers on app ready.

Key decisions:
- `autoHideMenuBar: true` — Keeps the UI clean; the menu bar is accessible by pressing `Alt`
- `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true` — The renderer has no Node.js access; the preload script only needs `contextBridge` and `ipcRenderer`, which work in a sandboxed preload
- External links, whether opened in a new window or by navigating, go to the default browser via `shell.openExternal`, and only for `http(s)` URLs; the app window itself never navigates away
- Unless `NODE_OPTIONS` already sets a heap size, the app starts V8 with `--max-old-space-size=16384 --expose-gc`, which gives long runs heap headroom and lets the analyzer trigger GC
- Starting the app with `--stress-test` runs the headless stress test instead of opening a window

---

#### `ipc-handlers.ts` — IPC Channel Registry

**Responsibility:** Define and register every `ipcMain.handle` channel. It is the single control point for all communication between the renderer and main processes.

**Channels:**

| Channel | Direction | Description |
|---------|-----------|-------------|
| `seo:start-crawl` | Renderer → Main | Crawl a website and return discovered URLs |
| `seo:parse-urls-file` | Renderer → Main | Open a native file dialog and parse a `.txt` URL list (up to 5 MB and 10,000 URLs) |
| `seo:start-analysis` | Renderer → Main | Check HTTP status for URLs that didn't come from the current crawl, then run Lighthouse + Puppeteer |
| `seo:save-report` | Renderer → Main | Open a save dialog and write the `.xlsx` file |
| `seo:download-urls` | Renderer → Main | Save crawled URL lists as `.txt` |
| `seo:abort` | Renderer → Main | Signal the current operation to stop |
| `seo:progress` | Main → Renderer | Real-time progress events during crawl / analysis |

**Shared state:**
Module-level variables (`lastCrawlUrlStatus`, `lastAnalysisResults`, etc.) accumulate data across the multi-step workflow. This avoids passing large payloads back and forth over IPC unnecessarily.

---

### `/src/main/seo` — SEO Analysis Pipeline

The core business logic is split into focused modules:

---

#### `types.ts` — Shared Type Definitions

Single source of truth for all data shapes flowing through the pipeline. Key types:

| Type | Description |
|------|-------------|
| `CrawlResult` | Output of URL discovery: `seoUrls`, `allUrls`, `urlStatusData` |
| `UrlStatusEntry` | Per-URL HTTP status, redirect target, and label |
| `AnalysisResult` | Combined output: Lighthouse `lhr`, Puppeteer `meta`, and `tech` checks |
| `LhrSlim` | Lightweight subset of a full Lighthouse report |
| `SeoMeta` | Complete SEO metadata extracted from a page |
| `TechChecks` | HTTPS, robots.txt, and sitemap availability flags |
| `Locale` | `'en' \| 'zh'` — controls report language |

---

#### `crawler.ts` — URL Discovery

**Responsibility:** Discover all crawlable URLs for a given root domain, classify them as SEO-relevant, check HTTP status, and return a deduplicated list.

**Discovery sources (in order):**
1. XML sitemap candidates (`/sitemap.xml`, `/sitemap_index.xml`, `/wp-sitemap.xml`, etc.), following nested sitemap indexes up to 4 levels deep
2. Wayback Machine CDX API (historical URL snapshot), fetched in parallel with the sitemaps
3. Search engine queries (Google/Bing `site:` operator, scraped via Puppeteer)
4. Recursive Puppeteer link extraction, 3 pages at a time, up to 10,000 pages

**URL filtering:**
- Strips noise query parameters (UTM, tracking IDs, session tokens) using `ParamAnalyzer`
- Preserves meaningful parameters (`category`, `page`, `id`, `slug`, etc.)
- Excludes static assets, admin paths, auth paths, API endpoints, and WordPress internals
- Detects and skips login walls to avoid crawling authenticated content

**Output:**
- `seoUrls` — pages suitable for Lighthouse audits (HTML, not assets/admin)
- `allUrls` — every discovered URL, including non-HTML content

---

#### `analyzer.ts` — Lighthouse & Puppeteer Analysis

**Responsibility:** For each URL, run a Lighthouse audit and extract SEO metadata via Puppeteer, then combine results.

**Lighthouse execution:**
- Loads Lighthouse with a dynamic `import()` (Lighthouse 13 is ESM-only) and calls its Node API inside Electron's own Node.js
- Audits run on a pool of 3 headless Chrome instances; Lighthouse connects to each instance's remote debugging port
- Lighthouse runs share one queue, so only one audit runs at a time; the other workers extract metadata meanwhile
- Each attempt times out after 150 seconds; a URL gets up to 3 attempts, with 3- and 6-second back-offs
- A failed attempt recycles its Chrome slot, and every slot is recycled after 25 audits: its process tree is force-killed and a new Chrome is launched
- Before each attempt, waits while the main-process heap is at or above 80% of its limit, and resumes once it drops below 60%
- Keeps a slim copy of each report (`LhrSlim`) and clears the full report, often 5–15 MB, right away
- Launches headless Chrome with `--no-sandbox` and `--disable-gpu` for server compatibility

**Puppeteer metadata extraction (`getSEOData`):**
- Extracts 20+ metadata fields per page (title, description, canonical, OG tags, hreflang, schema types, etc.)
- Runs on one shared browser instance, separate from the Lighthouse pool, and relaunches it if it stops responding
- Has a 60-second page timeout to handle slow sites gracefully

**Technical checks (`getTechChecks`):**
- HTTPS — the URL uses `https://`
- `robots.txt` — a `HEAD` request to `/robots.txt` returns a status below 400
- Sitemap — a `HEAD` request to `/sitemap.xml` returns a status below 400

---

#### `chrome.ts` — Chrome Executable

**Responsibility:** Resolve the Chrome binary for every module that launches one. Development uses `puppeteer.executablePath()`, which follows `.puppeteerrc.cjs`. The packaged app searches `resources/puppeteer-cache/`, bundled through `extraResources`, and falls back to a system Chrome install if that copy is missing.

---

#### `url-checker.ts` — URL Status Checks

**Responsibility:** Uploaded lists and single URLs skip the crawler, so this module loads each one in Puppeteer (5 at a time, 15-second timeout, up to 2 retries) to record its HTTP status and redirect target for the URL Status sheet.

---

#### `stress-test.ts` — Stress-Test Mode

**Responsibility:** When the app starts with `--stress-test`, run the analyzer without the UI. It reads a URL file, analyzes it in chunks, writes a checkpoint after each chunk so `--resume` can pick up where it stopped, and saves the results as JSON and Markdown reports.

---

#### `report-generator.ts` — Excel Report

**Responsibility:** Assemble a 6-sheet `.xlsx` workbook from all analysis data using ExcelJS.

**Sheets:**

| # | Sheet | Contents |
|---|-------|----------|
| 1 | URL Status | Every crawled URL with HTTP status code, redirect target, and classification label |
| 2 | Executive Summary | One-page overview: totals, P0–P3 issue counts, average scores, and the top 5 issues |
| 3 | Top Issues | The most frequent issues (up to 20) and their business impact |
| 4 | Issue Details | Full per-page issue list with priority (P0–P3) and recommended fixes |
| 5 | Page Data | Complete per-page data: all Lighthouse scores, CWV metrics, and SEO fields |
| 6 | Glossary | Definitions of every column, metric, and priority level |

**Priority classification:**

| Priority | Category | Examples |
|----------|----------|---------|
| P0 | Indexing | Lighthouse couldn't audit the page, missing title or canonical, `noindex` or page-wide `nofollow` |
| P1 | Technical | No HTTPS, missing `robots.txt` or `sitemap.xml`, missing viewport, Lighthouse audits scoring 0 and key SEO audits |
| P2 | On-page | Missing description, H1 or H2, title/description length, multiple H1s, images without alt text, thin content, duplicate titles/descriptions, Lighthouse audits scoring below 50 |
| P3 | Advanced | Missing schema, OG tags, `lang` or hreflang, no internal links, other Lighthouse warnings |

---

#### `i18n.ts` — Report Translations

**Responsibility:** Provide all bilingual string content for the Excel report — sheet names, column headers, labels, solution text, glossary entries, and more.

All exported functions accept a `Locale` parameter (`'en'` or `'zh'`) and return the appropriate strings. This keeps the report generator clean and free of inline translation logic.

---

### `/src/preload` — Context Bridge

**Responsibility:** Securely expose a typed `window.api` object to the renderer process through Electron's `contextBridge`.

**Why this design:**
- `contextBridge` prevents renderer code from directly accessing Node.js APIs
- The API surface is intentionally minimal — only the 7 channels the UI actually needs
- The `onProgress` function returns a cleanup function to properly remove IPC listeners, preventing memory leaks

**Exposed API:**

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

The result types live in `src/shared/ipc.ts`, so the main process, preload, and renderer share one definition.

---

### `/src/renderer` — React Frontend

**Responsibility:** The visible application UI. Runs in a Chromium renderer process with no direct Node.js access.

---

#### `App.tsx` — Step-Based Workflow

The entire application UI is a single component that walks the user through a linear 5-step workflow:

```
input → urls → settings → running → done
```

| Step | Description |
|------|-------------|
| `input` | Choose an analysis mode (crawl, single, or upload) and enter the URL |
| `urls` | Review the URLs found, download the lists, and confirm the selection |
| `settings` | Choose the report language (EN / ZH) and review the summary |
| `running` | Live progress log with abort capability |
| `done` | Save report button, result summary, sheet contents guide |

**State management:** All state lives in `App.tsx` via `useState`. There is no external state library — the workflow is simple and linear enough that lifting state to the root component is the right choice.

---

#### `components/ThemeToggle.tsx`

A single-button component that calls `useTheme().toggle()`. Renders a sun/moon icon depending on the active theme.

---

#### `components/HelpModal.tsx`

An overlay modal shown when the user clicks the Help button. Describes the 3 input modes and the `.txt` file format. Fully translated via the `t()` helper.

---

#### `hooks/useTheme.ts`

Custom hook that:
1. Reads the initial theme from `localStorage` (or `prefers-color-scheme` as fallback)
2. Applies the `dark` class to `<html>` on change
3. Persists the choice to `localStorage` under the `wvi-theme` key

---

#### `i18n/index.ts`

A simple key/value translation store for all UI strings. Supports `'en'` and `'zh'` locales. No external i18n library is used — the UI string set is small and stable enough that a plain object is sufficient.

---

## SEO Analysis Pipeline

The full end-to-end flow:

```
User Input
    │
    ▼
[Crawler]
    ├── Fetch XML sitemap candidates
    ├── Query Wayback Machine CDX API
    ├── Scrape search engine "site:" results
    └── Recursive Puppeteer link extraction
    │
    ▼
URL Deduplication & Filtering
    ├── Strip noise parameters (UTM, tracking tokens)
    ├── Preserve meaningful parameters (category, page, id, slug)
    ├── Exclude assets, admin paths, auth paths, API endpoints
    └── Check HTTP status for every URL
    │
    ▼
[Analyzer] — 3 workers; runs of 1,000+ URLs go in chunks of 200
    ├── Lighthouse Node API on pooled Chrome → LhrSlim
    ├── Puppeteer page evaluation → SeoMeta
    └── HEAD requests → TechChecks
    │
    ▼
[Report Generator]
    └── ExcelJS workbook → 6-sheet .xlsx file
```

Uploaded lists and single URLs skip the crawler. `url-checker.ts` records their HTTP status and redirects before the analyzer runs.

---

## IPC Communication Model

```
Renderer (React)
    │  window.api.startCrawl(url)
    │  window.api.onProgress(callback)      ◄─── seo:progress events
    ▼
Preload (Context Bridge)
    │  ipcRenderer.invoke / ipcRenderer.on
    ▼
Main Process (ipc-handlers.ts)
    │
    ├── crawlUrls()                 [crawler.ts]
    ├── analyzeUrls()               [analyzer.ts]
    └── generateExcelReport()       [report-generator.ts]
```

The renderer never touches the filesystem or spawns processes. All privileged work is handled in `ipc-handlers.ts` and delegated to the SEO pipeline modules.

---

## Naming Conventions

### Files
- **Main process & preload:** kebab-case (`ipc-handlers.ts`, `report-generator.ts`)
- **React components:** PascalCase (`ThemeToggle.tsx`, `HelpModal.tsx`)
- **Hooks:** camelCase with `use` prefix (`useTheme.ts`)
- **Utilities / modules:** kebab-case (`report-generator.ts`, `types.ts`)

### TypeScript
- **Interfaces & types:** PascalCase (`AnalysisResult`, `SeoMeta`)
- **Union types:** PascalCase (`Locale`, `UILocale`, `Mode`, `Step`)
- **Constants:** SCREAMING_SNAKE_CASE (`EXCLUDE_EXTENSIONS`, `NOISE_PARAMS`, `LH_RETRY`)
- **Functions:** camelCase (`analyzeUrls`, `generateExcelReport`)

---

## Design Decisions

### Why Electron?
The app drives several Chrome instances through Puppeteer and runs Lighthouse in Node.js, which a web app can't do. Electron wraps that in a desktop app with native file dialogs and filesystem access, so users don't need a command line, and one codebase covers Windows and macOS.

### Why electron-vite?
`electron-vite` wraps Vite to handle all three Electron process types (main, preload, renderer) with a single config file. It provides fast HMR for the renderer during development without custom webpack configuration.

### Why the Lighthouse Node API instead of the CLI?
The CLI is a Node.js script, so spawning it needs a standalone `node` on the user's PATH. On machines without Node.js installed, every audit failed silently. The Node API runs inside Electron's own Node.js, and Lighthouse connects to the pooled Chrome instances instead of launching its own.

### Why no Redux / Zustand?
The application workflow is a simple linear state machine (5 steps). All state lives in `App.tsx`. Adding a state management library would introduce unnecessary complexity for a flow this contained.

### Why ExcelJS?
ExcelJS provides full control over cell formatting, colors, borders, column widths, and multiple worksheets, all of which the styled report needs. Libraries like `xlsx` / `SheetJS` have weaker styling APIs in their open-source versions.
