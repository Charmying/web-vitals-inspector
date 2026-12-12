# Development Guide

**English** | [繁體中文](./DEVELOPMENT.zh-TW.md)

This document covers environment setup, development guidelines, and troubleshooting.

---

## Table of Contents

- [Environment Requirements](#environment-requirements)
- [Quick Start](#quick-start)
- [Project Scripts](#project-scripts)
- [Development Workflow](#development-workflow)
- [Development Guidelines](#development-guidelines)
- [Building for Distribution](#building-for-distribution)
- [Troubleshooting](#troubleshooting)

---

## Environment Requirements

### Required

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | 20.19+ or 22.12+ | Required by Vite 7 and electron-vite 5; Electron bundles its own Node.js at runtime |
| npm | >= 10.0.0 | Bundled with Node.js |
| Git | >= 2.0.0 | Version control |

### Recommended VS Code Extensions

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

### System Dependencies

Puppeteer downloads Chromium automatically during `npm install`. On Linux, you may need additional system libraries:

```bash
# Debian / Ubuntu
sudo apt-get install -y \
  libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 \
  libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 \
  libxrandr2 libgbm1 libasound2
```

---

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Charmying/web-vitals-inspector.git
cd web-vitals-inspector
```

### 2. Install Dependencies

```bash
npm install
```

> This installs all packages **and** triggers `electron-builder install-app-deps` (via `postinstall`) to download platform-native Electron binaries and rebuild any native modules.

### 3. Start Development Mode

```bash
npm run dev
```

The app launches automatically in development mode. It uses `electron-vite`'s HMR — changes to `src/renderer/` are reflected instantly; changes to `src/main/` or `src/preload/` require restarting the dev command.

### 4. Verify the Setup

Check that the window opens and that:
- ✅ The UI renders in the chosen language
- ✅ The theme toggle switches between dark and light
- ✅ The help dialog opens and closes
- ✅ The URL field and mode selector respond to input

---

## Project Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Electron app in development mode with HMR |
| `npm run build` | Type-check, then build all three processes (main, preload, renderer) |
| `npm run typecheck` | Run `tsc --noEmit` for both `node` and `web` configs |
| `npm run typecheck:node` | Type-check main + preload |
| `npm run typecheck:web` | Type-check renderer |
| `npm run lint` | Run ESLint across the whole project |
| `npm run start` | Preview the last production build |
| `npm run build:unpack` | Build an unpacked app without an installer (useful for debugging) |
| `npm run build:win` | Build the Windows installer (`.exe`, NSIS) |
| `npm run build:mac` | Build the macOS disk image (`.dmg`; requires macOS) |
| `npm run build:linux` | Build Linux packages (AppImage, snap, deb) |
| `npm run stress:mock-site` | Start a local mock site for stress testing |
| `npm run stress:prepare-urls` | Generate 320 local URLs for 300+ URL stress tests |
| `npm run stress:prepare-urls:1200` | Generate 1,200 local URLs for high-volume stability tests |
| `npm run stress:analyzer -- --urls-file=...` | Run the analyzer stress test and write a JSON/Markdown report |
| `npm run stress:analyzer:resume -- --urls-file=...` | Resume an interrupted stress test from its checkpoint |

---

## Development Workflow

### Daily Flow

```bash
# 1. Pull the latest changes
git pull origin master

# 2. Install any new dependencies
npm install

# 3. Start development
npm run dev

# 4. When done, lint before committing
npm run lint

# 5. Type-check
npm run typecheck

# 6. Commit
git add .
git commit -m "feat: describe the change"
git push
```

### Git Branch Strategy

```
master                  # Production-ready code
  ├─ feature/xxx        # New features
  ├─ fix/xxx            # Bug fixes
  └─ docs/xxx           # Documentation updates
```

### Commit Message Convention

Format: `<type>: <description>`

| Type | When to use |
|------|-------------|
| `feat` | New feature or enhancement |
| `fix` | Bug fix |
| `docs` | Documentation changes only |
| `refactor` | Code change that is not a feature or fix |
| `perf` | Performance improvement |
| `build` | Build or packaging changes |
| `style` | Code formatting, no logic change |
| `chore` | Dependency updates, config changes |

```bash
# Good examples
feat: add abort button to analysis step
fix: strip the UTF-8 BOM from uploaded URL lists
docs: add troubleshooting section to DEVELOPMENT.md
chore: update Puppeteer to 24.x

# Bad examples
Update code
Fix bug
WIP
```

---

## Development Guidelines

### TypeScript

```typescript
// ✅ Explicit types for function signatures
async function analyzeUrl(url: string): Promise<AnalysisResult> { ... }

// ✅ Use interfaces for object shapes
interface CrawlOptions {
  maxDepth: number
  timeout: number
}

// ✅ Prefer type unions over enums
type Locale = 'en' | 'zh'
type Step = 'input' | 'urls' | 'settings' | 'running' | 'done'

// ✅ Use optional chaining and nullish coalescing
const title = meta?.title ?? ''

// ❌ Avoid `any`
const data: any = {}       // Bad
const data: unknown = {}   // Good — then narrow with a type guard
```

### React Components

```typescript
// ✅ Typed props interface
interface Props {
  locale: UILocale
  onClose: () => void
}

// ✅ Named function export (not default)
export function HelpModal({ locale, onClose }: Props): React.JSX.Element {
  return ( ... )
}

// ✅ Keep components focused — one clear responsibility
// ✅ Lift state to the lowest common ancestor (App.tsx)
// ✅ Use useCallback for handlers passed as props
```

### IPC Handlers

```typescript
// ✅ Every handler must be registered in ipc-handlers.ts
// ✅ Use ipcMain.handle (not ipcMain.on) for request/response patterns
// ✅ Return plain serializable values — no class instances, no functions
// ✅ Keep handlers thin — delegate logic to the seo/ modules
ipcMain.handle('seo:start-crawl', async (event, rootUrl: string) => {
  // validate input at the boundary
  // delegate to domain module
  // return serializable result
})
```

### Adding New IPC Channels

1. Add the channel handler in `src/main/ipc-handlers.ts`
2. Add the invocation function in `src/preload/index.ts`
3. Update the type declaration in `src/preload/index.d.ts`, and put result types shared with the main process in `src/shared/ipc.ts`
4. Call `window.api.<newMethod>()` from the renderer

### Tailwind CSS / Styling

This project uses Tailwind CSS v4. Class names are applied inline in JSX; global styles live in `src/renderer/src/styles/`.

```tsx
// ✅ Use Tailwind utilities directly
<button className="rounded-md bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
  Submit
</button>

// ✅ Use CSS variables for theming (defined in `styles/index.css`)
// ✅ The `dark` class on <html> triggers dark mode
```

---

## Building for Distribution

### Prerequisites

- macOS builds require a macOS host machine
- Windows builds can be done on Windows or via CI
- Linux builds can be done on Linux; no CI workflow builds them
- macOS builds get free ad-hoc signing from `build/afterSign.js`; there's no Developer ID signing or notarization, and Windows builds are unsigned
- **Chrome is required at build time.** If `.puppeteer-cache/` is absent, `build/before-build.js` (an `electron-builder` `beforeBuild` hook) automatically runs `npx puppeteer browsers install chrome` before packaging begins. No manual step is needed.

### Build Output

After running a build command, outputs appear in `dist/`:

```
dist/
├── win-unpacked/                           # Unpacked Windows app
├── web-vitals-inspector-1.0.0-setup.exe    # Windows installer
├── web-vitals-inspector-1.0.0-<arch>.dmg   # macOS image (arm64 or x64)
└── web-vitals-inspector-1.0.0.AppImage     # Linux AppImage
```

### Configuration

The distribution is configured in `electron-builder.yml`. Key settings:

| Setting | Value | Notes |
|---------|-------|-------|
| `appId` | `com.webvitalsinspector.app` | Also set as the Windows AppUserModelID in `src/main/index.ts` |
| `productName` | `Web Vitals Inspector` | Displayed in OS install dialogs |
| `asar` | `false` | Lets Lighthouse load its own modules from `node_modules` at runtime |
| `extraResources` | `.puppeteer-cache` → `puppeteer-cache` | Bundles Chrome into the app |
| `beforeBuild` / `afterSign` | `build/before-build.js` / `build/afterSign.js` | Downloads Chrome if missing; ad-hoc signs the macOS app |
| `nsis.createDesktopShortcut` | `always` | Windows only |

### External Dependencies at Runtime

`puppeteer`, `lighthouse`, `exceljs`, and `axios` are not bundled into the main-process build. `rollupOptions.external` in `electron.vite.config.ts` leaves them as runtime imports, and with `asar: false` they ship as plain `node_modules` inside the packaged app.

Lighthouse 13 is ESM-only, so the analyzer loads it with a dynamic `import()`. The config sets `dynamicImportInCjs: true` to keep that call a native `import()`; converted to `require()`, it throws `ERR_REQUIRE_ESM` and every score comes back N/A.

### Automated Release via GitHub Actions

Push a semver tag to trigger the `release.yml` workflow, which builds the Windows and macOS installers and publishes a GitHub Release:

```bash
git tag v1.2.3
git push origin v1.2.3
```

The workflow caches the Puppeteer Chrome binary (keyed on `.puppeteerrc.cjs` + `package-lock.json`) to keep builds fast.

You can also start a release manually through `workflow_dispatch`:
- Open Actions → `Build and Release`
- Enter a `version` such as `1.2.3` (the workflow normalizes it to `v1.2.3`)

### Verification Workflow (macOS and 300+ URL Stress Test)

Run the `Verification` workflow manually to run these checks and keep the artifacts:
- `npm run build:mac` on macOS
- Mount the DMG, check that the `.app` is present, and run `codesign --verify`
- A Windows stress test with 320 URLs
- Upload the stress reports (`reports/stress/*.json` and `*.md`)

For high-volume CI validation, set `stress_url_count` when manually running `Verification`:
- For example, `1200` tests a run of 1,000+ URLs
- The workflow generates that many URLs and runs the stress test in chunks

### Local Stability Run with 1,000+ URLs

Recommended commands (Windows):

```bash
# Terminal A
npm run stress:mock-site

# Terminal B
npm run stress:prepare-urls -- --count=1200
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# Resume if interrupted
npm run stress:analyzer:resume -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200

# Start fresh (clear checkpoint)
npm run stress:analyzer -- --urls-file=scripts/stress/generated-urls.txt --report-dir=reports/stress --label=local-1200 --chunk-size=200 --clear-checkpoint
```

#### Checkpoint Behavior

- A checkpoint file is updated after each chunk at `reports/stress/<label>.checkpoint.json`.
- Resume mode (`--resume`) skips URLs that already have a successful Lighthouse result and continues with the remaining chunks.
- Use `--clear-checkpoint` to discard the checkpoint and start fresh for the same label.
- Stress reports distinguish `processed`, `successful`, and `failed` URLs so partial audit failures are visible.

#### Mock Site Fixture

- `npm run stress:mock-site` serves dynamic `/page/<n>` routes for any positive page number.
- `STRESS_MOCK_PAGES` controls sitemap length, not route validity.
- As a result, runs of 1,000+ URLs never hit 404 pages that would skew the results.

#### Chrome Pool Architecture

The analyzer uses a **fixed pool of 3 Chrome instances** to bound memory growth on 1,000+ URL runs. Key parameters were tuned through testing:

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `PARALLEL_WORKERS` | 3 | Balances throughput vs. memory; 3× Lighthouse Chrome + 1× metadata Chrome = optimal for 16 GB hosts |
| `RECYCLE_AFTER_USES` | 25 | V8 heap within Chrome accumulates page garbage; recycling every 25 uses prevents unbounded heap fragmentation |
| `PAUSE_HEAP_FRACTION` | 0.80 | When the Node.js heap exceeds 80% of the `--max-old-space-size` limit, pause URL acquisition to force GC |
| `RESUME_HEAP_FRACTION` | 0.60 | Resume acquisition when heap drops below 60% |
| Analysis Chunk Size | 200 (runs of 1,000+ URLs) | GC after each chunk reclaims LHR objects of 5–15 MB each; 200 URLs per chunk keeps peak memory under 1.5 GB |

**Memory Reclamation Flow:**
1. If the heap is at or above 80%, the pool calls `waitForMemoryBudget()` before handing out a Chrome slot.
2. LHR (Lighthouse Report) objects are discarded as soon as the slim fields are extracted (each LHR can be 5–15 MB).
3. GC is triggered after every `PARALLEL_WORKERS` URLs and after every chunk completion.
4. When a Chrome instance reaches `RECYCLE_AFTER_USES` (25) or fails an audit, its entire process tree is force-killed at the OS level (not closed gracefully), so no orphaned child processes remain.

---

## Troubleshooting

### `npm install` Fails on Electron Binaries

Electron binary downloads can fail on slow or restricted networks.

```bash
# Use a mirror (China mainland)
ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ npm install

# Or set permanently in .npmrc
echo "electron_mirror=https://npmmirror.com/mirrors/electron/" >> .npmrc
```

### Puppeteer Cannot Find Chrome

This project configures Puppeteer (via `.puppeteerrc.cjs`) to download Chromium into `.puppeteer-cache/` inside the project directory rather than the default `~/.cache/puppeteer`. This ensures the packaged app can bundle the binary via `extraResources`.

```bash
# Download Chromium into .puppeteer-cache/ (run once after cloning)
npm install

# If Chromium is still missing, force a re-download
npx puppeteer browsers install chrome
```

> **Note:** `.puppeteer-cache/` is listed in `.gitignore`. Every developer must run `npm install` after cloning to populate it before building or packaging.

If you run in a sandboxed environment, note that the Puppeteer launch args already include `--no-sandbox`.

### Lighthouse Scores Are All N/A

The analyzer loads Lighthouse with a dynamic `import()`. If that fails, the terminal shows `[analyzer] Failed to load Lighthouse` and no URL gets scores.

```bash
# Verify Lighthouse is installed
npm ls lighthouse

# If missing, reinstall dependencies
npm install
```

Also check that `dynamicImportInCjs` is still `true` in `electron.vite.config.ts`.

### Type Errors After Pulling

```bash
# Clear TypeScript cache and re-check
npx tsc --build --clean
npm run typecheck
```

### App Window Doesn't Open (Development)

```bash
# Kill any stuck Electron processes
# Windows
taskkill /f /im electron.exe

# macOS / Linux
pkill -f electron

# Then restart
npm run dev
```

### Excel Report Is Empty or Corrupted

This usually means the analysis step completed but no `AnalysisResult` data was stored. The `seo:start-analysis` handler runs in the main process, so its errors are printed to the terminal running `npm run dev` (look for `[ipc]` and `[analyzer]` lines), not to the window's DevTools console.

### ESLint Shows Many Errors After Updating Dependencies

```bash
# Clear the ESLint cache
# macOS / Linux
rm .eslintcache

# Windows
del .eslintcache

npm run lint
```
