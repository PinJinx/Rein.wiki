Rein can be used either as a standard web application or as a native desktop application. While the web version runs directly in the browser, the Electron build packages the frontend together with the production Nitro server into a single, self-contained desktop application.

Electron primarily acts as a lightweight native wrapper around the application. It launches the bundled Nitro server using Electron's `utilityProcess`, opens a native application window, and manages the application's lifecycle.

---

## Application Startup

The Electron main process (`electron/main.cjs`) is responsible for:

1. **Loading Configuration**: Reads host and port overrides from candidate paths:
   - `userData/server-config.json`
   - `process.resourcesPath/src/server-config.json`
   - Relative `src/server-config.json`
2. **Single Instance Lock**: Enforces a single running instance (`app.requestSingleInstanceLock()`).
3. **Spawning the Server**: Spawns the bundled Nitro server (`.output/server/index.mjs`) using Electron's modern `utilityProcess.fork()` with piped stdio and passing `HOST`, `PORT`, and `REIN_DATA_DIR`.
4. **Log Persistence**: Pipes server logs to `rein-server.log` adjacent to the executable.
5. **Waiting for the Server**: Polls the local HTTP server (`waitForServer`) until responding.
6. **Opening the Window**: Creates the `BrowserWindow` with native chrome, initially hidden (`show: false`), showing only when `ready-to-show` fires to prevent white flash.
7. **Clean Teardown**: Gracefully terminates the server process when quitting.

The startup sequence is:

```text
Launch Electron
       │
       ▼
Acquire Single Instance Lock (exit if already running)
       │
       ▼
Load Configuration (server-config.json)
       │
       ▼
Spawn Server via utilityProcess.fork(.output/server/index.mjs)
       │
       ▼
Wait for Server (Poll HTTP until ready)
       │
       ▼
Create BrowserWindow (show: false)
       │
       ▼
Load http://localhost:<port>
       │
       ▼
Show Window on ready-to-show
```

---

## Configuration

At startup, Electron loads configuration options:

| Option | Description | Default |
|---|---|---|
| `host` | Network interface for the Nitro server | `0.0.0.0` |
| `frontendPort` | Port used by both the server and embedded browser | `3000` |

If configuration files are missing or incomplete, Electron falls back to these default values.

---

## Single Instance Enforcement

Rein allows only one desktop instance to run at a time.

Electron uses `app.requestSingleInstanceLock()`:
- If lock acquisition fails, the secondary instance immediately calls `app.quit()` and exits.
- The primary instance listens for the `second-instance` event, restoring and focusing its existing window if minimized.

This avoids port conflicts, duplicate GStreamer capture pipelines, and split state.

---

## Server Process Management (`utilityProcess`)

Unlike development mode, the desktop application runs the compiled Nitro production server generated in `.output/server/index.mjs`:

```text
Electron Main Process
     │
     ▼ (utilityProcess.fork)
.output/server/index.mjs (srvx / Nitro Server)
     │
     ▼
Rein Signaling & Media Relay (Port 3000)
```

The server process is spawned with environment variables:
- `HOST`: Server interface bind address.
- `PORT`: HTTP server port.
- `REIN_DATA_DIR`: Electron `app.getPath('userData')` directory for user-writable `server-config.json` and `tokens.json`.

Stdout and stderr streams from the server process are written in real time to `rein-server.log`.

---

## BrowserWindow

Once the HTTP server responds, Electron creates the primary application window:

```javascript
mainWindow = new BrowserWindow({
  width: 900,
  height: 650,
  show: false,
  webPreferences: {
    nodeIntegration: false,
    contextIsolation: true
  }
})
```

Features:
- **Zero White-Flash**: The window remains hidden until the frontend triggers `ready-to-show`.
- **Navigation Safety**: External URLs opened by the user are launched in the default system browser via Electron's `shell.openExternal()`.
- **Window Management**: Window bounds, minimization, and maximization are managed natively.

---

## Application Shutdown

When the application exits:
1. `mainWindow` closes.
2. The `serverProcess` is killed (`serverProcess.kill()`).
3. Electron quits.

On macOS, closing all windows adheres to platform conventions by keeping the dock icon active until the user explicitly selects Quit.

---

## Native Modules & ASAR Packaging

Rein relies on native C system bindings and DLLs that cannot execute directly from within an archived ASAR package:

1. **`asarUnpack`**:
   `electron-builder` is configured in `package.json` to unpack:
   - `koffi` (FFI library)
   - `@imxade/inject` (cross-platform native input injection library)
2. **Bundled ViGEm Client DLL (`bin/vigme/ViGEmClient.dll`)**:
   Packaged via `extraResources` into the application's `resourcesPath` so Windows virtual gamepad emulation functions out of the box.

Supported build targets:

| Platform | Package Format |
|---|---|
| Linux | AppImage, deb |
| Windows | Portable executable, NSIS installer |
| macOS | DMG, zip |

---

## Build Process

### 1. Build Production App
```bash
npm run build
```
Generates the production frontend and compiled Nitro server inside `.output/`.

### 2. Package Desktop Installers
```bash
npm run dist
```
Invokes `electron-builder` to bundle `.output/`, unpacked native modules, and binary dependencies into standalone platform installers.

---

## Development Mode (`npm run electron-dev`)

For desktop development, Rein runs Electron directly against the live Vite development server with Hot Module Reloading:

```bash
npm run electron-dev
```

This starts the Vite dev server with `vite dev --host` and launches Electron once the dev server port is reachable.