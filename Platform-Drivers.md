Rein uses a platform abstraction layer to inject keyboard, mouse, scroll, and touch input on each supported operating system.

Instead of implementing input handling separately throughout the application, every platform exposes the same `PlatformInjector` interface. At runtime, Rein detects the operating system and loads the appropriate implementation automatically.

---

# Supported Platforms

| Platform | Native API |
|----------|------------|
| Linux | uinput |
| macOS | CoreGraphics (`CGEvent`) |
| Windows | SendInput & Synthetic Pointer API |

Although each operating system uses different native APIs, the rest of Rein interacts with them through a common interface.

---

# Linux

On Linux, Rein creates virtual input devices using the **uinput** kernel subsystem.

Three virtual devices are created:

- Virtual Mouse
- Virtual Keyboard
- Virtual Touch Device

These devices behave like real hardware, allowing the operating system to process injected input exactly as if it came from a physical mouse, keyboard, or touchscreen.

### Mouse

Mouse movement is generated using relative motion events.

Supported actions include:

- Cursor movement
- Left, middle, and right clicks
- Drag operations
- Vertical scrolling
- Horizontal scrolling

### Keyboard

Keyboard events are injected using Linux input key codes.

Rein supports:

- Standard keys
- Modifier keys
- Function keys
- Navigation keys
- Media keys

### Touch

Touch input uses the Linux Multi-Touch (MT Protocol B) interface.

This allows Rein to support:

- Single-touch input
- Multi-touch gestures
- Multiple simultaneous touch points

---

# Linux Permissions

Access to `/dev/uinput` requires appropriate system permissions.

Users must have permission to access the uinput device, either by belonging to the appropriate group or by configuring udev rules.

Without these permissions, Rein cannot create virtual input devices.

---

# macOS

On macOS, Rein injects input using the **CoreGraphics** framework.

CoreGraphics allows applications to generate the same mouse and keyboard events produced by physical devices.

### Mouse

The macOS driver supports:

- Cursor movement
- Mouse buttons
- Drag operations
- Scrolling

### Keyboard

Keyboard input supports both:

- Standard key presses
- Unicode text input

This allows Rein to type characters directly, including those that do not have dedicated physical keys.

### Touch and Gestures

Since macOS does not expose a public API for virtual touch devices, Rein translates supported gestures into native scrolling and gesture events where possible.

---

# macOS Permissions

macOS requires Accessibility permission before applications can generate input events.

This permission can be granted from:

**System Settings → Privacy & Security → Accessibility**

Without it, the operating system blocks injected input.

---

# Windows

On Windows, Rein uses two native APIs.

- **SendInput** for keyboard and mouse events.
- **Synthetic Pointer API** for touch input.

### Mouse

The Windows driver supports:

- Relative cursor movement
- Mouse buttons
- Dragging
- Scrolling

### Keyboard

Keyboard injection supports:

- Scan-code based key events
- Unicode text input

This enables both normal keyboard shortcuts and direct text entry.

### Touch

Multi-touch is implemented using the Windows Synthetic Pointer API.

Supported features include:

- Multiple simultaneous touch points
- Pressure information
- Finger tracking
- Absolute screen coordinates

---

# Key Mapping

The browser sends platform-independent key names such as:

```text
enter
shift
control
escape
arrowup
f5
```

Each driver translates these logical names into the native key codes required by its operating system.

This keeps the browser independent of platform-specific keyboard layouts and APIs.

---

# Scroll Direction

Rein supports configurable scroll direction.

Depending on the user's preference, scrolling can behave like:

- Traditional scrolling
- Inverted scrolling

The selected mode is applied by the platform driver before scroll events are injected.

---

# Unsupported Platforms

If Rein is started on an unsupported operating system, it falls back to a stub implementation.
Instead of attempting to inject input, the stub logs warnings and reports that input injection is unavailable.
This allows the rest of the application to continue running while clearly indicating that the current platform is not supported.

````
