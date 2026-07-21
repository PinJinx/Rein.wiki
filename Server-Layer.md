# Server Architecture

Rein uses a lightweight **Node.js HTTP server** that powers all backend functionality, including signaling, authentication, session management, configuration, and communication with the GStreamer streaming pipeline.

During development, the server is embedded into the Vite development server. In production, it runs as a standalone Nitro application. Regardless of the environment, the same API and request handling logic is used.

---

# Server Entry Point

The HTTP server is attached through a custom Vite plugin.

```ts
// vite.config.ts (simplified)
{
  name: "rein-server",
  async configureServer(server) {
    attachSignalingRoutes(server.httpServer)
  },
  async configurePreviewServer(server) {
    attachSignalingRoutes(server.httpServer)
  }
}
```

The plugin registers Rein's API routes before Vite's middleware by using:

```ts
server.prependListener("request", ...)
```

As a result, every request to `/api/*` is handled directly by Rein instead of Vite's static file server.

---

# API Routes

The server exposes a small set of REST endpoints responsible for configuration, authentication, signaling, and host management.

| Method | Endpoint | Purpose | Authentication |
|---------|----------|---------|----------------|
| GET | `/api/host/ip` | Returns the host's LAN IP | Token or localhost |
| POST | `/api/config` | Updates server configuration | Token or localhost |
| POST | `/api/session` | Creates a streaming session | Token or localhost |
| GET | `/api/session/:id` | Retrieves session information | Token or localhost |
| DELETE | `/api/session/:id` | Ends a session | Token or localhost |
| POST | `/api/webrtc/offer` | Browser submits SDP offer | Token or localhost |
| POST | `/api/webrtc/answer` | Browser submits SDP answer | Token or localhost |
| POST | `/api/webrtc/ice` | Exchanges ICE candidates | Token or localhost |
| GET | `/api/webrtc/events` | Opens the Server-Sent Events stream | Token or localhost |
| POST | `/api/host/start` | Starts the streaming host | Localhost only |
| POST | `/api/host/stop` | Stops the streaming host | Localhost only |
| GET | `/api/host/status` | Returns host status | Token or localhost |
| POST | `/api/webrtc/input-offer` | Creates the input WebRTC connection | Token or localhost |
| POST | `/api/auth/token` | Generates an authentication token | Localhost only |
| GET | `/api/auth/token` | Retrieves the current authentication token | Localhost only |
| POST | `/api/webrtc/gateway` | Internal signaling endpoint | Internal |
| POST | `/api/webrtc/whip` | Receives WHIP signaling from GStreamer | Token |

---

# Request Context

Rein uses Node.js **AsyncLocalStorage** to maintain request context throughout asynchronous operations.

This is primarily needed because Vite also processes HTTP responses. Without a shared request context, both Rein and Vite could attempt to write to the same response, causing duplicate headers or invalid responses.

Every incoming request is wrapped inside a dedicated context:

```ts
Promise.resolve()
  .then(() =>
    reinStorage.run(true, () =>
      route.handler(req, res, ...params)
    )
  )
```

Response helpers such as JSON responses and Server-Sent Events also execute inside this context to ensure only Rein writes to the response.

---

# Shared Server State

The server keeps runtime state in memory using module-level objects.

```ts
sessions
sseClients
inputConnections

hostStatus
runnerInstance
pendingConfigUpdates
```

These objects store:

- Active streaming sessions
- Connected SSE clients
- Input WebRTC peer connections
- Current host status
- Running GStreamer host instance
- Pending configuration changes

Because they exist once per Node.js process, they behave like application-wide singletons.

---

# Session Lifecycle

Each streaming session progresses through a simple lifecycle.

```text
pending
    ↓
offering
    ↓
answered
    ↓
connected
    ↓
closed
```

| State | Description |
|--------|-------------|
| Pending | Session has been created |
| Offering | GStreamer has generated an SDP offer |
| Answered | Browser has returned an SDP answer |
| Connected | ICE negotiation has completed |
| Closed | Session has ended |

---

# Server-Sent Events

Rein uses **Server-Sent Events (SSE)** to push signaling updates from the server to connected clients.

Whenever something changes, the server broadcasts an event to every client subscribed to that session.

```ts
pushEvent(sessionId, event, data)
```

Typical events include:

| Event | Purpose |
|--------|---------|
| `offer` | Sends GStreamer's SDP offer |
| `answer` | Delivers the browser's SDP answer |
| `host-ice` | Streams ICE candidates from the host |
| `viewer-ice` | Streams ICE candidates from the viewer |
| `input-answer` | Returns the input WebRTC SDP answer |
| `input-ice` | Sends ICE candidates for the input connection |
| `stream-error` | Reports streaming failures |
| `session-closed` | Notifies clients that a session ended |

---

# HostRunner

The **HostRunner** manages the GStreamer streaming process.

Rather than starting immediately when the server launches, it is created only when the first streaming session begins.

```ts
ensureHostRunnerActive(...)
```

During initialization the server:

1. Marks the host as starting.
2. Generates or retrieves an internal authentication token.
3. Starts the HostRunner.
4. Marks the host as running.

The generated token is used exclusively by GStreamer when authenticating requests to the WHIP endpoint. It is separate from the QR-code token used by mobile clients.

---

# Configuration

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

| Setting | Description |
|----------|-------------|
| `host` | Address the HTTP server binds to |
| `frontendPort` | HTTP server port |
| `address` | Optional manual LAN IP override |
| `inputThrottleMs` | Minimum interval between mouse updates |
| `sensitivity` | Mouse movement multiplier |
| `invertScroll` | Enables natural scrolling |

Configuration updates are first stored in memory to avoid triggering a Vite restart. They are written to disk only when the application exits.

---

# LAN IP Detection

To determine the host's LAN IP address, Rein opens a UDP socket and connects to a public address without sending any packets.

```ts
const socket = dgram.createSocket("udp4")

socket.connect(1, "1.1.1.1", () => {
  const ip = socket.address().address
})
```

This allows the operating system to choose the correct network interface based on its routing table. The selected interface's address is then used as the machine's LAN IP.