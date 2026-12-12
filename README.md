# Web Vitals Inspector

**English** | [繁體中文](./README.zh-TW.md)

[Feature Guide](./docs/page-function-description/page-function-description.md) — What each screen does

A desktop app that audits SEO and Core Web Vitals across an entire website. Built with Electron, it discovers a site's pages, runs Lighthouse on each one, and exports the results to a multi-sheet Excel report. The interface and reports come in English and Traditional Chinese.

---

## 📥 Downloads

GitHub Actions builds and publishes the installers for every tagged release.
Click a badge to download the latest version for your platform:

| Platform | Download |
| :---: | :---: |
| Windows | [![Windows](https://img.shields.io/badge/Download-Windows-0078D4?style=for-the-badge&logo=windows)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |
| macOS (Apple Silicon) | [![macOS arm64](https://img.shields.io/badge/Download-macOS_arm64-000000?style=for-the-badge&logo=apple)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |
| macOS (Intel) | [![macOS x64](https://img.shields.io/badge/Download-macOS_x64-000000?style=for-the-badge&logo=apple)](https://github.com/Charmying/web-vitals-inspector/releases/latest) |

### 💡 Installation Notes
- **Windows:** If SmartScreen appears, click **"More info" → "Run anyway"**.
- **macOS:** Drag the app to **Applications**. If macOS says the developer cannot be verified, go to
  **System Settings → Privacy & Security** and click **"Open Anyway"**.

---

## Features

- **Three Input Modes** — Crawl an entire site, analyze a single URL, or import a custom URL list (`.txt`)
- **URL Discovery** — Finds URLs through sitemaps, the Wayback Machine, Google and Bing search results, and recursive Puppeteer crawling, and drops duplicates that differ only in tracking or other noise parameters
- **Lighthouse Audits** — Runs Performance, Accessibility, Best Practices, and SEO audits through the Lighthouse Node API, with up to 3 attempts per URL
- **Metadata Extraction** — Uses Puppeteer to extract the title, meta description, canonical URL, OG tags, headings, images, hreflang, structured data, and more
- **6-Sheet Excel Report** — URL Status, Executive Summary, Top Issues, Issue Details, Page Data, and Glossary
- **Bilingual** — UI and reports support English and Traditional Chinese
- **Dark / Light Theme** — Remembers your theme preference
- **Memory-Safe Architecture** — A fixed pool of 3 Chrome instances runs Lighthouse, plus 1 for metadata; each pooled instance is force-killed with its process tree and relaunched after 25 audits or a failed one, so 300+ URL runs stay stable
- **1,000+ URLs** — Runs of 1,000 or more URLs are analyzed in chunks of 200 (override with `SEO_ANALYSIS_CHUNK_SIZE`), with GC between chunks to keep long runs stable

---

## Quick Start

### Requirements

| Tool | Version |
|------|---------|
| Node.js | 20.19+ or 22.12+ |
| npm | >= 10.0.0 |
| Git | >= 2.0.0 |

### Install & Run

```bash
# Clone the repository
git clone https://github.com/Charmying/web-vitals-inspector.git
cd web-vitals-inspector

# Install dependencies (also installs Electron binaries)
npm install

# Start the development app
npm run dev
```

### Build for Distribution

```bash
npm run build:win     # Windows installer (.exe)
npm run build:mac     # macOS disk image (.dmg, requires macOS host)
npm run build:linux   # AppImage / deb / snap
```

Platform notes:
- `build:mac` runs only on macOS (an electron-builder limitation).
- `build:win` is verified on Windows and in CI.
- To build installers for every platform, use the release workflow below.

---

## Documentation

| Document | English | 繁體中文 |
|----------|---------|---------|
| Project Architecture | [STRUCTURE.md](./docs/STRUCTURE.md) | [STRUCTURE.zh-TW.md](./docs/STRUCTURE.zh-TW.md) |
| Development Guide | [DEVELOPMENT.md](./docs/DEVELOPMENT.md) | [DEVELOPMENT.zh-TW.md](./docs/DEVELOPMENT.zh-TW.md) |
| Dependencies Reference | [DEPENDENCIES.md](./docs/DEPENDENCIES.md) | [DEPENDENCIES.zh-TW.md](./docs/DEPENDENCIES.zh-TW.md) |

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Desktop shell | Electron |
| Build tool | electron-vite |
| UI framework | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Crawling | Puppeteer |
| Auditing | Lighthouse (Node API) |
| Reports | ExcelJS |
| HTTP | Axios |

---

## CI / CD

Three GitHub Actions workflows are included:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | Push to `master`, `develop`, `feature/**`, `fix/**`; PR to `master`, `develop` | Type-check, Vite build, and ESLint |
| `release.yml` | Push a semver tag `v*.*.*` | Build Windows and macOS (x64 and arm64) installers and publish a GitHub Release |
| `verification.yml` | Manual dispatch | Run `build:mac` on macOS with a DMG install check, plus a Windows stress test with 300+ URLs |

To publish a new release, tag and push:

```bash
git tag v1.2.3
git push origin v1.2.3
```

GitHub Actions then builds the Windows and macOS installers and attaches them to a new GitHub Release.

Manual fallback (no tag push required):
- Open the Actions tab, run `Build and Release`, and enter a `version` (for example `1.2.3`).

Full verification:
- Open the Actions tab and run `Verification`, which runs:
  - `npm run build:mac` on macOS, then checks that the DMG mounts and is signed
  - A Windows stress test with 320 URLs that uploads the report as an artifact

Local stress test with 300+ URLs (Windows):
```bash
# Terminal A
npm run stress:mock-site

# Terminal B
npm run stress:prepare-urls
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-320
```

Local stress test with 1,000+ URLs and resume support (recommended):
```bash
# Terminal A
npm run stress:mock-site

# Terminal B
npm run stress:prepare-urls -- --count=1200
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# If interrupted, resume from checkpoint
npm run stress:analyzer:resume -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200
```

Notes:
- A checkpoint file is saved at `reports/stress/<label>.checkpoint.json` after every chunk.
- Resume mode skips only URLs that already produced a successful Lighthouse result.
- `npm run stress:mock-site` serves dynamic `/page/<n>` routes, so every generated URL, even past 1,000, maps to a real page.
- To test high-volume runs in CI, set the `stress_url_count` input of the `Verification` workflow (for example `1200`).
