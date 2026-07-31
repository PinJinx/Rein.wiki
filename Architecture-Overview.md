Rein follows a layered peer-to-peer architecture where high-frequency data is exchanged directly between the client and host, with the server serving as a signaling broker and WebRTC media relay.

---

## System Diagram

```mermaid
flowchart TD
    subgraph DESKTOP["🖥️ Desktop (Host)"]
        subgraph WRAPPER["App Wrapper (Electron / Browser)"]
            MAIN["Electron Main Process\nSpawns server\nPolls until ready\nOpens BrowserWindow"]
            RENDERER["Embedded Browser\nSettings UI\nDebug Dashboard (/debug)"]
        end

        subgraph SERVER["Node.js / Vite HTTP Server"]
            direction TB
            IP_DETECT["IP Detection\ndgram UDP → 1.1.1.1:1\nreads socket.address()\nreturns LAN IP"]
            HTTP_ROUTES["HTTP API & Static Middleware\nGET  /api/host/ip\nPOST /api/auth/token\nPOST /api/config\nPOST /api/host/start|stop\nGET  /api/host/status\nGET  /api/debug/sessions\nPOST /api/debug/report-latency\nGET  /api/debug/logs (SSE)"]
            WS_SERVER["WebSocket Signaling Server\nws://<host>:<port>/ws?token=...\nHandles SDP offer/answer\nand ICE candidate exchange"]
            TOKEN_STORE["Token Store\ncrypto.randomUUID()\nTimingSafeEqual compare\n10-day expiry\npersisted → tokens.json"]
            INPUT_HANDLER["InputHandler\nThrottle 8ms\nSanitize & dispatch\nPlatform injector bridge"]
            WEBRTC_MGR["WebRTCManager (werift)\nSingle RTCPeerConnection per viewer\nH.264 Video Track + Dual DataChannels\nUDP Socket Listener (127.0.0.1:5004)"]
            GST_MANAGER["GstManager\nspawn gst-launch-1.0\nx264enc + rtph264pay\nudpsink → 127.0.0.1:5004"]
            CAPTURE["CaptureProvider\nLinux X11: ximagesrc\nLinux Wayland: pipewiresrc\nmacOS: avfvideosrc\nWindows: d3d11screencapturesrc"]
        end

        subgraph DRIVERS["Platform Input Drivers"]
            LINUX_DRV["LinuxInputInjector\n/dev/uinput (Koffi)\nVirtual Mouse + KB + Touch"]
            MAC_DRV["MacInputInjector\nCoreGraphics CGEvent"]
            WIN_DRV["WindowsInputInjector\nSendInput + Synthetic Pointer"]
        end
    end

    subgraph PHONE["📱 Phone / Tablet (Viewer)"]
        direction TB
        SETTINGS_PAGE["Settings Page\nQR Code generator\nSensitivity / theme sliders\nPort config form"]
        TRACKPAD_PAGE["Trackpad Page\nTouchArea → gesture hook\nScreenMirror video element\nExtraKeys / ControlBar"]
        CONN_PROVIDER["ConnectionProvider (React Context)\nManages dual DataChannel refs\nPing/pong latency heartbeat\nChannel routing logic"]
        WEB_RTC_HOOK["useWebRtcStream Hook\nWebSocket connection (/ws?token=...)\nSingle RTCPeerConnection\nvideoTrack + 2× DataChannels\nVideo watchdog (15s freeze detect)\nAuto-reconnect with backoff"]
        GESTURE_HOOK["useTrackpadGesture Hook\n1-finger → move\n2-finger → scroll / pinch-zoom\ntap → click (1/2/3 finger)\nlong-press → drag"]
    end

    subgraph WEBRTC["⚡ WebRTC Direct Delivery"]
        DC_UNORDERED["DataChannel — unordered\nmaxRetransmits=0\nmove · scroll · zoom · touch\nUDP-like — drop stale frames"]
        DC_ORDERED["DataChannel — ordered\nkey · text · combo · copy · paste · ping/pong\nTCP-like — guaranteed delivery"]
        MEDIA_TRACK["MediaTrack — video\nH.264 Baseline Profile\nGStreamer hardware/software encode\nUDP 127.0.0.1:5004 → werift writeRtp()"]
    end

    %% Boot sequence
    MAIN -->|"1. spawn"| SERVER
    SERVER -->|"ready signal"| MAIN
    MAIN -->|"opens"| RENDERER

    %% IP & token
    RENDERER -->|"GET /api/host/ip"| IP_DETECT
    RENDERER -->|"POST /api/auth/token\n(localhost only)"| TOKEN_STORE
    TOKEN_STORE -->|"{ token }"| RENDERER
    RENDERER -->|"encode QR"| SETTINGS_PAGE

    %% Phone scans and connects
    SETTINGS_PAGE -->|"scan → /trackpad?token=…"| WEB_RTC_HOOK
    WEB_RTC_HOOK -->|"WebSocket /ws?token=..."| WS_SERVER
    WS_SERVER <-->|"SDP Offer / Answer & ICE"| WEBRTC_MGR

    %% GStreamer video path
    SERVER -->|"start engine"| GST_MANAGER
    GST_MANAGER --> CAPTURE
    GST_MANAGER -->|"RTP/H.264 UDP"| WEBRTC_MGR

    %% P2P / WebRTC established
    WEBRTC_MGR <-->|"WebRTC ICE connected"| WEB_RTC_HOOK
    CONN_PROVIDER --- DC_UNORDERED
    CONN_PROVIDER --- DC_ORDERED
    WEBRTC_MGR --- MEDIA_TRACK
    MEDIA_TRACK --> TRACKPAD_PAGE

    %% Input path
    GESTURE_HOOK -->|"move/scroll/zoom/touch"| DC_UNORDERED
    TRACKPAD_PAGE -->|"key/text/combo/copy/paste"| DC_ORDERED
    DC_UNORDERED -->|"forwarded"| WEBRTC_MGR
    DC_ORDERED -->|"forwarded"| WEBRTC_MGR
    WEBRTC_MGR --> INPUT_HANDLER
    INPUT_HANDLER --> LINUX_DRV
    INPUT_HANDLER --> MAC_DRV
    INPUT_HANDLER --> WIN_DRV

    %% Drivers
    LINUX_DRV -->|"/dev/uinput write"| DESKTOP
    MAC_DRV -->|"CGEvent post"| DESKTOP
    WIN_DRV -->|"SendInput call"| DESKTOP
```

