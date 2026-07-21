# Architecture Overview

Rein follows a layered peer-to-peer architecture where high-frequency data is exchanged directly between the client and host, with the server serving purely as a signaling broker.

---

## System Diagram

```mermaid
flowchart TD
    subgraph DESKTOP["🖥️ Desktop (Host)"]
        subgraph WRAPPER["App Wrapper (Electron / Browser)"]
            MAIN["Electron Main Process\nSpawns Nitro server\nPolls until ready\nOpens BrowserWindow"]
            RENDERER["Embedded Browser\nSettings UI\nWebRTC video peer endpoint"]
        end

        subgraph NITRO["Nitro / Vite HTTP Server (Node.js)"]
            direction TB
            IP_DETECT["IP Detection\ndgram UDP → 1.1.1.1:1\nreads socket.address()\nreturns LAN IP (no packets sent)"]
            HTTP_ROUTES["HTTP API\nGET  /api/host/ip\nPOST /api/auth/token\nPOST /api/config\nGET  /api/webrtc/events (SSE)\nPOST /api/webrtc/offer|answer|ice|whip"]
            TOKEN_STORE["Token Store\ncrypto.randomUUID()\nTimingSafeEqual compare\n10-day expiry\npersisted → tokens.json"]
            INPUT_HANDLER["InputHandler\nThrottle 8ms\nSanitize & dispatch\nPlatform injector bridge"]
            INPUT_PC["InputPeerConnection\nnode-datachannel\nSCTP delayedSack=0\nDataChannel → InputHandler"]
            HOST_RUNNER["HostRunner\nManages GstManager pool\nper-session lifecycle"]
            GST_MANAGER["GstManager\nspawn gst-launch-1.0\nWHIP sink → SSE gateway"]
            CAPTURE["CaptureProvider\nLinux: ximagesrc / pipewiresrc\nmacOS: avfvideosrc\nWindows: d3d11screencapturesrc"]
        end

        subgraph DRIVERS["Platform Input Drivers"]
            LINUX_DRV["LinuxInputInjector\n/dev/uinput\nVirtual Mouse + KB + Touch"]
            MAC_DRV["MacInputInjector\nCoreGraphics CGEvent"]
            WIN_DRV["WindowsInputInjector\nSendInput + Synthetic Pointer"]
        end
    end

    subgraph PHONE["📱 Phone / Tablet (Viewer)"]
        direction TB
        SETTINGS_PAGE["Settings Page\nQR Code generator\nSensitivity / theme sliders\nPort config form"]
        TRACKPAD_PAGE["Trackpad Page\nTouchArea → gesture hook\nScreenMirror video element\nExtraKeys / ControlBar"]
        CONN_PROVIDER["ConnectionProvider (React Context)\nManages dual DataChannel refs\nPing/pong latency heartbeat\nChannel routing logic"]
        WEB_RTC_HOOK["useWebRtcStream Hook\nSession provisioning (POST /api/session)\nvideoPc — recvonly transceiver\ninputPc — 2× DataChannels\nSSE event bridge\nWatchdog (4s freeze detect)"]
        GESTURE_HOOK["useTrackpadGesture Hook\n1-finger → move\n2-finger → scroll / pinch-zoom\ntap → click (1/2/3 finger)\nlong-press → drag"]
    end

    subgraph WEBRTC["⚡ WebRTC P2P (LAN direct)"]
        DC_UNORDERED["DataChannel — unordered\nmaxRetransmits=0\nmove · scroll · zoom · touch\nUDP-like — drop stale frames"]
        DC_ORDERED["DataChannel — ordered\nkey · text · combo · copy · paste\nTCP-like — guaranteed delivery"]
        MEDIA_TRACK["MediaTrack — video\nH.264 (macOS) / VP8 (Linux/Win)\nGStreamer hardware-encode\n2.5 Mbps / 30 fps"]
    end

    %% Boot sequence
    MAIN -->|"1. spawn"| NITRO
    NITRO -->|"ready signal"| MAIN
    MAIN -->|"opens"| RENDERER

    %% IP & token
    RENDERER -->|"GET /api/host/ip"| IP_DETECT
    RENDERER -->|"POST /api/auth/token\n(localhost only)"| TOKEN_STORE
    TOKEN_STORE -->|"{ token }"| RENDERER
    RENDERER -->|"encode QR"| SETTINGS_PAGE

    %% Phone scans and connects
    SETTINGS_PAGE -->|"scan → /trackpad?token=…"| WEB_RTC_HOOK
    WEB_RTC_HOOK -->|"POST /api/session"| HTTP_ROUTES
    WEB_RTC_HOOK -->|"GET /api/webrtc/events (SSE)"| HTTP_ROUTES
    WEB_RTC_HOOK -->|"POST /api/webrtc/input-offer"| INPUT_PC

    %% GStreamer video path
    HTTP_ROUTES -->|"trigger pipeline"| HOST_RUNNER
    HOST_RUNNER --> GST_MANAGER
    GST_MANAGER --> CAPTURE
    GST_MANAGER -->|"WHIP POST → SSE offer"| HTTP_ROUTES
    HTTP_ROUTES -->|"SSE offer event"| WEB_RTC_HOOK
    WEB_RTC_HOOK -->|"POST /api/webrtc/answer"| HTTP_ROUTES

    %% P2P established
    WEB_RTC_HOOK <-->|"P2P ICE connected"| RENDERER
    CONN_PROVIDER --- DC_UNORDERED
    CONN_PROVIDER --- DC_ORDERED
    RENDERER --- MEDIA_TRACK

    %% Input path
    GESTURE_HOOK -->|"move/scroll/zoom"| DC_UNORDERED
    TRACKPAD_PAGE -->|"key/text/combo"| DC_ORDERED
    DC_UNORDERED -->|"forwarded"| INPUT_PC
    DC_ORDERED -->|"forwarded"| INPUT_PC
    INPUT_PC --> INPUT_HANDLER
    INPUT_HANDLER --> LINUX_DRV
    INPUT_HANDLER --> MAC_DRV
    INPUT_HANDLER --> WIN_DRV

    %% Screen mirror
    MEDIA_TRACK -->|"P2P — server never handles frames"| TRACKPAD_PAGE

    %% Drivers
    LINUX_DRV -->|"/dev/uinput write"| DESKTOP
    MAC_DRV -->|"CGEvent post"| DESKTOP
    WIN_DRV -->|"SendInput call"| DESKTOP
```

