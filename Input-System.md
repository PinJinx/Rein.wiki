The input system allows a phone or tablet to function as a wireless trackpad and keyboard for the host computer. It converts browser touch gestures into native operating system input events while maintaining low latency and platform-independent behavior.

From a user's perspective, every interaction feels like using a physical trackpad. Internally, Rein recognizes gestures, transports them over WebRTC, validates incoming messages, and injects native input events using the appropriate operating system APIs.

---

# Input Pipeline

Every input event follows the same processing pipeline.

```text
Phone Touch Event
       │
       ▼
useTrackpadGesture
       │
       ▼
ConnectionProvider
       │
       ▼
WebRTC DataChannel
       │
       ▼
InputPeerConnection
       │
       ▼
InputHandler
       │
       ▼
Platform Injector
       │
       ├── Linux   → /dev/uinput
       ├── macOS   → CoreGraphics
       └── Windows → SendInput / Pointer Injection
```

The complete flow is illustrated below.

```text
Phone Touch Event
       │
       ▼
useTrackpadGesture (React Hook)
  ├── 1-finger move    →  { type: "move", dx, dy }
  ├── 2-finger pan     →  { type: "scroll", dx, dy }
  ├── 2-finger pinch   →  { type: "zoom", delta }
  ├── tap              →  click
  ├── long press       →  drag
  └── keyboard input
       │
       ▼
ConnectionProvider
       │
       ▼
WebRTC DataChannel
       │
       ▼
InputPeerConnection
       │
       ▼
InputHandler
       │
       ▼
Platform Injector
```

---

# Gesture Recognition

Gesture recognition is handled by `useTrackpadGesture` (`src/hooks/useTrackpadGesture.ts`).

The hook listens for browser touch events (`touchstart`, `touchmove`, `touchend`, and `touchcancel`) and converts them into higher-level input actions that can be transmitted to the host.

Internally it maintains a map of active touch points and continuously updates gesture state as fingers are added, moved, or removed.

## Supported Gestures

| Fingers | Gesture | Generated Event |
|---------|---------|-----------------|
| 1 | Move | `move` |
| 1 | Tap | Left click |
| 2 | Tap | Right click |
| 3 | Tap | Middle click |
| 1 | Long press + move | Drag |
| 2 | Pan | `scroll` |
| 2 | Pinch | `zoom` |
| Scroll mode | One finger | Scroll |

---

## Scroll Axis Lock

When one-finger scroll mode is enabled, Rein prevents accidental diagonal scrolling by locking movement to the dominant axis.

```ts
if (absDx > absDy * axisThreshold)
    dy = 0

else if (absDy > absDx * axisThreshold)
    dx = 0
```

The default threshold is **2.5**, meaning one direction must be significantly stronger before the other axis is ignored.

---

## Movement Thresholds

Small unintended movements are ignored before a gesture begins.

| Fingers | Threshold |
|---------|-----------|
| 1 | 10 px |
| 2 | 15 px |
| 3+ | 15 px |

---

## Drag Detection

Dragging is implemented by delaying the release of an initial tap.

```text
touchstart
      │
      ▼
Tap candidate
      │
      ├── Finger lifted quickly
      │        ▼
      │      Click
      │
      └── Second touch before timeout
               ▼
        Hold left button
               ▼
             Drag
```

---

# Transport Layer

Once a gesture has been recognized, it is serialized into an `InputMessage` and sent over a WebRTC DataChannel.

Rein uses **two separate DataChannels** to balance responsiveness and reliability.

- **Unordered channel** — mouse movement, scrolling, zooming, and touch events.
- **Ordered channel** — clicks, keyboard events, text input, and shortcuts.

Continuous movement generates hundreds of updates per second. Retransmitting lost packets would only increase latency because the latest cursor position is always more valuable than an older one.

Keyboard events, on the other hand, must never be lost or reordered.

`ConnectionProvider` automatically routes each message to the appropriate channel and falls back to the other channel if necessary.

```ts
const isUnordered =
    type === "move" ||
    type === "scroll" ||
    type === "touch" ||
    type === "zoom"
```