---

## Key Architectural Decisions

### 1. Werift Node WebRTC Engine

Rein uses **`werift`** (a pure TypeScript implementation of WebRTC for Node.js) on the server. Each viewer session uses a single `RTCPeerConnection` instance containing:

| Connection Element | Purpose | Transport |
|---|---|---|
| `videoTrack` | Relays GStreamer H.264 screen capture to client | `MediaStreamTrack` (video/H264, clockRate 90000) |
| `dcUnordered` | Carries high-frequency touch/mouse movement | `RTCDataChannel` (`input-unordered`, `maxRetransmits=0`) |
| `dcOrdered` | Carries reliable events (keypresses, text, combos, ping/pong) | `RTCDataChannel` (`input-ordered`, `ordered=true`) |

Single-connection architecture eliminates the overhead of managing dual peer connections while ensuring synchronized video and input streams.

### 2. Dual Input DataChannels

| Channel | Used For |
|---|---|
| `input-unordered`  | `mouse movement`, `scroll`, `zoom`, `touch` |
| `input-ordered` | `keypresses`, `text`, `key combos`, `copy`, `paste`, `ping/pong` |

Different types of input have different reliability requirements. Mouse movement is sent over **unreliable/unordered DataChannels**, where dropping an occasional packet is acceptable because only the latest cursor position matters. Keyboard events and control commands are sent over a **reliable/ordered DataChannel** to ensure every key press, release, and text string is delivered correctly.

The `ConnectionProvider` automatically routes each event to the appropriate channel and seamlessly falls back to the other channel if one is temporarily unavailable.

### 3. WebSocket Signaling (`/ws`)

Signaling is conducted over a persistent **WebSocket connection** (`/ws?token=<token>`). Message types include:

- `offer` — Server-generated SDP offer (contains H.264 video track and input channels)
- `answer` — Browser-generated SDP answer
- `ice` — ICE candidates exchanged between browser and server
- `ping` / `pong` — Heartbeat messages to maintain WebSocket connectivity
- `error` — Host error reporting to viewer client

### 4. GStreamer Local UDP Relay

For screen sharing, Rein spawns a global GStreamer process (`GstManager`) that encodes captured desktop frames into H.264 video using `x264enc` (`tune=zerolatency`, `speed-preset=ultrafast`, `key-int-max=30`). Encoded RTP packets are transmitted via `udpsink` to `127.0.0.1:5004` (`RTP_HOST`, `RTP_PORT`).

