# Welcome to Rein

Rein is an open-source, cross-platform remote input system that transforms any phone, tablet, or browser into a powerful wireless controller for your desktop. Using modern WebRTC-based communication and native platform input drivers, Rein delivers low-latency trackpad, keyboard, clipboard, and live screen sharing entirely over your local network without requiring cloud services or external accounts.

The project is a **GSoC 2026** project under [AOSSIE](https://aossie.gitlab.io/).

---

## Table of Contents

| Section | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | End-to-end system design, werift WebRTC architecture, and system data flow |
| [Server Architecture](server-architecture) | Node/Nitro server architecture, WebRTCManager, and SseTransport log streaming |
| [Signaling Architecture](signaling-architecture) | WebSocket signaling (/ws), single RTCPeerConnection, and ICE exchange |
| [Input System](input-system) | Gesture recognition, dual DataChannels, and cross-platform input injection |
| [Screen Streaming](screen-streaming) | GStreamer H.264 pipeline, local UDP relay, and platform capture providers |
| [Platform Drivers](Platform-Drivers) | Linux (/dev/uinput via Koffi FFI), macOS (CoreGraphics), and Windows drivers |
| [Authentication & Security](Authentication-&-Security) | Authentication flow, token persistence, and local security model |
| [Electron Wrapper](Electron-Wrapper) | Desktop application architecture, single instance lock, and packaging |
| [Development Guide](Development-Guide) | Building, running, testing, and contributing to Rein |
| [Configuration Reference](Configuration-Reference) | Available configuration options and runtime settings |
| [HTTP & DataChannel API](endpoints) | Complete REST, WebSocket (/ws), and DataChannel protocol reference |

---

