Rein streams the desktop screen to the phone using **GStreamer** for screen capture and video encoding, and **WebRTC** for low-latency peer-to-peer delivery. GStreamer is responsible for capturing the desktop, processing the video, encoding it into a compressed stream, and publishing it using **WHIP (WebRTC-HTTP Ingestion Protocol)**. The phone receives this stream through a standard WebRTC `RTCPeerConnection`.

The HTTP server participates only in the signaling process (SDP and ICE exchange). Once negotiation is complete, the encoded video flows directly between the desktop and the phone without passing through the server.

---

## Architecture

```text
Desktop Screen
      │
      ▼
CaptureProvider
      │
      ├── Windows  → d3d11screencapturesrc
      ├── macOS    → avfvideosrc
      ├── Linux X11 → ximagesrc
      └── Linux Wayland → XDG Desktop Portal → PipeWire → pipewiresrc
      │
      ▼
GStreamer Pipeline
      │
      ├── queue
      ├── videoconvert / d3d11convert
      ├── videoscale
      ├── videorate (30 FPS)
      ├── Encoder
      │      ├── macOS → vtenc_h264
      │      └── Linux / Windows → vp8enc
      │
      ▼
whipclientsink
      │
      ▼
HTTP POST /api/webrtc/whip
      │
      ▼
SSE Signaling
      │
      ▼
RTCPeerConnection (recvonly)
      │
      ▼
Phone Display
```

---

## GstManager (`src/server/gstreamer/gstManager.ts`)

`GstManager` manages the lifecycle of a single `gst-launch-1.0` process for each active streaming session. Every client session receives its own isolated GStreamer pipeline, allowing multiple devices to stream independently without interfering with one another.

Its responsibilities include:

- Initializing the platform-specific `CaptureProvider`.
- Building the complete GStreamer pipeline.
- Launching the `gst-launch-1.0` process.
- Monitoring the pipeline for state changes and runtime errors.
- Falling back to a test pipeline if screen capture cannot be initialized.
- Cleaning up the process when the session ends.

The overall startup flow is:

```text
Initialize CaptureProvider
           │
           ▼
Build Pipeline
           │
           ▼
Launch gst-launch-1.0
           │
           ▼
Monitor stdout / stderr
           │
     ┌─────┴─────┐
     │           │
 Success      Pipeline Error
     │           │
     │           ▼
     │    Start Test Pattern
     ▼
Streaming
```

Because the capture backend is selected by `CaptureProvider`, the rest of the streaming pipeline remains identical across all supported operating systems.

---

## Pipeline Construction

Every platform contributes its own capture source through `CaptureProvider`. After that, `GstManager` appends a common processing pipeline before selecting the appropriate encoder and publishing the stream using WHIP.

The resulting pipeline follows this structure:

```text
Capture Source
      │
      ▼
queue
(max-size-buffers=5,
 leaky=downstream)
      │
      ▼
videoconvert / d3d11convert
      │
      ▼
videoscale
      │
      ▼
videorate (30 FPS)
      │
      ▼
Platform Encoder
      │
      ▼
whipclientsink
```

### Processing Stage

Regardless of platform, every stream passes through the same processing stages before encoding.

| Stage | Purpose |
|-------|---------|
| `queue` | Buffers a small number of frames and drops stale frames if the encoder falls behind, preventing latency from continuously increasing. |
| `videoconvert` / `d3d11convert` | Converts frames into a format accepted by the encoder. Windows uses GPU-based conversion (`d3d11convert`) while other platforms use `videoconvert`. |
| `videoscale` | Normalizes frame dimensions before encoding. |
| `videorate` | Maintains a stable output framerate of **30 FPS**, regardless of the capture source. |

### Video Encoding

The encoder is selected automatically based on the host operating system.

| Platform | Encoder | Notes |
|----------|---------|------|
| macOS | `vtenc_h264` | Uses Apple's VideoToolbox hardware encoder for low CPU usage. |
| Linux | `vp8enc` | Software VP8 encoder using libvpx. |
| Windows | `vp8enc` | Software VP8 encoder using libvpx. |

All platforms use the same streaming configuration:

- **Bitrate:** 2.5 Mbps
- **Frame rate:** 30 FPS
- **Keyframe interval:** Every 15 frames

On macOS, the pipeline additionally converts frames to the **NV12** color format before hardware encoding, as required by VideoToolbox.

