### 🚀 AutoCam v0.0.19: Aspect Ratio Framing & Adaptive / Crop / Stretch Scaling

AutoCam v0.0.19 introduces full control over camera framing, aspect ratio presets, and resize scaling behavior across both the live viewport and recorded/captured outputs.

#### 🔧 What's New in v0.0.19:
- **Scaling / Fit Modes**:
  - **Adaptive (Fit)**: Preserves the full camera sensor frame with clean letterbox/pillarbox framing when resizing or changing aspect ratios.
  - **Crop (Fill)**: Center-crops the image to fill the target aspect ratio or window without distortion.
  - **Stretch**: Stretches the image to fill the target frame/viewport.
- **Aspect Ratio Presets**:
  - Switch instantly between **Native**, **16:9** (Widescreen), **4:3** (Classic), **1:1** (Square), **9:16** (Vertical / Reels), and **21:9** (Ultrawide).
- **Output & Preview Control**:
  - **Apply to Output + Preview** or **Preview Only**: Choose whether Aspect Ratio & Scaling affect Snapshots, Video Recordings, and OBS Virtual Camera, or only the preview viewport.
  - **Dynamic Lock Window Aspect Ratio & Snap Window**: Lock window resizing to the active aspect ratio or click **Snap Window** to resize the window cleanly to match.
- **Main Toolbar Quick Buttons & Customization**:
  - Added dedicated **Scaling / Fit Mode** and **Aspect Ratio** quick-cycle buttons to the main toolbar, both toggleable in **Settings → Application**.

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

---

### 💻 How to Run on Each Platform

#### 🍏 macOS (Intel & Apple Silicon M1/M2/M3/M4)
1. Download `autocam-macos-universal.tar.gz` (or architecture-specific `.tar.gz`) and extract it:
   ```bash
   tar -xvf autocam-macos-universal.tar.gz
   chmod +x autocam
   ```
2. **First Run & Gatekeeper**: Remove quarantine attribute if needed:
   ```bash
   xattr -cr ./autocam
   ./autocam
   ```

#### 🐧 Linux (Ubuntu, Debian, Fedora, Arch)
1. Download `autocam-linux-x86_64.tar.gz` and extract it:
   ```bash
   tar -xvf autocam-linux-x86_64.tar.gz
   chmod +x autocam
   ```
2. Ensure user has video permissions:
   ```bash
   sudo usermod -a -G video $USER
   ```
3. AutoCam natively supports both modern **Wayland** and **X11**.

#### 🪟 Windows (10, 11, Windows N, Boot Camp)
1. Download `autocam.exe` (or `autocam-x86.exe` for 32-bit systems) and double-click to launch directly. No runtime dependencies required.
