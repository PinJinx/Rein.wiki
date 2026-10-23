This guide covers everything needed to get Rein running locally, contribute code, and test across platforms.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Node.js | ≥ 20 | LTS recommended |
| npm | Bundled with Node | |
| GStreamer | 1.20+ | Required for desktop capture and audio relay |
| Linux: uinput access | — | Required for virtual mouse/keyboard/gamepad injection (`@imxade/inject/linux`) |
| macOS: Accessibility | — | Required for CoreGraphics input injection (`@imxade/inject/mac`) |
| Windows: ViGEmBus | — | Optional: required for virtual Xbox 360 controller emulation (`@imxade/inject/windows`) |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/AOSSIE-Org/Rein.git
cd Rein

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# Linux/macOS:
open http://localhost:3000/settings
# Windows:
start http://localhost:3000/settings
```

---

## Platform-Specific Setup

### Linux

Rein uses `/dev/uinput` via `@imxade/inject/linux` to create virtual input devices. Setup is required once:

```bash
# Create the uinput group
sudo groupadd -f uinput

# Set device permissions
sudo tee /etc/udev/rules.d/99-rein.rules <<EOF
KERNEL=="uinput", MODE="0660", GROUP="uinput"
EOF

# Add your user to the group
sudo usermod -aG uinput $USER

# Reload rules
sudo udevadm control --reload-rules
sudo udevadm trigger

# Log out and back in, then verify:
ls -l /dev/uinput
# Should show: crw-rw---- 1 root uinput ... /dev/uinput
```

#### GStreamer on Linux

Install GStreamer tools and plugin sets via your package manager:

```bash
# Ubuntu / Debian
sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav gstreamer1.0-pulseaudio

# Fedora / RHEL
sudo dnf install gstreamer1 gstreamer1-plugins-base gstreamer1-plugins-good \
  gstreamer1-plugins-bad-free gstreamer1-plugins-ugly gstreamer1-libav