---

## Key Architectural Decisions

### 1. WebRTC Peer Connections

Rein uses **two distinct `RTCPeerConnection` objects** per session:

| Connection | Purpose | Channels |
|---|---|---|
| `videoPc` | Receives the GStreamer screen capture | `recvonly` video transceiver |
| `inputPc` | Carries input events from phone to desktop | 2× DataChannels (ordered + unordered) |

This split avoids the overhead of DTLS/ICE for DataChannels on the same connection that also carries a heavy video track.

### 2. Dual Input DataChannels

| Channel | Used For |
|---|---|
| `input-unordered`  | `mouse movement`, `scroll`, `zoom`, `touch` |
| `input-ordered` | `keypresses`, `text`, `key combos`, `copy`, `paste` |

Different types of input have different reliability requirements. Mouse movement is sent over **UDP**, where dropping an occasional packet is acceptable because only the latest cursor position matters. Keyboard events, on the other hand, are sent over a **reliable channel** to ensure every key press and release is delivered correctly.

The `ConnectionProvider` automatically routes each event to the appropriate channel and seamlessly falls back to the other channel if one is temporarily unavailable.

### 3. Server-Sent Events (SSE)

The signaling channel is implemented as a **Server-Sent Events (SSE)** stream over Vite/Nitro HTTP server. Events pushed through `pushEvent()` carry:

- `offer` — GStreamer SDP offer (video)
- `answer` — browser SDP answer (video)
- `host-ice` / `viewer-ice` — ICE candidates for video
- `input-answer` — server SDP answer to input offer
- `input-ice` — ICE candidates for input
- `stream-error` — pipeline failure notifications
- `session-closed` — session teardown

### 4. WHIP for GStreamer
For screen sharing, Rein uses GStreamer with the WHIP (WebRTC-HTTP Ingestion Protocol) standard. GStreamer's whipclientsink creates a WebRTC connection by sending an SDP offer to the /api/webrtc/whip endpoint. The server exchanges the necessary signaling messages with the browser and returns the SDP answer, allowing the peer connection to be established. This handles the server-side portion of the screen-sharing pipeline.

