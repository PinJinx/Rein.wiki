Rein uses a lightweight **Node.js HTTP server** attached via Vite middleware or running in standalone Nitro production mode that powers all backend functionality, including WebRTC signaling, input dispatching, authentication, configuration, log streaming, and screen capture management.

---

# Server Entry Point

The HTTP server is attached through a custom Vite plugin in development or embedded into Nitro in production.

```ts
// vite.config.ts (simplified)
{
  name: "rein-server",
  async configureServer(server) {
    attachSignalingRoutes(server)
  },
  async configurePreviewServer(server) {
    attachSignalingRoutes(server)
  }
}
```

The plugin registers Rein's API routes before Vite's middleware by using:

```ts
server.middlewares.use(handleApiRequest)
// or httpServer.on("request", handleApiRequest)
```

As a result, every request to `/api/*` and WebSocket upgrades to `/ws` are handled directly by Rein.

---

# API Routes & WebSockets

The server exposes a compact set of REST endpoints and a WebSocket signaling endpoint.

| Method | Endpoint | Purpose | Authentication |
|---------|----------|---------|----------------|
| GET | `/api/host/ip` | Returns the host's LAN IP address | Token or localhost |
| POST | `/api/host/start` | Starts the GStreamer capture engine | Token or localhost |
| POST | `/api/host/stop` | Stops the GStreamer capture engine | Token or localhost |
| GET | `/api/host/status` | Returns the host engine status | Token or localhost |
| POST | `/api/auth/token` | Generates or returns active authentication token | Localhost only |
| POST | `/api/config` | Updates mouse sensitivity & scroll settings | Token or localhost |
| GET | `/api/debug/sessions` | Returns active WebRTC session snapshots | Token or localhost |
| POST | `/api/debug/report-latency` | Receives client RTT latency telemetry | Token or localhost |
| GET | `/api/debug/logs` | Opens Server-Sent Events stream for live server logs | Token or localhost |
| WS | `/ws` | WebSocket endpoint for WebRTC signaling (offer/answer/ICE) | Token parameter or localhost |

---

# Shared Server State

The server maintains runtime state using module-level singletons in `src/server/server.ts` and `src/server/webRTC.ts`.

```ts
// src/server/server.ts
let gstManager: GstManager | null = null
let webrtcManager: WebRTCManager | null = null
let hostStatus: "stopped" | "starting" | "running" | "error" = "stopped"
let lastReportedLatencyMs: number | null = null
const sseClients = new Set<ServerResponse>()
const logBuffer: string[] = [] // Replay buffer (max 500 lines)
```

These singletons handle:

- Active viewer sessions (`Map<string, ClientSession>`)
- Log streaming subscribers (`Set<ServerResponse>`)
- The active GStreamer child process
- Machine-wide network telemetry and RTT statistics

---

# Log Streaming (`SseTransport`)

Rein includes a custom Winston transport (`SseTransport`) in `src/server/server.ts` that captures log output and streams it via **Server-Sent Events (SSE)** to clients connected to `/api/debug/logs`.

```ts
class SseTransport extends winston.transports.Stream {
  constructor() {
    // Captures log chunks, formats SSE payloads, maintains a 500-entry replay buffer,
    // and writes to all active sseClients connections.
  }
}
```

When the Debug Dashboard (`/debug`) opens, connecting to `/api/debug/logs` immediately replays historical log entries before streaming live log events.

---

# WebRTC & UDP Engine (`WebRTCManager`)

The `WebRTCManager` (`src/server/webRTC.ts`) manages:

1. **WebSocket Signaling Server**: Mounted on HTTP server `upgrade` event for `/ws`. Validates tokens and handles SDP offer/answer exchange using `werift`.
2. **UDP Socket Listener**: Binds to `127.0.0.1:5004` (`RTP_HOST`, `RTP_PORT`). Receives incoming RTP H.264 packets from GStreamer and broadcasts them to all active client peer connections via `videoTrack.writeRtp(msg)`.
3. **DataChannel Dispatch**: Registers `input-unordered` and `input-ordered` DataChannels, forwards incoming messages to `InputHandler`, and responds to `ping` messages with `pong` heartbeats.

---

# Host Status Management

Host status represents the state of the GStreamer capture engine and WebRTC manager.

```text
stopped ──► starting ──► running
               │            │
               ▼            ▼
             error ◄── (UDP/Capture failure)
```

| State | Description |
|--------|-------------|
| `stopped` | Capture engine is idle |
| `starting` | GStreamer process is initializing |
| `running` | GStreamer is actively capturing and sending RTP packets |
| `error` | GStreamer spawn failed or UDP socket encountered an error |

`getEffectiveHostStatus()` checks both `hostStatus` and `webrtcManager.hasError()`, automatically reporting `"error"` if the UDP socket fails to bind or encounters an unrecoverable socket error.

---

# Configuration Management

Server configuration is stored in `src/server-config.json`.

```json
{
  "host": "0.0.0.0",
  "frontendPort": 3000,
  "address": "",
  "inputThrottleMs": 8,
  "sensitivity": 1.0,
  "invertScroll": false
}
```

When client devices send updates via `POST /api/config`, `WebRTCManager.updateConfig()` propagates mouse sensitivity and scroll inversion in real time to all active `InputHandler` instances without requiring a server restart.

---

# LAN IP Detection

To determine the host's LAN IP address for QR code generation, Rein opens a temporary UDP socket and connects to a public IP (`1.1.1.1:1`) without sending any packets.

```ts
const socket = dgram.createSocket("udp4")
socket.connect(1, "1.1.1.1", () => {
  const ip = socket.address().address
  // Returns host LAN IP
})
```

This allows the operating system kernel to select the correct local network interface based on its routing table.