### Publishing with WHIP

Once the video has been encoded, it is handed to `whipclientsink`.

`whipclientsink` implements the **WebRTC-HTTP Ingestion Protocol (WHIP)** and is responsible for:

- creating the WebRTC peer connection,
- negotiating SDP with Rein's HTTP server,
- exchanging ICE candidates,
- and transmitting encrypted RTP packets to the browser.

Rather than interacting with WebRTC APIs directly, GStreamer performs the complete negotiation internally, allowing Rein to treat screen streaming as a standard GStreamer pipeline.

---

## Fallback Pipeline

Desktop capture may occasionally fail—for example:

- no display server is available,
- the user denies Wayland screen-sharing permission,
- a capture plugin is missing,
- or GStreamer fails to preroll the pipeline.

Instead of terminating the WebRTC session, `GstManager` automatically replaces the capture source with a generated test pattern.

```text
videotestsrc
      │
      ▼
videoconvert
      │
      ▼
vp8enc
      │
      ▼
whipclientsink
```

This produces a continuously animated test stream while keeping the WebRTC connection alive. The fallback is particularly useful when debugging signaling, validating browser compatibility, or running Rein in headless environments where desktop capture is unavailable.

---

## Error Redaction

The GStreamer pipeline includes authentication information when connecting to Rein's WHIP endpoint. To prevent sensitive information from appearing in logs, `GstManager` automatically sanitizes process output before it is written to the console.

Authentication tokens are replaced with a placeholder value:

```text
auth-token=Bearer_xxxxxxxxx
        ↓
auth-token=REDACTED
```

This allows verbose GStreamer logging to remain useful for debugging without exposing credentials in terminal output or log files.

## CaptureProvider (`src/server/gstreamer/captureProvider.ts`)

`CaptureProvider` abstracts platform-specific screen capture behind a common interface. While every operating system exposes different APIs for desktop capture, the rest of Rein interacts with a single interface that is responsible for initializing the capture backend, providing the GStreamer source element, and cleaning up any platform-specific resources.

```typescript
interface CaptureProvider {
  initialize(onFailure?: (err: Error) => void): Promise<void>
  getGStreamerSource(): Promise<string[]>
  dispose(): Promise<void>
}
```

During startup, Rein detects the host operating system and automatically selects the appropriate implementation.

| Platform | Implementation | Capture Backend |
|----------|----------------|-----------------|
| Windows | `WindowsCaptureProvider` | DirectX 11 (DXGI) |
| Linux (X11) | `LinuxX11CaptureProvider` | X11 |
| Linux (Wayland) | `LinuxWaylandPortalCaptureProvider` | XDG Desktop Portal + PipeWire |
| macOS | `MacOSCaptureProvider` | AVFoundation |

This abstraction allows the streaming pipeline to remain identical across platforms while isolating platform-specific capture logic within dedicated implementations.

---

## Platform Implementations

### Windows — `WindowsCaptureProvider`

Windows uses **DirectX 11 Desktop Duplication (DXGI)** through GStreamer's `d3d11screencapturesrc`.

```text
d3d11screencapturesrc
        │
        ▼
queue
        │
        ▼
d3d11convert
        │
        ▼
d3d11download
```

Using the Direct3D pipeline keeps the capture process GPU accelerated, minimizing CPU overhead during screen capture. Frames remain on the GPU until they need to be transferred further down the pipeline, making this the most efficient capture backend available on Windows.

---

### Linux (X11) — `LinuxX11CaptureProvider`

On traditional X11 desktops, Rein captures the screen using `ximagesrc`.

```text
ximagesrc
      │
      ▼
GStreamer Pipeline
```

This backend captures the contents of the X server directly and includes the mouse cursor in the video stream. Since X11 allows applications unrestricted access to the display server, no user permission dialog is required before capture begins.

---

### Linux (Wayland) — `LinuxWaylandPortalCaptureProvider`

Unlike X11, Wayland does not allow applications to capture the screen directly. Instead, Rein integrates with the **XDG Desktop Portal** (`org.freedesktop.portal.ScreenCast`) to request permission from the desktop environment.

The capture workflow is:

```text
Create Portal Session
        │
        ▼
Select Display / Window
        │
        ▼
User Grants Permission
        │
        ▼
Receive PipeWire Node ID
        │
        ▼
pipewiresrc
        │
        ▼
GStreamer Pipeline
```

