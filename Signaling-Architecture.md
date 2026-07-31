## Overview

Rein uses a **WebSocket-based signaling protocol** (`/ws`) running on the main HTTP server (default port: **3000**) to negotiate WebRTC sessions.

Once signaling is complete, all real-time communication occurs over a direct **WebRTC peer connection** established between the desktop host and the viewer device. The peer connection carries both the desktop video stream and user input, providing low-latency communication while keeping signaling separate from media transport.

--- 

Each remote-control session establishes a single `RTCPeerConnection` for a connected viewer.

```text
Phone (Viewer)                         Desktop Host (werift)
─────────────────────────────────────────────────────────────
WebSocket (/ws?token=...)  ◀──────▶   WebSocket Signaling Server

H.264 Video Track          ◀───────   GStreamer RTP Relay
                                      └─► MediaStreamTrack.writeRtp()

Input DataChannels         ◀──────►   InputHandler / Native Input Backend
  ├── input-unordered
  └── input-ordered
```

| Component | Purpose | Transport |
|----------|---------|-----------|
| **WebSocket** | WebRTC signaling (SDP, ICE, session control) | WebSocket |
| **Video Track** | Streams the desktop display | H.264 RTP over `MediaStreamTrack` |
| **Input – Unordered** | Mouse movement, scrolling, zoom, touch gestures | Unreliable `RTCDataChannel` (`ordered: false`, `maxRetransmits: 0`) |
| **Input – Ordered** | Keyboard input, text, shortcuts, ping/pong | Reliable `RTCDataChannel` (`ordered: true`) |

Using a single `RTCPeerConnection` for both media and input minimizes connection overhead while simplifying lifecycle management.

---

# Connection Establishment

A typical session proceeds as follows:

```text
1. Viewer opens /trackpad?token=<TOKEN>.

2. Client connects to
   ws://<HOST>:<PORT>/ws?token=<TOKEN>.

3. Server validates the authentication token and creates a
   RTCPeerConnection.

4. Server creates:
      • Video MediaStreamTrack
      • input-unordered DataChannel
      • input-ordered DataChannel

5. Server generates an SDP Offer and sends it over WebSocket.

6. Client sets the remote description, creates an SDP Answer,
   and returns it over WebSocket.

7. Both peers exchange ICE candidates.

8. ICE negotiation completes and the peer connection enters
   the Connected state.

9. Incoming RTP packets from the local GStreamer pipeline are
   forwarded to the MediaStreamTrack for transmission.
```

---

# WebSocket Signaling Protocol

The client connects to:

```text
/ws?token=<authentication_token>
```

The signaling channel is responsible only for WebRTC negotiation and session management.

## Server → Client

```json
{
  "type": "offer",
  "sdp": {
    "type": "offer",
    "sdp": "v=0\r\n..."
  }
}
```

```json
{
  "type": "ice",
  "candidate": {
    "candidate": "candidate:...",
    "sdpMid": "0",
    "sdpMLineIndex": 0
  }
}
```

```json
{
  "type": "error",
  "errorType": "Host Error",
  "message": "GStreamer pipeline failed"
}
```

## Client → Server

```json
{
  "type": "answer",
  "sdp": {
    "type": "answer",
    "sdp": "v=0\r\n..."
  }
}
```

```json
{
  "type": "ice",
  "candidate": {
    "candidate": "candidate:...",
    "sdpMid": "0",
    "sdpMLineIndex": 0
  }
}
```

```json
{
  "type": "ping"
}
```

---

# Video Streaming Pipeline

Desktop capture and encoding are handled by GStreamer. The encoded H.264 RTP stream is relayed into the WebRTC stack through a local UDP socket.

```text
Desktop Capture
       │
       ▼
 GStreamer Pipeline
       │
 H.264 RTP Packets
       │
 udpsink (127.0.0.1:5004)
       │
       ▼
WebRTCManager (UDP Listener)
       │
       ▼
MediaStreamTrack.writeRtp()
       │
       ▼
RTCPeerConnection
       │
       ▼
Viewer
```

Pipeline flow:

1. `GstManager` launches the GStreamer pipeline.
2. The pipeline sends encoded RTP packets to `127.0.0.1:5004`.
3. `WebRTCManager` listens on the UDP socket using Node.js `dgram`.
4. Each RTP packet is forwarded to the corresponding `MediaStreamTrack` using `writeRtp()`.
5. The active `RTCPeerConnection` delivers the video stream to connected viewers.

This architecture cleanly separates media encoding from WebRTC transport while allowing the same encoded stream to be distributed to multiple viewers.

---

# Input DataChannels

Two dedicated WebRTC DataChannels are created for each peer connection.

### `input-unordered`

Configuration:

```text
ordered: false
maxRetransmits: 0
```

Used for latency-sensitive events where outdated packets should be discarded, including:

- Mouse movement
- Scrolling
- Pinch zoom
- Touch gestures
- Pointer updates

---

### `input-ordered`

Configuration:

```text
ordered: true
```

Used for operations that require guaranteed delivery and ordering, including:

- Keyboard input
- Text entry
- Shortcut combinations
- Clipboard commands
- Ping/Pong keepalive messages

When the browser receives the `ondatachannel` event, `useWebRtcStream` registers both channels with the connection manager, which routes each input event to the appropriate channel based on its reliability requirements.

---

# Connection Recovery

To improve reliability across unstable networks, Rein includes automatic reconnection and stream health monitoring.

### Automatic Reconnection

When the WebSocket or `RTCPeerConnection` enters a terminal state (`failed`, `disconnected`, or closes unexpectedly):

1. Existing WebSocket and WebRTC resources are released.
2. A reconnection attempt is scheduled using exponential backoff:

```text
delay = min(2^attempt × 2 seconds, 30 seconds)
```

3. Reconnection continues until either the session is restored or the maximum retry count (`MAX_RETRIES = 5`) is reached.

---

### Video Stream Watchdog

A background watchdog periodically monitors inbound WebRTC statistics.

Every two seconds it inspects the `inbound-rtp` statistics for the video stream. If `bytesReceived` does not increase for 15 seconds while the connection remains active, the stream is considered stalled. Rein logs the event and automatically initiates the reconnection process to restore video playback.