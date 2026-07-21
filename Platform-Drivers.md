# Platform Drivers

The platform driver layer provides a unified interface for injecting keyboard, mouse, scroll, and touch input across different operating systems. Although each platform exposes different native APIs, Rein interacts with them through a common `PlatformInjector` interface, allowing the rest of the application to remain platform independent.

At startup, Rein detects the current operating system using `os.platform()` and loads the appropriate injector implementation.

---

# Platform Overview

| Platform | Native API | Virtual Device |
|----------|------------|----------------|
| Linux | uinput kernel subsystem | `/dev/uinput` |
| macOS | CoreGraphics (`CGEvent`) | System Event Tap |
| Windows | `SendInput` + Synthetic Pointer API | Win32 Input Queue |

---

# Linux Driver

The Linux implementation uses the **uinput** kernel subsystem to create virtual input devices. Because these devices are recognized by the kernel as real hardware, applications receive injected events exactly as they would from a physical keyboard, mouse, or touchscreen.

## Virtual Devices

Three independent virtual devices are created.

```text
/dev/uinput
    ├── Virtual Mouse
    ├── Virtual Keyboard
    └── Virtual Touch Device
```

Each device maintains its own file descriptor and exposes only the capabilities required for its specific purpose.

| Device | Event Types |
|---------|-------------|
| Virtual Mouse | Relative movement, mouse buttons, wheel scrolling |
| Virtual Keyboard | Keyboard key events |
| Virtual Touch Device | Multi-touch absolute coordinates |

---

## Device Initialization

Creating a virtual device follows the standard Linux uinput workflow:

1. Open `/dev/uinput`.
2. Enable supported event types using `ioctl`.
3. Configure device metadata (name, vendor, product ID).
4. Register the device with `UI_DEV_CREATE`.

Rein performs this process automatically during startup.

Native communication with the Linux kernel is implemented using **Koffi**, allowing Rein to call the required C APIs directly without writing native Node.js addons.

---

## Mouse Input

Mouse movement is injected using Linux relative input events (`EV_REL`).

Each movement generates:

- `REL_X`
- `REL_Y`
- `SYN_REPORT`

The final synchronization event commits all movement as a single input frame.

### Supported Operations

- Cursor movement
- Left, middle, and right click
- Dragging
- Vertical scrolling
- Horizontal scrolling

---

## Scroll Injection

Scrolling is performed using Linux wheel events.

| Event | Purpose |
|--------|---------|
| `REL_WHEEL` | Vertical scrolling |
| `REL_HWHEEL` | Horizontal scrolling |

A configurable scaling factor is applied before injection to produce smoother scrolling across desktop environments.

---

## Multi-Touch

Touch input uses **Linux Multi-Touch Protocol B**, the modern slot-based touch protocol used throughout the Linux kernel.

Each active finger is assigned its own slot containing:

- Tracking ID
- X position
- Y position
- Touch size
- Pressure

This enables:

- Single-touch input
- Multi-touch gestures
- Up to 10 simultaneous touch points

---

## Permissions

Because uinput is a kernel device, appropriate permissions are required before Rein can create virtual devices.

Typical setup involves:

- Creating a `uinput` group
- Adding the current user to the group
- Installing a udev rule for `/dev/uinput`

Without these permissions, Linux prevents virtual device creation.

---

# macOS Driver

The macOS implementation uses **CoreGraphics** to generate native system input events.

Input is injected through `CGEvent`, allowing Rein to interact with the operating system exactly like physical input devices.

---

## Mouse Input

Mouse events are generated using `CGEventCreateMouseEvent()` and dispatched through the system event tap.

Supported features include:

- Relative cursor movement
- Mouse buttons
- Dragging
- Scroll events

Mouse movement is calculated from the current cursor position before being posted to the operating system.

---

## Keyboard Input

Keyboard events support two different modes.

| Mode | Purpose |
|------|---------|
| Virtual key codes | Standard keyboard shortcuts and named keys |
| Unicode injection | Arbitrary text input |

Named keys are translated using the platform key map, while Unicode characters are injected directly using `CGEventKeyboardSetUnicodeString()`.

---

## Touch & Gestures

macOS does not expose a public API for virtual touch devices.

Instead, Rein maps supported gestures onto available CoreGraphics events.

Current support includes:

- Pixel scrolling
- Gesture phases
- Basic trackpad-style interactions

---

## Permissions

CoreGraphics requires Accessibility permission before an application may generate system input.

Users must enable Rein (or the terminal running Rein) under:

> **System Settings → Privacy & Security → Accessibility**

Without this permission, macOS silently blocks injected events.

---

# Windows Driver

The Windows implementation combines two native APIs.

| API | Purpose |
|-----|---------|
| `SendInput` | Keyboard and mouse input |
| Synthetic Pointer API | Multi-touch injection |

Together they provide complete support for desktop control.

---

## Mouse Input

Mouse movement is injected through the Win32 `SendInput` API using relative movement events.

Supported operations include:

- Cursor movement
- Mouse buttons
- Dragging
- Vertical scrolling
- Horizontal scrolling

---

## Keyboard Input

Windows supports two forms of keyboard injection.

| Method | Used For |
|---------|----------|
| Scan codes | Physical keyboard keys |
| Unicode | Direct text input |

Unicode injection allows Rein to type characters even when no physical key exists for that symbol.

---

## Multi-Touch

Touch events are generated through the **Synthetic Pointer API**.

Each touch point stores:

- Pointer ID
- Absolute screen position
- Pressure
- Orientation
- Touch state

This allows Windows to receive injected touch events exactly like those produced by a physical touchscreen.

---

# Key Mapping

The browser sends platform-independent key names.

Examples include:

```text
enter
escape
tab
control
shift
arrowup
f5
```

Each platform driver translates these logical names into its own native key codes.

## Supported Keys

| Category | Keys |
|----------|------|
| Modifiers | `control`, `shift`, `alt`, `meta` |
| Navigation | `arrowup`, `arrowdown`, `arrowleft`, `arrowright`, `home`, `end`, `pageup`, `pagedown` |
| Editing | `enter`, `backspace`, `delete`, `tab`, `escape`, `insert` |
| Function | `f1` – `f12` |
| Media | `volumeup`, `volumedown`, `mute` |
| Lock Keys | `capslock`, `numlock`, `scrolllock` |

Using logical key names keeps the browser completely independent of platform-specific keyboard APIs.

---

# Scroll Direction

The platform drivers apply the user's configured scroll direction before injecting wheel events.

| Setting | Behaviour |
|---------|-----------|
| `false` (default) | Natural scrolling |
| `true` | Traditional scrolling |

This behavior is implemented at the driver level, ensuring consistent scrolling across all supported platforms.

---

# Stub Driver

If Rein is started on an unsupported platform, or if the native injector cannot be initialized, a stub implementation is loaded instead.

Rather than attempting to inject input, the stub:

- Logs a warning for each unsupported operation
- Reports an `unsupported-platform` error back to the application
- Allows the remainder of Rein to continue functioning normally

This provides a graceful fallback while making the cause of the issue clear to both users and developers.