The `WebRTCManager` binds a local UDP socket to `127.0.0.1:5004`, receives incoming RTP packets, and writes them directly into `videoTrack.writeRtp(msg)` for all connected client sessions.

### 5. No External Servers

All communication is **LAN-only**. STUN server (`stun:stun.l.google.com:19302`) is configured for ICE candidate gathering on local networks. Rein makes a strong privacy guarantee that no screen media ever leaves your local network.

---

## Boot Sequence (Step by Step)

```
1. npm run dev / Electron app.whenReady()
   └─ Vite dev server / Nitro server starts on port 3000 (or configured port)
   └─ Electron spawns production server, polls HTTP until ready

2. Browser opens localhost:3000/settings
   └─ Settings page loads
   └─ Calls GET /api/host/ip → reads LAN IP via dgram UDP trick
   └─ Calls POST /api/auth/token (localhost-only) → generates/returns token
   └─ Encodes QR: http://<LAN_IP>:<PORT>/trackpad?token=<TOKEN>

3. User scans QR with phone
   └─ /trackpad page loads on phone
   └─ Extracts token from URL or localStorage
   └─ useWebRtcStream opens WebSocket: ws://<LAN_IP>:<PORT>/ws?token=<TOKEN>
   └─ Creates browser RTCPeerConnection

4. Server receives WebSocket connection
   └─ Verifies token authentication
   └─ Creates client session in WebRTCManager (werift RTCPeerConnection)
   └─ Attaches video MediaStreamTrack and creates dual DataChannels
   └─ Generates SDP offer → sends { type: "offer", sdp } over WebSocket

5. Signaling Handshake
   └─ Phone receives offer → pc.setRemoteDescription(offer)
   └─ Phone creates answer → pc.setLocalDescription(answer) → sends answer back over WS
   └─ Server sets remote description → exchanges ICE candidates over WS
   └─ WebRTC connection transitions to connected state

6. Input & Video Active
   └─ GStreamer captures screen → encodes H.264 → sends RTP over UDP to 127.0.0.1:5004
   └─ WebRTCManager UDP socket receives RTP → writes to videoTrack → client displays video
   └─ Touch gestures on phone → DataChannels → WebRTCManager → InputHandler → OS driver
```

---

## Component Responsibilities (Quick Reference)

| Component | File | Responsibility |
|---|---|---|
| Server Core | `src/server/server.ts` | HTTP API routes, middleware attachment, log SSE transport, lifecycle |
| WebRTC Manager | `src/server/webRTC.ts` | `werift` WebRTC manager, WebSocket server (`/ws`), UDP RTP packet relay |
| Token Store | `src/server/tokenStore.ts` | Token CRUD, timing-safe comparison, `tokens.json` persistence |
| Input Handler | `src/server/InputHandler.ts` | Validation, 8ms throttle, gesture conversion, platform driver dispatch |
| Gst Manager | `src/server/gstreamer/gstManager.ts` | `gst-launch-1.0` process management, x264enc pipeline, UDP sink |
| Capture Provider | `src/server/gstreamer/captureProvider.ts` | Platform capture source factory (X11, Wayland Portal, AVFoundation, DXGI) |
| Linux Driver | `src/server/drivers/linux/index.ts` | `/dev/uinput` virtual device creation via Koffi FFI |
| macOS Driver | `src/server/drivers/mac/index.ts` | CoreGraphics `CGEvent` system event injection |
| Windows Driver | `src/server/drivers/windows/index.ts` | Win32 `SendInput` + Synthetic Pointer API multi-touch injection |
| Connection Provider | `src/contexts/ConnectionProvider.tsx` | React context: dual DataChannel routing, ping/pong RTT latency measurement |
| Debug Context | `src/contexts/DebugContext.tsx` | React context: client log interception and buffer management |
| useWebRtcStream | `src/hooks/useWebRtcStream.ts` | WebSocket signaling, RTCPeerConnection lifecycle, video watchdog, auto-reconnect |
| useTrackpadGesture | `src/hooks/useTrackpadGesture.ts` | Touch gesture state machine (1/2/3-finger gestures, scroll lock, drag) |
| Settings Page | `src/routes/settings.tsx` | QR code generation, token auto-fetch, server & client settings UI |
| Trackpad Page | `src/routes/trackpad.tsx` | Remote trackpad UI, ScreenMirror, ControlBar, ExtraKeys |
| Debug Page | `src/routes/debug.tsx` | Real-time telemetry chart, session list, server/client SSE log console |
| Electron Main | `electron/main.cjs` | Desktop wrapper, single instance lock, server child process spawn, window lifecycle |

