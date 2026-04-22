# Electron + Vite + React Template

Production-ready Electron template with React, TypeScript, and Vite.

## Stack

- **Electron** — desktop app shell
- **Vite** — fast dev server + bundler
- **React + TypeScript** — UI
- **react-router-dom** — client-side routing (HashRouter)
- **electron-updater** — auto-updates via GitHub releases
- **electron-log** — persistent file logging
- **electron-window-state** — remembers window size/position

---

## Getting Started

### 1. Clone and install

```bash
git clone <your-repo>
cd <your-repo>
npm install
```

### 2. Replace placeholders

Find and replace these values in `package.json` and `src/main/index.ts`:

| Placeholder | Description | Example |
|---|---|---|
| `APP_NAME` | npm package name (lowercase, no spaces) | `my-todo-app` |
| `APP_DISPLAY_NAME` | Human-readable app name | `My Todo App` |
| `APP_DESCRIPTION` | Short description | `A simple todo app` |
| `YOUR_NAME` | Your name or org (lowercase) | `rajdeshmukh` |
| `YOUR_GITHUB_USERNAME` | GitHub username (for auto-updates) | `rajdeshmukh` |

See `.env.example` for reference.

### 3. Replace app icon

Put your icon at `resources/icon.png` (512×512 recommended).

### 4. Run in development

```bash
npm run dev
```

---

## Project Structure

```
src/
  main/
    index.ts          # Main process — app lifecycle, window, IPC handlers
  preload/
    index.ts          # Bridge — exposes safe APIs to renderer via contextBridge
    index.d.ts        # TypeScript types for window.electron and window.api
  renderer/
    src/
      App.tsx         # Root component — router setup
      main.tsx        # React entry point
      pages/          # Add your pages here
        Home.tsx
        Settings.tsx
      components/     # Shared components
resources/
  icon.png            # App icon
```

---

## Adding Pages

1. Create `src/renderer/src/pages/YourPage.tsx`
2. Add a route in `src/renderer/src/App.tsx`:

```tsx
import YourPage from './pages/YourPage'

<Route path="/your-page" element={<YourPage />} />
```

3. Navigate to it:

```tsx
import { useNavigate } from 'react-router-dom'

const navigate = useNavigate()
navigate('/your-page')
```

---

## IPC — Renderer to Main Process

Use IPC when the renderer needs to do something only Node.js can do (read files, access OS APIs, etc.).

**1. Add handler in `src/main/index.ts`:**

```ts
ipcMain.handle('my-action', async (_, arg) => {
  return `result: ${arg}`
})
```

**2. Expose it via preload in `src/preload/index.ts`:**

```ts
import { ipcRenderer } from 'electron'

const api = {
  myAction: (arg: string) => ipcRenderer.invoke('my-action', arg)
}
```

**3. Add types in `src/preload/index.d.ts`:**

```ts
interface Window {
  api: {
    myAction: (arg: string) => Promise<string>
  }
}
```

**4. Call it in renderer:**

```ts
const result = await window.api.myAction('hello')
```

---

## Security

| Feature | Value |
|---|---|
| `contextIsolation` | enabled |
| `nodeIntegration` | disabled |
| `sandbox` | enabled |
| `webSecurity` | enabled |
| Content Security Policy | `default-src 'self'` |

CSP is set in `src/main/index.ts` via `onHeadersReceived`. Extend it there if you need to load external fonts, images, or APIs.

---

## Auto Updates

Powered by `electron-updater`. On each production launch, the app checks for new GitHub releases and notifies the user.

**Setup:**
1. Set `YOUR_GITHUB_USERNAME` and `APP_NAME` in `package.json` under `build.publish`
2. Create a GitHub release tagged `v1.0.1` (must match `version` in `package.json`)
3. Attach built artifacts to the release

Users on older versions will be notified automatically.

---

## Logging

Logs written to disk via `electron-log`. Use `log.info()`, `log.warn()`, `log.error()` in the main process instead of `console.log`.

| Platform | Log location |
|---|---|
| macOS | `~/Library/Logs/APP_NAME/main.log` |
| Windows | `%USERPROFILE%\AppData\Roaming\APP_NAME\logs\main.log` |
| Linux | `~/.config/APP_NAME/logs/main.log` |

---

## Building

```bash
# macOS — produces .dmg and .zip
npm run build:mac

# Windows — produces .exe installer (NSIS)
npm run build:win

# Linux — produces .AppImage and .deb
npm run build:linux
```

Output goes to `dist/`.

---

## Dev Shortcuts

| Shortcut | Action |
|---|---|
| `F12` | Toggle DevTools (dev only) |
| `Cmd/Ctrl+R` | Ignored in production |
