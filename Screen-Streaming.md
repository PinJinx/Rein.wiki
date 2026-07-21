Rein streams the desktop screen to the phone using **GStreamer** for screen capture and encoding, and **WebRTC** for low-latency peer-to-peer delivery.

The server is responsible for capturing the desktop, encoding the video, and establishing the WebRTC connection. Once the connection is established, the video stream travels **directly from the desktop to the phone** without passing through the HTTP server.

---

# Streaming Pipeline

The streaming pipeline consists of four stages:

```text
Desktop Screen
        │
        ▼
Platform-specific Capture
        │
        ▼
GStreamer Processing & Encoding
        │
        ▼
WHIP (WebRTC)
        │
        ▼
Phone
```

Each stage has a single responsibility:

- **Capture** obtains frames from the operating system.
- **GStreamer** converts and encodes those frames.
- **WHIP** negotiates the WebRTC connection.
- **WebRTC** delivers the video directly to the phone.

---

# Platform Capture

Screen capture is implemented differently on each operating system.

| Platform | Capture Source |
|----------|----------------|
| Windows | `d3d11screencapturesrc` |
| Linux (X11) | `ximagesrc` |
| Linux (Wayland) | `pipewiresrc` via XDG Desktop Portal |
| macOS | `avfvideosrc` |

Each platform exposes a common interface, allowing the rest of the streaming pipeline to remain identical regardless of the operating system.

---

# CaptureProvider

The `CaptureProvider` abstraction hides the platform-specific capture implementation.

Its responsibilities include:

- Initializing screen capture
- Acquiring any required permissions
- Returning the appropriate GStreamer source
- Cleaning up resources when streaming ends

At startup, Rein automatically detects the current operating system and selects the correct implementation.

---

# GStreamer Pipeline

Once a capture source has been selected, GStreamer constructs the streaming pipeline.

A typical pipeline performs the following steps:

1. Capture the desktop.
2. Buffer incoming frames.
3. Convert them into the required pixel format.
4. Scale the image if necessary.
5. Limit the frame rate.
6. Encode the video.
7. Send the encoded stream over WebRTC using WHIP.

Although the capture source differs between platforms, the remainder of the pipeline is largely shared.

---

# Video Encoding

Rein currently targets **30 FPS** with a bitrate of approximately **2.5 Mbps**.

| Platform | Encoder |
|----------|---------|
| macOS | `vtenc_h264` (VideoToolbox hardware encoder) |
| Linux | `vp8enc` |
| Windows | `vp8enc` |

On macOS, VideoToolbox provides hardware-accelerated H.264 encoding.

Linux and Windows currently use the VP8 software encoder.

---

# WHIP Integration

After encoding, the video is passed to GStreamer's `whipclientsink`.

WHIP (**WebRTC-HTTP Ingestion Protocol**) allows GStreamer to establish a standard WebRTC connection without requiring a custom signaling implementation.

The negotiation process is straightforward:

1. GStreamer creates an SDP offer.
2. The offer is sent to the server.
3. The server forwards it to the phone.
4. The phone generates an SDP answer.
5. The server returns the answer to GStreamer.
6. WebRTC negotiation completes.

After this exchange, the video stream flows directly between the desktop and the phone.

---

# HostRunner

The `HostRunner` manages active streaming sessions.

Instead of launching GStreamer when Rein starts, it creates a new `GstManager` only when a client begins a screen-sharing session.

For each active session it:

- Starts the GStreamer pipeline
- Tracks the running process
- Reports errors
- Cleans up resources when streaming ends

This allows multiple independent sessions to be managed simultaneously.

---

# GstManager

`GstManager` controls a single GStreamer process.

Its responsibilities include:

- Building the platform-specific pipeline
- Launching `gst-launch-1.0`
- Monitoring process output
- Detecting failures
- Stopping the pipeline when the session ends

If the normal capture pipeline cannot start—for example, because screen capture permissions are missing—it automatically falls back to a simple test pattern. This allows the WebRTC connection to be established even when desktop capture is unavailable, making debugging significantly easier.

---

# Installing GStreamer

Rein automatically checks whether GStreamer is installed during setup.

The installation process varies by platform:

- **Linux** uses the system installation.
- **macOS** installs the official GStreamer package if necessary.
- **Windows** downloads and installs the official binaries.

When launching the pipeline, Rein also locates the required plugins and configures the necessary environment variables automatically.

---

# Streaming Parameters

| Setting | Value |
|---------|------:|
| Resolution | Native desktop resolution |
| Frame Rate | 30 FPS |
| Bitrate | ~2.5 Mbps |
| Keyframe Interval | Every 15 frames |

These defaults provide a good balance between responsiveness, bandwidth usage, and image quality for remote desktop control.

---

# Privacy

The HTTP server participates only in **WebRTC signaling**.

It exchanges SDP offers, SDP answers, and ICE candidates so that the desktop and phone can establish a peer-to-peer connection.

Once negotiation is complete, the encoded video stream is sent directly from GStreamer to the phone over WebRTC. The server never receives, processes, stores, or relays the video frames themselves.