### 🚀 AutoCam v0.0.20: Responsive Title Bar & Adaptive Toolbar

AutoCam v0.0.20 upgrades the main window layout to be fully responsive at any window size — from wide desktop monitors down to compact `4:3`, `1:1`, or `9:16` portrait windows.

#### 🔧 What's New in v0.0.20:
- **Single-Line Device Pickers (No More Text Wrapping)**:
  - Camera and Microphone dropdowns cleanly truncate long device names (e.g. `Microphone (NVIDIA…`) so labels never wrap onto two lines or collide with dropdown arrows.
- **Responsive Top Title Bar**:
  - Dynamically adapts spacing, picker widths, and secondary elements (`AutoCam` title text, dividers, microphone picker) as the window narrows.
  - Window controls (**PiP**, **Minimize**, **Maximize**, **Close**) always stay pinned to the right edge and never clip off-screen.
- **Responsive Icon-First Bottom Toolbar**:
  - Automatically switches text-plus-icon buttons (**Rotate**, **Zoom**, **Scaling / Fit Mode**, **Aspect Ratio**) to compact icon-only buttons with full descriptive tooltips when the window shrinks.
  - Automatically wraps toolbar buttons cleanly onto two centered rows on narrow portrait windows (`< 540px`) so every control remains accessible.

---

### 📦 Available Downloads & Target Packages

| Platform / Architecture | Package Name | Description |
| :--- | :--- | :--- |
| **Windows x86_64 (64-bit)** | `autocam.exe` or `autocam-windows-x86_64.zip` | Standalone portable executable for modern 64-bit Windows (10/11) |
| **Windows x86 (32-bit)** | `autocam-x86.exe` or `autocam-windows-i686.zip` | Standalone executable for legacy 32-bit Windows systems |
| **Windows ARM64** | `autocam-arm64.exe` or `autocam-windows-arm64.zip` | Native binary for Windows on ARM (Snapdragon X Elite, Surface Pro) |
| **macOS Universal (All Macs)** | `autocam-macos-universal.tar.gz` | **Universal Binary**: Runs natively on both Apple Silicon (M1/M2/M3/M4) and Intel Macs |
| **macOS Apple Silicon** | `autocam-macos-arm64.tar.gz` | Optimized for Apple Silicon M1/M2/M3/M4 |
| **macOS Intel** | `autocam-macos-x86_64.tar.gz` | Optimized for older Intel-based Macs |
| **Linux x86_64** | `autocam-linux-x86_64.tar.gz` | Native binary for Linux (Ubuntu, Debian, Fedora, Arch) with Wayland & X11 |
