Rein can be used either as a standard web application or as a native desktop application. While the web version runs directly in the browser, the Electron build packages the frontend together with the production server into a single desktop application.

Electron primarily acts as a lightweight wrapper around the existing web application. It launches the bundled Nitro server, opens a native application window, and manages the application's lifecycle.

---

## Application Startup

The Electron main process (`electron/main.cjs`) is responsible for:

1. Loading the server configuration.
2. Enforcing a single running instance.
3. Starting the bundled Nitro server.
4. Waiting for the server to become available.
5. Opening the Electron window.
6. Shutting down the server when the application exits.

The startup sequence is:

```text
Launch Electron
       │
       ▼
Load Configuration
       │
       ▼
Acquire Single Instance Lock
       │
       ▼
Start Nitro Server
       │
       ▼
Wait for Server
       │
       ▼
Create BrowserWindow
       │
       ▼
Load http://localhost:<port>
```

---

## Configuration

At startup, Electron reads `src/server-config.json` to determine the address and port on which the bundled server should run.

Supported configuration values are:

| Option | Description | Default |
|---------|-------------|---------|
| `host` | Network interface for the Nitro server | `0.0.0.0` |
| `frontendPort` | Port used by both the server and embedded browser | `3000` |

If the configuration file is unavailable or missing fields, Electron automatically falls back to these default values.

---

## Single Instance Enforcement

Rein allows only one desktop instance to run at a time.

Electron uses its built-in **Single Instance Lock** to prevent multiple copies of the application from starting simultaneously. If another instance is launched while one is already running, the new process exits immediately.

This avoids conflicts such as:

- multiple bundled servers attempting to use the same port,
- duplicated screen capture sessions,
- multiple tray or application windows,
- inconsistent configuration state.

---

## Starting the Server

Unlike development mode, the desktop application does not rely on a Vite development server.

Instead, Electron launches the bundled Nitro production server that is generated during the build process.

```text
Electron
     │
     ▼
.output/server/index.mjs
     │
     ▼
Nitro HTTP Server
     │
     ▼
localhost:<port>
```

The server process is started as a child process with the configured host and port passed through environment variables.

Before opening the application window, Electron repeatedly checks whether the HTTP server is responding. Once the server becomes available, the frontend is loaded.

Waiting for the server prevents the application from displaying a blank page while the backend is still starting.

---

## BrowserWindow

Once the server is ready, Electron creates the application's native window.

The window:

- opens the local Rein frontend,
- provides native window management,
- and behaves like a standard desktop application while still rendering the React interface.

To improve startup appearance, the window is initially hidden and is only displayed after the `ready-to-show` event.

```text
Create Window
      │
      ▼
Load localhost
      │
      ▼
Frontend Ready
      │
      ▼
Show Window
```

This avoids the white flash that would otherwise appear while the page is loading.

---

## Application Shutdown

Electron manages the lifecycle of both the application window and the bundled server.

When the application exits:

1. The BrowserWindow closes.
2. The Nitro child process is terminated.
3. Electron shuts down.

On macOS, Electron follows the standard platform convention of keeping the application running after all windows have been closed. The user must explicitly quit the application to terminate the server.

---

## Build Configuration

Electron packaging is configured through the `build` section of `package.json`.

During packaging:

- the production Nitro build (`.output`) is bundled with the application,
- Electron resources are included,
- native dependencies are unpacked from the ASAR archive,
- platform-specific installers are generated.

Native modules such as **Koffi** and **node-datachannel** require direct filesystem access and therefore cannot execute from inside an ASAR archive. Rein uses `asarUnpack` so these modules remain accessible after installation.

Supported build targets are:

| Platform | Package Format |
|----------|----------------|
| Linux | AppImage |
| Windows | Portable executable |
| macOS | DMG |

---

## Build Process

Building the desktop application consists of two stages.

### 1. Build the application

```bash
npm run build
```

This generates the production frontend and Nitro server inside the `.output` directory.

### 2. Package Electron

```bash
npm run dist
```

`electron-builder` packages the application together with the generated `.output` directory into a platform-specific installer.

---

## Browser vs Electron

Rein supports both a browser-based workflow and a packaged desktop application.

| Feature | Browser (`npm run dev`) | Electron |
|---|---|---|
| Server | Vite development server | Bundled Nitro server |
| Frontend | Browser | Embedded BrowserWindow |
| Hot Module Reloading | ✅ | ❌ |
| Native desktop window | ❌ | ✅ |
| Automatic server startup | ❌ | ✅ |
| Development tools | ✅ | Configurable |

The browser version is intended for development, while the Electron build provides a self-contained desktop application suitable for end users.

---

## Electron Development

Electron development mode allows the desktop application to run against the Vite development server instead of the production build.

```bash
npm run electron-dev
```

This command launches two processes concurrently:

1. Starts the Vite development server.
2. Waits for the server to become available before launching Electron.

```text
Vite Dev Server
       │
       ▼
Wait for localhost
       │
       ▼
Launch Electron
       │
       ▼
Load Development Frontend
```

This workflow provides a native Electron environment while retaining the fast development experience of Vite, including hot reloading for frontend changes.