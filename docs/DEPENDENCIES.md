# Dependencies Reference

**English** | [繁體中文](./DEPENDENCIES.zh-TW.md)

This document explains every npm package the project uses: what it's for, why it was chosen, and what else was considered.

---

## Table of Contents

- [Runtime Dependencies](#runtime-dependencies)
- [Development Dependencies](#development-dependencies)
- [Dependency Graph](#dependency-graph)

---

## Runtime Dependencies

These packages are included in the production build or required at runtime by the Electron main process.

---

### Electron

| Item | Content |
|------|---------|
| **Package** | `electron` |
| **Version** | `^39.2.6` |
| **Environment** | devDependency (but central to the app) |
| **Purpose** | Cross-platform desktop application shell |
| **Why Chosen** | • The standard choice for Node.js desktop apps <br> • Provides native file dialogs and OS integration <br> • Its built-in Node.js runs Puppeteer and the Lighthouse Node API <br> • Excellent TypeScript support via `@electron-toolkit` |
| **Alternatives** | • Tauri — Lighter, but its backend is Rust, with no Node.js runtime <br> • NW.js — Older, smaller community <br> • neutralinojs — Very lightweight but minimal native API |

---

### Puppeteer

| Item | Content |
|------|---------|
| **Package** | `puppeteer` |
| **Version** | `^24.40.0` |
| **Environment** | `dependencies` |
| **Purpose** | Headless Chromium browser for URL crawling and SEO metadata extraction |
| **Why Chosen** | • Full browser automation — handles JavaScript-rendered pages <br> • Can extract dynamic content (SPA-rendered metadata, schemas) <br> • Reliable login-wall detection using DOM selectors <br> • A single Chromium instance can be shared across concurrent page analyses |
| **Alternatives** | • Playwright — More powerful but larger bundle size and more complex setup <br> • Cheerio + Axios — Faster but only works on server-rendered HTML, misses JS-rendered content <br> • jsdom — No real browser environment, unreliable for modern sites |
| **Key Usage** | • `crawler.ts` — Recursive link extraction, search-engine scraping <br> • `analyzer.ts` — Per-page metadata extraction (title, description, OG tags, etc.) <br> • `url-checker.ts` — HTTP status checks for uploaded and single URLs |

---

### Lighthouse

| Item | Content |
|------|---------|
| **Package** | `lighthouse` |
| **Version** | `^13.1.0` |
| **Environment** | `dependencies` |
| **Purpose** | Automated Performance, Accessibility, Best Practices, and SEO audits |
| **Why Chosen** | • Google's official auditing tool — industry-standard scores <br> • Audits 4 categories simultaneously (Performance, A11y, Best Practices, SEO) <br> • Measures lab metrics such as LCP, CLS, TBT, FCP, and Speed Index <br> • Well-maintained, with a Node API that can audit through an existing Chrome instance |
| **Alternatives** | • WebPageTest — Cloud-based, no offline use <br> • axe-core — Accessibility only, no performance metrics <br> • Custom Puppeteer checks — Would require manually reimplementing hundreds of audits |
| **Key Usage** | `analyzer.ts` — Loaded with a dynamic `import()` and run through its Node API against the pooled Chrome instances; each report is reduced to `LhrSlim` |
| **Note** | Lighthouse 13 is ESM-only. `electron.vite.config.ts` keeps it external and leaves `import()` as a native dynamic import, because converting it to `require()` throws `ERR_REQUIRE_ESM` |

---

### ExcelJS

| Item | Content |
|------|---------|
| **Package** | `exceljs` |
| **Version** | `^4.4.0` |
| **Environment** | `dependencies` |
| **Purpose** | Generate styled multi-sheet Excel workbooks (`.xlsx`) |
| **Why Chosen** | • Full control over cell formatting: fonts, colors, borders, fills, alignment <br> • Multiple worksheets in a single workbook <br> • Pure JavaScript, with no native modules to rebuild for Electron <br> • Actively maintained with good TypeScript typings |
| **Alternatives** | • SheetJS (xlsx) — Open-source community edition lacks styling APIs <br> • node-xlsx — Very basic, no styling control <br> • csv-writer — CSV only, no Excel formatting |
| **Key Usage** | `report-generator.ts` — Creates the 6-sheet `.xlsx` workbook with styled headers and conditional cell colors |

---

### Axios

| Item | Content |
|------|---------|
| **Package** | `axios` |
| **Version** | `^1.16.0` |
| **Environment** | `dependencies` |
| **Purpose** | HTTP client for fetching sitemaps and Wayback Machine data |
| **Why Chosen** | • Clean promise-based API with configurable timeouts <br> • Automatic response parsing (XML / JSON / text) <br> • Simpler error handling than native `fetch` in Node.js <br> • Consistent API across response types |
| **Alternatives** | • Node.js `fetch` (native) — Available since Node 18, but lacks some ergonomic features <br> • `node-fetch` — Largely replaced by native `fetch` <br> • `got` — Feature-rich but larger API surface than needed |
| **Key Usage** | `crawler.ts` — Fetching sitemap XML and the Wayback Machine CDX API |

---

### @electron-toolkit/preload

| Item | Content |
|------|---------|
| **Package** | `@electron-toolkit/preload` |
| **Version** | `^3.0.2` |
| **Environment** | `dependencies` |
| **Purpose** | Utility helpers for Electron preload scripts |
| **Status** | Not imported at the moment: the preload script exposes only the app's own `window.api` through `contextBridge` |

---

### @electron-toolkit/utils

| Item | Content |
|------|---------|
| **Package** | `@electron-toolkit/utils` |
| **Version** | `^4.0.0` |
| **Environment** | `dependencies` |
| **Purpose** | Utility functions for the Electron main process |
| **Why Chosen** | • `is.dev` flag for detecting development mode cleanly <br> • `electronApp.setAppUserModelId` for Windows taskbar behavior <br> • `optimizer.watchWindowShortcuts` for dev shortcuts (F12, etc.) |

---

## Development Dependencies

These packages are only used during development, type-checking, and building.

---

### electron-vite

| Item | Content |
|------|---------|
| **Package** | `electron-vite` |
| **Version** | `^5.0.0` |
| **Purpose** | Build tool that wraps Vite for Electron's three processes |
| **Why Chosen** | • Single config handles main, preload, and renderer <br> • HMR for renderer during development <br> • Correct `externals` handling for Electron built-ins <br> • Official recommended build tool for the electron-toolkit ecosystem |
| **Alternatives** | • Plain Vite — Requires a separate config for each process <br> • webpack + electron-webpack — More verbose configuration <br> • Rollup directly — No HMR, more manual work |
| **Key Config** | `electron.vite.config.ts` — External packages (`puppeteer`, `lighthouse`, `exceljs`, `axios`) are excluded from the main process bundle |

---

### electron-builder

| Item | Content |
|------|---------|
| **Package** | `electron-builder` |
| **Version** | `^26.0.12` |
| **Purpose** | Cross-platform Electron app packaging and distribution |
| **Why Chosen** | • Produces installers for Windows (NSIS), macOS (DMG), and Linux (AppImage/deb/snap) <br> • Uses `asar: false` so Lighthouse can load its own modules from `node_modules` at runtime <br> • `extraResources` bundles the local `.puppeteer-cache/` Chromium into the packaged app <br> • An `afterSign` hook applies free ad-hoc signing on macOS (no notarization) |
| **Alternatives** | • Electron Forge — Simpler, but with fewer packaging options <br> • Squirrel — Windows-only |

---

### React & React DOM

| Item | Content |
|------|---------|
| **Package** | `react`, `react-dom` |
| **Version** | `^19.2.1` |
| **Purpose** | UI library for the renderer process |
| **Why Chosen** | • React 19 with concurrent features <br> • Vast ecosystem <br> • Excellent TypeScript support <br> • Mature component model for the step-based workflow UI |
| **Alternatives** | • Vue — Different paradigm, smaller ecosystem for Electron <br> • Svelte — Lighter but smaller tooling ecosystem <br> • Vanilla JS — Viable for simple UIs but harder to maintain at scale |

---

### TypeScript

| Item | Content |
|------|---------|
| **Package** | `typescript` |
| **Version** | `^5.9.3` |
| **Purpose** | Typed superset of JavaScript for all source files |
| **Why Chosen** | • Catches type mismatches between Electron processes at compile time <br> • Autocomplete and refactoring in VS Code <br> • Strict mode enabled for maximum safety <br> • A root `tsconfig.json` references one config for main + preload and one for the renderer |
| **Key Settings** | • `strict: true` in all configs <br> • `tsconfig.node.json` — main + preload (Node.js types) <br> • `tsconfig.web.json` — renderer (browser types + React JSX) |

---

### Tailwind CSS v4

| Item | Content |
|------|---------|
| **Package** | `tailwindcss`, `@tailwindcss/postcss` |
| **Version** | `^4.2.2` |
| **Purpose** | Utility-first CSS framework for the renderer UI |
| **Why Chosen** | • Rapid UI development with consistent design tokens <br> • v4 is significantly faster and needs no `tailwind.config.js` <br> • Excellent dark mode support via `dark:` variant and `class` strategy <br> • Generates only the classes the app uses, so the production CSS stays small |
| **Alternatives** | • CSS Modules — More explicit but slower iteration <br> • styled-components — Runtime overhead <br> • UnoCSS — Faster but smaller ecosystem |
| **v4 Notes** | Uses `@tailwindcss/postcss` as the PostCSS plugin. There's no `tailwind.config.js`; the stylesheet imports Tailwind with `@import 'tailwindcss'` and declares the class-based `dark` variant itself |

---

### ESLint

| Item | Content |
|------|---------|
| **Package** | `eslint`, `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` |
| **Version** | `^9.39.1` |
| **Purpose** | Static code analysis for JavaScript and TypeScript |
| **Why Chosen** | • ESLint 9 flat config format — simpler and faster <br> • React hooks rules catch common bugs (`react-hooks/rules-of-hooks`, `react-hooks/exhaustive-deps`) <br> • `react-refresh` plugin prevents HMR issues in development <br> • `@electron-toolkit/eslint-config-ts` provides correct rules for Electron contexts |
| **Config** | `eslint.config.mjs` at the root |

---

### Vite

| Item | Content |
|------|---------|
| **Package** | `vite` |
| **Version** | `^7.2.6` |
| **Purpose** | Underlying build engine used by electron-vite |
| **Notes** | Not configured directly — all configuration goes through `electron.vite.config.ts` |

---

### @vitejs/plugin-react

| Item | Content |
|------|---------|
| **Package** | `@vitejs/plugin-react` |
| **Version** | `^5.1.1` |
| **Purpose** | Vite plugin that enables React Fast Refresh and JSX transform for the renderer |
| **Why Chosen** | Official React plugin for Vite — handles Babel-based JSX transform and HMR |

---

### autoprefixer

| Item | Content |
|------|---------|
| **Package** | `autoprefixer` |
| **Version** | `^10.4.27` |
| **Purpose** | PostCSS plugin that adds vendor prefixes to CSS rules automatically |
| **Note** | Tailwind v4 already adds vendor prefixes through Lightning CSS, so this plugin is redundant and can be removed |

---

### cross-env

| Item | Content |
|------|---------|
| **Package** | `cross-env` |
| **Version** | `^7.0.3` |
| **Purpose** | Sets `NODE_OPTIONS` for the `dev` and stress-test scripts |
| **Why Chosen** | Windows shells don't support the `VAR=value command` syntax; cross-env makes the same script work on Windows and macOS |

---

## Dependency Graph

```
App Runtime
├── electron                        ← Desktop shell
│   ├── @electron-toolkit/preload   ← Not imported at the moment
│   └── @electron-toolkit/utils
├── puppeteer                       ← Headless browser
│   └── (bundled Chromium)
├── lighthouse                      ← Web audits (Node API, ESM-only)
│   └── (requires Chrome)
├── exceljs                         ← Report generation
└── axios                           ← HTTP requests

UI (renderer process)
├── react
├── react-dom
└── tailwindcss (build-time only)

Build Toolchain
├── electron-vite
│   └── vite
│       ├── @vitejs/plugin-react
│       ├── @tailwindcss/postcss
│       └── autoprefixer
├── electron-builder
└── cross-env                       ← Env vars in npm scripts

Type System & Linting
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