Internally, the portal implementation performs the following sequence:

1. Opens a D-Bus connection using `dbus-next`.
2. Creates a ScreenCast session.
3. Requests the user to choose a monitor or window.
4. Starts the portal session.
5. Receives a PipeWire node ID.
6. Uses that node as the source for `pipewiresrc`.
7. Monitors the portal session and reports unexpected closures.

This approach follows Wayland's security model while remaining compatible with modern compositors such as GNOME, KDE Plasma, Hyprland, and Sway.

---

### macOS — `MacOSCaptureProvider`

On macOS, Rein uses AVFoundation through GStreamer's `avfvideosrc`.

```text
avfvideosrc
      │
      ▼
VideoToolbox Encoder
```

The capture backend supports desktop capture together with the system cursor and integrates directly with the hardware H.264 encoder used later in the pipeline.

Screen recording requires the application (or terminal running Rein) to have **Screen Recording** permission under **System Settings → Privacy & Security**. Without this permission, macOS blocks desktop capture and the pipeline cannot start.

---

## HostRunner (`src/server/gstreamer/hostRunner.ts`)

`HostRunner` manages the lifecycle of all active streaming sessions. Rather than launching GStreamer globally, Rein creates one `GstManager` instance per client session and tracks them in an internal session pool.

```text
Session Created
       │
       ▼
HostRunner
       │
       ▼
Create GstManager
       │
       ▼
Start Pipeline
       │
       ▼
Store in Active Session Map
       │
       ▼
Cleanup on Disconnect
```

Internally, `HostRunner` maintains:

- a mapping of active session IDs to their corresponding `GstManager`,
- cleanup handlers for terminated pipelines,
- and shutdown logic for gracefully stopping all active sessions.

Each session is isolated from every other session, allowing multiple phones to connect simultaneously without sharing GStreamer processes.

The `HostRunner` itself is created lazily through `ensureHostRunnerActive()`, meaning GStreamer resources are only allocated once the first streaming session is requested.

---

## GStreamer Installation

Rein automatically installs or locates GStreamer during `npm install` using `scripts/install-gstreamer.js`.

Installation behavior varies by platform:

| Platform | Installation Strategy |
|----------|-----------------------|
| Linux | Uses the system installation (`gst-launch-1.0`) if available. |
| macOS | Downloads and installs the official GStreamer `.pkg` when required. |
| Windows | Downloads and extracts the official GStreamer distribution automatically. |

After installation, `gstPaths.ts` resolves the executable location by:

1. Searching common installation directories.
2. Falling back to `gst-launch-1.0` on the system `PATH`.
3. Configuring required environment variables such as `GST_PLUGIN_PATH` and `GST_PLUGIN_SCANNER` before launching the pipeline.

This allows Rein to locate plugins consistently across supported operating systems without requiring manual configuration.

---

## Video Parameters

The streaming pipeline uses a consistent configuration across all platforms to balance quality, bandwidth usage, and latency.

| Parameter | macOS | Linux | Windows |
|---|---|---|---|
| Codec | H.264 (`vtenc_h264`) | VP8 (`vp8enc`) | VP8 (`vp8enc`) |
| Bitrate | 2.5 Mbps | 2.5 Mbps | 2.5 Mbps |
| Framerate | 30 FPS | 30 FPS | 30 FPS |
| Keyframe Interval | Every 15 frames | Every 15 frames | Every 15 frames |
| Hardware Acceleration | ✅ VideoToolbox | ❌ Software | ❌ Software |
| Color Format | NV12 | Automatic | Automatic |

These settings prioritize responsive remote interaction over maximum visual quality, keeping latency low while maintaining smooth desktop playback.

---

## Privacy Guarantee

Rein's streaming architecture is designed so that the HTTP server never becomes part of the video data path.

```text
Desktop
    │
Encoded RTP
    │
    ▼
DTLS-SRTP
    │
    ▼
Phone

HTTP Server
    │
    └── SDP + ICE only
```

GStreamer encodes the captured desktop into RTP packets and hands them directly to `whipclientsink`, which establishes a secure WebRTC connection with the browser using DTLS-SRTP.

The HTTP server participates only in signaling by exchanging SDP offers, answers, and ICE candidates. It never receives, decodes, processes, stores, or forwards the desktop video itself.

This peer-to-peer architecture minimizes bandwidth usage on the server while ensuring desktop frames remain private between the host and the connected client.