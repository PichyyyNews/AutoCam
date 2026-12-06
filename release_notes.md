### 🚀 AutoCam v0.0.21: Viewport Clipping Fix for Crop Mode & Responsive Chrome

AutoCam v0.0.21 fixes a rendering issue where `Crop (Fill)` (`ContentFit::Cover`) could overflow the video viewport and paint over the top title bar and bottom toolbar when resizing the window.

#### 🔧 What's Fixed in v0.0.21:
- **Strict Viewport Clipping (`.clip(true)`)**:
  - The main camera viewport now strictly clips its contents to its exact layout bounds, preventing zoomed/cropped video frames from bleeding over the top title bar or bottom toolbar.
- **Accurate 2-Row Toolbar Chrome Calculation**:
  - Updated `SnapWindowToAspect` and `Lock Window Aspect Ratio` height math to account for the 2-row wrapped toolbar when window width is below `540px`.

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