---

## Latency Measurement

To estimate connection latency, Rein periodically exchanges ping and pong messages.

```text
Client
   │ ping(timestamp)
   ▼
Server
   │ pong(timestamp)
   ▼
Client
```

The round-trip time is displayed in the trackpad interface.

---

# InputHandler

`InputHandler` is responsible for processing every incoming input message on the host.

Before an event reaches the operating system it passes through three stages:

1. Validation and sanitization
2. Rate limiting
3. Platform dispatch

---

## Message Validation

Incoming messages are sanitized before processing.

This includes:

- truncating excessively long text
- clamping movement coordinates
- validating button names
- validating modifier combinations

These checks prevent malformed or malicious messages from reaching the platform injectors.

---

## Movement Throttling

Mouse movement and scrolling can generate thousands of events per second.

To avoid overwhelming the operating system, Rein applies an **8 ms leading-edge throttle with a trailing flush**.

This means:

- the first event is processed immediately,
- intermediate events are merged,
- the final event is always delivered.

The result is smooth cursor movement while avoiding unnecessary work.

---

## Pointer Acceleration

Rein applies an acceleration curve similar to a native desktop touchpad.

Small movements remain precise, while larger swipes travel proportionally farther across the screen.

The acceleration curve is controlled by:

- `ACCEL_THRESHOLD`
- `ACCEL_FACTOR`
- `ACCEL_EXPONENT`
- user-configurable sensitivity

```text
Small movement
      │
      ▼
Precise cursor movement

Large movement
      │
      ▼
Accelerated cursor movement
```

---

## Event Dispatch

After processing, each message is forwarded to the platform injector.

| Message | Native Action |
|---------|---------------|
| `move` | Move mouse |
| `click` | Mouse button |
| `scroll` | Mouse wheel |
| `zoom` | Ctrl + Mouse Wheel |
| `key` | Single key |
| `combo` | Keyboard shortcut |
| `text` | Text input |
| `touch` | Native touch contacts |
| `copy` | Copy shortcut |
| `paste` | Paste shortcut |

---

# Platform Input Injection

The final stage converts processed input into native operating system events.

Each platform has its own injector implementation.

| Platform | Implementation |
|----------|----------------|
| Linux | `/dev/uinput` virtual input device |
| macOS | CoreGraphics (`CGEvent`) |
| Windows | `SendInput` and Synthetic Pointer API |

The correct injector is selected automatically during startup.

```ts
switch (os.platform()) {
    linux  → LinuxInputInjector
    darwin → MacInputInjector
    win32  → WindowsInputInjector
}
```

All injectors implement the same interface, allowing the rest of Rein to remain platform independent.

---

# Runtime Configuration

The input system can be reconfigured without restarting the application.

The primary configuration options are:

| Setting | Purpose |
|----------|---------|
| `sensitivity` | Mouse speed multiplier |
| `invertScroll` | Reverse scroll direction |
| `acceleration` | Enable pointer acceleration |
| `screenWidth` | Touch mapping width |
| `screenHeight` | Touch mapping height |

Configuration updates are applied immediately to the active injector.

---

# Modifier Keys

Since touchscreens do not have physical modifier keys, Rein maintains a small state machine that enables shortcuts such as **Ctrl+C**, **Ctrl+Shift+V**, and **Alt+Tab**.

```text
Release
    │
    ▼
Active
    │
    ▼
Hold
    │
    ▼
Release
```

The modifier state is managed inside the trackpad interface and automatically cleared after completing a shortcut.

---

# Input Message Format

Every event transmitted over the WebRTC connection follows the same structure.

```ts
interface InputMessage {
  type:
    | "move"
    | "click"
    | "scroll"
    | "key"
    | "text"
    | "zoom"
    | "combo"
    | "touch"
    | "copy"
    | "paste"

  dx?: number
  dy?: number

  button?: "left" | "right" | "middle"
  press?: boolean

  key?: string
  keys?: string[]

  text?: string

  delta?: number

  contacts?: TouchContact[]
}
```

This format provides a platform-independent representation of every input event generated by the client and consumed by the host.