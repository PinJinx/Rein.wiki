# Welcome to Rein

Rein is an open-source, cross-platform remote input system. It allows any phone, tablet, or browser-equipped device on your local network to act as a trackpad, keyboard, clipboard relay, and even a live screen mirror for your desktop—all with **low latency** and **zero cloud dependency**.

The project is a **GSoC 2026** project under [AOSSIE](https://aossie.gitlab.io/).

---

## Table of Contents

| Section | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | End-to-end system design and system data flow |
| [Server Architecture](server-architecture) | Nitro server architecture, session management, and shared state |
| [Signaling Architecture](signaling-architecture) | HTTP APIs, SSE signaling, WebRTC negotiation, and ICE exchange |
| [Input System](input-system) | Gesture recognition and cross-platform input injection |
| [Screen Streaming](screen-streaming) | GStreamer pipeline, WHIP, and platform capture providers |
| [Platform Drivers](Platform-Drivers) | Linux, macOS, Windows, and stub input drivers |
| [Authentication & Security](Authentication-&-Security) | Authentication flow, session tokens, and security model |
| [Electron Wrapper](Electron-Wrapper) | Desktop application architecture and packaging |
| [Development Guide](Development-Guide) | Building, running, and contributing to Rein |
| [Configuration Reference](Configuration-Reference) | Available configuration options and server settings |
| [HTTP & DataChannel API](endpoints) | Complete HTTP endpoints and DataChannel message reference |

---