# Arch Linux
sudo pacman -S gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav
```

#### Wayland (PipeWire + XDG Desktop Portal)

For Wayland sessions, ensure PipeWire and the desktop portal are running:
```bash
systemctl --user status pipewire pipewire-pulse
systemctl --user status xdg-desktop-portal
```

If the portal is not running, start it:
```bash
systemctl --user start xdg-desktop-portal
```

#### Nix / NixOS

A `shell.nix` is provided in the repository root:
```bash
nix-shell
npm install
npm run dev
```

### macOS

Grant Accessibility permission to your terminal or IDE:
```
System Settings → Privacy & Security → Accessibility → Add your terminal / IDE / Rein
```

Also grant Screen Recording permissions under:
```
System Settings → Privacy & Security → Screen Recording → Add your terminal / IDE / Rein
```

### Windows

Install GStreamer for Windows (MSVC build recommended) and add its `bin` directory to your system `PATH`.

For virtual gamepad controller testing on Windows, install the [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) driver. Rein automatically links against the bundled `bin/vigme/ViGEmClient.dll`.

---

## NPM Scripts

| Script | Command | Description |
|---|---|---|
| `predev` | `biome check . --write` | Auto-format before running development server |
| `dev` | `vite dev --host` | Start Vite dev server with HTTP REST signaling middleware |
| `build` | `vite build` | Production build → `.output/` (TanStack Start + Nitro) |
| `start` | `vite preview --host --open` | Preview production build |
| `electron` | `npx electron .` | Run Electron against compiled production build |
| `electron-dev` | `concurrently ...` | Run Electron concurrently with Vite dev server (HMR enabled) |
| `dist` | `electron-builder` | Package Electron desktop app installers |
| `test` | `vitest run` | Run Vitest unit tests |
| `check` | `biome check .` | Run Biome lint & format check (CI task) |
| `check:fix` | `biome check . --write` | Auto-fix all Biome lint and formatting issues |

---

## Project Structure

```
Rein/
├── bin/
│   └── vigme/
│       └── ViGEmClient.dll       # Bundled ViGEm client DLL for Windows virtual gamepad
├── electron/
│   └── main.cjs                  # Electron main process & server utilityProcess launcher
├── public/                       # Static web assets & icons
├── src/
│   ├── components/
│   │   ├── FileTransfer/         # Bidirectional file transfer modal & directory explorer
│   │   │   └── SendFileComponent.tsx
│   │   ├── Gamepad/              # Virtual gamepad overlay & layout settings
│   │   │   ├── GamepadLayoutSettings.tsx
│   │   │   └── GamepadOverlay.tsx
│   │   ├── NotFound/             # 404 Not Found route fallback
│   │   │   └── NotFound.tsx
│   │   ├── Settings/             # Client & server settings tabs
│   │   │   ├── ClientTab.tsx
│   │   │   └── ServerTab.tsx
│   │   ├── ThemePicker/          # DaisyUI theme selector
│   │   │   └── ThemePicker.tsx
│   │   └── Trackpad/             # Remote trackpad UI components
│   │       ├── Buffer.tsx        # Active modifier buffer display
│   │       ├── ControlBar.tsx    # Click, scroll, copy, paste, and modifier toggle bar
│   │       ├── ErrorComponent.tsx# Connection and driver error banners
│   │       ├── ExtraKeys.tsx     # On-screen special desktop key tray
│   │       ├── ScreenMirror.tsx  # Video mirror, letterboxing, absolute coordinate mapping
│   │       └── TouchArea.tsx     # Trackpad touch gesture interaction surface
│   ├── contexts/
│   │   ├── ConnectionProvider.tsx# Dual DataChannel routing, ping/pong latency measurement
│   │   ├── DebugContext.tsx      # Client log capture & debug context provider
│   │   └── FileShareContext.tsx  # Remote directory explorer state and file SSE event listener
│   ├── hooks/
│   │   ├── useMouseInput.ts      # Direct physical mouse capture, pointer lock, wheel scroll
│   │   ├── useRemoteConnection.ts# Remote input message dispatcher hook
│   │   ├── useTrackpadGesture.ts # Touch gesture state machine & scroll axis locking
│   │   └── useWebRtcStream.ts    # REST + SSE signaling, RTCPeerConnection, freeze watchdog
│   ├── routes/
│   │   ├── __root.tsx            # TanStack Router root layout
│   │   ├── index.tsx             # Redirect to /settings
│   │   ├── settings.tsx          # Settings UI & pairing QR code generator
│   │   ├── trackpad.tsx          # Main remote trackpad control interface
│   │   ├── gamepad.tsx           # Virtual gamepad controller interface
│   │   └── debug.tsx             # Host telemetry chart, sessions list, live log console
│   ├── server/
│   │   ├── drivers/
│   │   │   ├── keyMap.ts         # Platform-independent key name → native scancode mapper
│   │   │   ├── utils.ts          # Non-linear pointer acceleration calculations
│   │   │   ├── linux/            # Linux uinput driver via @imxade/inject/linux (mouse, abs pointer, kb, touch, gamepad)
│   │   │   ├── mac/              # macOS CoreGraphics & IOHIDUserDevice driver via @imxade/inject/mac
│   │   │   └── windows/          # Windows SendInput, Synthetic Pointer, & ViGEmBus driver via @imxade/inject/windows
│   │   ├── gstreamer/
│   │   │   ├── captureProvider.ts# Platform screen capture source factory (X11, Wayland, DXGI, AVF)
│   │   │   ├── gstManager.ts     # gst-launch-1.0 process manager (x264enc + opusenc + udpsink)
│   │   │   └── utils.ts          # Wayland XDG Desktop Portal D-Bus integration
│   │   ├── signalling/
│   │   │   ├── server.ts         # REST API router, Vite/Nitro middleware attachment, lifecycle
│   │   │   ├── webRTC.ts         # werift WebRTCManager, track setup, session coordinator
│   │   │   ├── utils.ts          # Authentication check and body parsing helpers
│   │   │   └── handlers/
│   │   │       ├── rtc.ts        # Signaling handlers (offer, answer, ice, session-sse, session)
│   │   │       ├── udpSocket.ts  # UdpSocketManager: dual sockets on 5004 (video) & 5006 (audio)
│   │   │       ├── sessionStore.ts# Client session state, disconnect timers, event dispatch
│   │   │       ├── fileShare.ts  # Directory browser, multipart file uploads, downloads, SSE
│   │   │       └── debug.ts      # Telemetry snapshots, latency reporting, Winston SSE stream
│   │   ├── clipboard.ts          # Host system clipboard read/write (pbcopy/pbpaste, PS, wl-clipboard)
│   │   ├── constants.ts          # Server port, buffer sizes, and motion constants
│   │   ├── InputHandler.ts       # 8ms throttle, gesture sanitization, driver dispatch
│   │   ├── nitro-plugin.ts       # Production Nitro HTTP server listener patch
│   │   ├── tokenStore.ts         # Token CRUD, timing-safe compare, tokens.json persistence
│   │   └── types.ts              # Core input message and driver interface types
│   ├── utils/
│   │   ├── binPaths.ts           # Bundled binary resolution helper
│   │   ├── configHelper.ts       # Writable configuration directory and file helpers
│   │   ├── i18n.ts               # Key-value internationalization helper
│   │   ├── logger.ts             # Winston logger instance
│   │   ├── net.ts                # UDP socket LAN IP detection & loopback address check
│   │   ├── safeLocalStorage.ts   # SSR-safe localStorage wrapper
│   │   └── welcome.ts            # CLI startup welcome banner
│   ├── config.tsx                # App UI constants (themes, storage keys)
│   ├── router.tsx                # TanStack Router setup
│   ├── routeTree.gen.ts          # Auto-generated TanStack route tree
│   ├── server-config.json        # Server configuration template
│   ├── styles.css                # Global Tailwind CSS styles
│   └── types.tsx                 # Global frontend TypeScript types
├── biome.json                    # Biome linter/formatter config
├── package.json
├── shell.nix                     # Nix development environment
├── tsconfig.json
└── vite.config.ts                # Vite build config + signaling middleware plugin
```

---

## Testing

### Unit Tests
```bash
npm run test
```
Rein uses [Vitest](https://vitest.dev/). Test suites include:
- `src/server/gamepad.test.ts`: Virtual gamepad input validation and axis throttling tests
- `src/server/clipboard.test.ts`: Clipboard copy and paste handling tests
- `src/server/drivers/linux/linux-driver.test.ts`: Linux uinput injector tests
- `src/utils/safeLocalStorage.test.ts`: Safe local storage fallback tests

### Linting and Formatting
```bash
npm run check        # Check lint and formatting (what CI runs)
npm run check:fix    # Auto-fix lint and formatting issues
```

---

## Contributing Workflow

1. Join the [Discord server](https://discord.com/invite/C8wHmwtczs) (`Project -> Rein` channel) — **mandatory**.
2. Reference issues using `#<number>` in PR titles and descriptions.
3. Keep pull requests focused on a single feature or bug fix.
4. Before submitting a PR, ensure `npm run check`, `npm run test`, and `npm run build` pass locally.
