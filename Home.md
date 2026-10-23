# Welcome to Rein

Rein is an open-source, cross-platform remote input system and screen mirror that transforms any phone, tablet, or browser into a powerful wireless trackpad, keyboard, gamepad, and desktop screen mirror for your desktop. Built with a TypeScript WebRTC engine ([werift](https://github.com/shinyishi/werift-webrtc)), native platform input drivers, and GStreamer video and audio capture, Rein delivers low-latency trackpad, keyboard, virtual gamepad controller, clipboard synchronization, bidirectional file sharing, and live desktop screen and audio mirroring over local networks with zero cloud dependency.

https://github.com/user-attachments/assets/d18f36c0-9a10-461c-af67-c94fed059dbb

The project is a **GSoC 2026** project under [AOSSIE](https://aossie.gitlab.io/).

---

## Table of Contents

| Section | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | End-to-end system design, werift WebRTC single-peer connection, dual data channels, and system data flow |
| [Server Architecture](server-architecture) | Vite middleware & Nitro server architecture, WebRTCManager, UdpSocketManager, and SseTransport log streaming |
| [Signaling Architecture](signaling-architecture) | HTTP REST & Server-Sent Events (SSE) signaling protocol (`/api/rtc/*`), session lifecycle, and ICE exchange |
| [Input System](input-system) | Gesture recognition, dual DataChannels, virtual gamepad controller, absolute pointer / touchscreen mode, and clipboard sync |
| [Screen & Audio Streaming](screen-streaming) | GStreamer H.264 & Opus pipelines, dual UDP relays (ports 5004/5006), stream quality presets, and capture providers |
| [Platform Drivers](Platform-Drivers) | Cross-platform `@imxade/inject` drivers for Linux (`uinput`), macOS (`CoreGraphics` & `IOHIDUserDevice`), and Windows (`SendInput`, Synthetic Pointer, & `ViGEmBus`) |
| [Authentication & Security](Authentication-&-Security) | Authentication flow, timing-safe token verification, file transfer boundaries, and local network security model |
| [Electron Wrapper](Electron-Wrapper) | Desktop application architecture, single instance lock, utility process server launcher, and packaging |
| [Development Guide](Development-Guide) | Building, running, testing, code standards (Biome), and contributing to Rein |
| [Configuration Reference](Configuration-Reference) | Server (`src/server-config.json`), user config paths, stream quality, and client local storage settings |
| [API Reference](API-Reference) | Complete REST API, SSE streams (`/api/rtc/session-sse`, `/api/debug/logs`, `/api/files/events`), and DataChannel protocol reference |

---


