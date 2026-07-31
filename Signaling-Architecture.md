Rein uses a **WebSocket signaling protocol** (`/ws`) running on the main HTTP server port. All signaling traffic flows through the same port used by the frontend (default: `3000`), so only a single port needs to be exposed on the local network.

Once signaling is complete, real-time input and video streaming take place over WebRTC peer connections established between the host server (`werift`) and the viewer device.

---

# WebRTC Connection Architecture

Each remote-control session uses a single WebRTC peer connection (`RTCPeerConnection`) per connected viewer.

```text
Phone (Viewer)                         Desktop Host (werift)
─────────────────────────────────────────────────────────────
WebSocket (/ws?token=...)  ◀──────▶   WebSocket Signaling Server

H.264 Video Track          ◀───────   GStreamer UDP (127.0.0.1:5004)
                                      └─► writeRtp(msg)
Input DataChannels         ◀──────►   InputHandler / OS Drivers
  ├── input-unordered (move/scroll/zoom/touch)
  └── input-ordered   (key/text/combo/ping-pong)
```

| Transport Element | Purpose | Delivery Mechanism |
|------------|---------|-----------|
| **Video Track** | Displays desktop screen on client device | H.264 Baseline RTP stream via `MediaStreamTrack` |
| **Input Unordered** | Mouse movement, scrolling, zoom, multi-touch | Unreliable `RTCDataChannel` (`maxRetransmits=0`) |
| **Input Ordered** | Keypresses, text input, key combos, ping/pong | Reliable `RTCDataChannel` (`ordered=true`) |

Consolidating video and input into a single `RTCPeerConnection` avoids duplicate DTLS handshakes and simplifies session management.

---

# Connection Flow

A typical session follows these steps:

```text
1. Viewer loads /trackpad?token=<TOKEN> on mobile device.

2. useWebRtcStream opens WebSocket to ws://<HOST>:<PORT>/ws?token=<TOKEN>.

3. Server validates authentication token and instantiates a werift RTCPeerConnection.

4. Server creates video MediaStreamTrack and dual DataChannels (input-unordered, input-ordered).

5. Server generates SDP offer and sends { type: "offer", sdp } over WebSocket.

6. Client receives offer, sets remote description, creates SDP answer, and sends { type: "answer", sdp } over WebSocket.

7. Server sets remote description and both parties exchange ICE candidates ({ type: "ice", candidate }).

8. ICE negotiation completes and RTCPeerConnection enters "connected" state.

9. GStreamer RTP packets (UDP 127.0.0.1:5004) are read by WebRTCManager and relayed to videoTrack.writeRtp().
```

---

# WebSocket Signaling Protocol

The browser connects to `/ws?token=<token>` using the standard `WebSocket` browser API.

### Server-to-Client Messages

```json
// SDP Offer
{ "type": "offer", "sdp": { "type": "offer", "sdp": "v=0\r\n..." } }

// ICE Candidate
{ "type": "ice", "candidate": { "candidate": "candidate:...", "sdpMid": "0", "sdpMLineIndex": 0 } }

// Error Notification
{ "type": "error", "errorType": "Host Error", "message": "GStreamer pipeline failed" }
```

### Client-to-Server Messages

```json
// SDP Answer
{ "type": "answer", "sdp": { "type": "answer", "sdp": "v=0\r\n..." } }

// ICE Candidate
{ "type": "ice", "candidate": { "candidate": "candidate:...", "sdpMid": "0", "sdpMLineIndex": 0 } }

// Heartbeat Ping
{ "type": "ping" }
```

---

# GStreamer UDP Integration

Instead of GStreamer connecting directly to clients via WHIP, Rein uses a local UDP relay:

1. `GstManager` launches `gst-launch-1.0` with `udpsink host=127.0.0.1 port=5004`.
2. Encoded H.264 RTP packets arrive at `127.0.0.1:5004`.
3. `WebRTCManager` listens on UDP port 5004 using Node.js `dgram.createSocket("udp4")`.
4. As packets arrive, `WebRTCManager` invokes `videoTrack.writeRtp(msg)` for every active viewer session.

This approach eliminates complex server-side WHIP negotiation and allows multiple viewers to receive the same screen stream simultaneously without spawning multiple GStreamer pipelines.

---

# Input Connection & DataChannels

Input DataChannels are created by the server during peer connection setup:

- `input-unordered` — configured with `ordered: false` and `maxRetransmits: 0`.
- `input-ordered` — configured with `ordered: true`.

When the client receives the `ondatachannel` event, `useWebRtcStream` passes both channels to `ConnectionProvider.registerDataChannel()`. Touch gestures and keyboard inputs are then routed over the appropriate channel according to reliability requirements.

---

# Reconnection & Freeze Watchdog

If the WebSocket or WebRTC connection fails:

1. `useWebRtcStream` catches connection state changes (`failed`, `disconnected`) or WebSocket errors.
2. It closes old socket and peer connection instances cleanly.
3. It schedules an automatic reconnect using exponential backoff (`2s * 2^attempt`, capped at 30s) up to `MAX_RETRIES` (5 attempts).
4. **Video Stream Watchdog**: A background timer polls WebRTC statistics (`inbound-rtp` for video) every 2 seconds. If `bytesReceived` fails to increase for 15 seconds while the track is supposedly active, Rein logs a freeze warning and automatically triggers reconnection.