### 5. No External Servers

All communication is **LAN-only** ie, no ICE servers are configured. This is intentional: Rein is a local-first tool and makes a strong privacy guarantee that no data ever leaves your network.

---

## Boot Sequence (Step by Step)

```
1. npm run dev / Electron app.whenReady()
   └─ Vite dev server starts on port 3000 (or configured port)
   └─ Electron spawns Nitro production server, polls HTTP until ready

2. Browser opens localhost:3000/settings
   └─ Settings page loads
   └─ Calls GET /api/host/ip → reads LAN IP via dgram UDP trick
   └─ Calls POST /api/auth/token (localhost-only) → generates/returns token
   └─ Encodes QR: http://<LAN_IP>:<PORT>/trackpad?token=<TOKEN>

3. User scans QR with phone
   └─ /trackpad page loads on phone
   └─ useWebRtcStream: POST /api/session → gets sessionId
   └─ Opens SSE: GET /api/webrtc/events?sessionId=...
   └─ Creates videoPc (recvonly) and inputPc (DataChannels)
   └─ Sends POST /api/webrtc/input-offer (inputPc SDP)

4. Server receives session creation
   └─ Calls ensureHostRunnerActive()
   └─ HostRunner creates GstManager for this sessionId
   └─ GstManager.start() → CaptureProvider.initialize()
   └─ Spawns gst-launch-1.0 with WHIP sink

5. GStreamer WHIP handshake
   └─ POST /api/webrtc/whip?sessionId=...  (GStreamer offer)
   └─ Server pushes "offer" event on SSE
   └─ Browser answers → POST /api/webrtc/answer
   └─ Server's WHIP handler resolves with SDP answer → GStreamer connected

6. Input DataChannel handshake
   └─ Server creates InputPeerConnection (node-datachannel)
   └─ Processes inputPc offer → creates answer
   └─ Pushes "input-answer" event on SSE → browser adds remote description

7. All channels open — system is live
   └─ Touch gestures → DataChannel → InputHandler → OS driver
   └─ GStreamer frames → MediaTrack → <video> element on phone
```

---

## Component Responsibilities (Quick Reference)

| Component | File | Responsibility |
|---|---|---|
| HTTP Router | `src/server/server.ts` | Route matching, `AsyncLocalStorage` context, error handling |
| API Handlers | `src/server/api/apiHandlers.ts` | All REST endpoint logic |
| API State | `src/server/api/apiState.ts` | Shared in-memory state (sessions, SSE clients, runner) |
| Token Store | `src/server/tokenStore.ts` | Token CRUD, timing-safe compare, file persistence |
| Input PC | `src/server/api/InputPeerConnection.ts` | node-datachannel peer, SCTP tuning, InputHandler bridge |
| Input Handler | `src/server/InputHandler.ts` | Validation, throttle, dispatch to platform injector |
| Host Runner | `src/server/gstreamer/hostRunner.ts` | GstManager pool lifecycle |
| Gst Manager | `src/server/gstreamer/gstManager.ts` | gst-launch-1.0 spawn, WHIP integration, fallback |
| Capture Provider | `src/server/gstreamer/captureProvider.ts` | Platform capture source factory |
| Linux Driver | `src/server/drivers/linux/index.ts` | /dev/uinput virtual devices |
| macOS Driver | `src/server/drivers/mac/index.ts` | CoreGraphics CGEvent injection |
| Windows Driver | `src/server/drivers/windows/index.ts` | SendInput + Synthetic Pointer API |
| Connection Provider | `src/contexts/ConnectionProvider.tsx` | React context: dual DC routing, ping/pong |
| useWebRtcStream | `src/hooks/useWebRtcStream.ts` | Full WebRTC lifecycle, reconnect, watchdog |
| useTrackpadGesture | `src/hooks/useTrackpadGesture.ts` | Touch gesture state machine |
| Settings Page | `src/routes/settings.tsx` | QR generation, token fetch, config UI |
| Trackpad Page | `src/routes/trackpad.tsx` | Main remote control UI |
| Electron Main | `electron/main.cjs` | App wrapper, server spawn, BrowserWindow |
