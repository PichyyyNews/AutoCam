### 🚀 AutoCam v0.0.33: Zero-Crash USB Camera Hot-Unplug & Auto-Reconnect

AutoCam v0.0.33 hardens the camera capture pipeline and UI hotplug handler so unplugging a USB camera mid-stream never crashes the application.

#### 🔧 What's Fixed in v0.0.33:
- **Panic-Shielded Frame Capture (`src/camera.rs`)**:
  - Wrapped `cam.frame()` and camera `drop()` calls in `std::panic::catch_unwind` to catch driver/COM panics on sudden USB disconnection.
  - Automatically releases stalled/unplugged camera handles after consecutive read errors and waits cleanly for reconnection without poisoning mutexes.
- **Graceful Hot-Unplug & Auto-Reconnect (`src/main.rs`)**:
  - Detects when the active camera disappears in `DevicesPolled`, safely saves any active video recording, clears the stale feed (or auto-switches to another connected camera), and automatically reconnects when the camera is plugged back in.
