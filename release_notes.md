### 🚀 AutoCam v0.0.27: Zero-Flicker Dropdowns & Interactive Move / Pan Tool for Zoom & Crop

AutoCam v0.0.27 eliminates dropdown menu flickering when selecting cameras or microphones, and adds a smart **Move / Pan Tool** whenever the image is zoomed or cropped so you can keep your subject perfectly framed.

#### 🔧 What's New in v0.0.27:
- **Zero-Flicker Dropdown Menus**:
  - Opening any `pick_list` dropdown (Camera, Microphone in Title Bar or Settings) pauses UI frame redraws until the menu closes, completely eliminating dropdown flickering.
- **Move / Pan Tool for Zoom & Crop**:
  - **Context-Aware Toolbar Button**: The **Move / Pan** icon button (`4-way arrows`) automatically appears on the toolbar only when Digital Zoom (`> 1.0x`) or `Crop (Fill)` with a custom Aspect Ratio is active — keeping the toolbar clean when no panning is needed.
  - **Drag to Pan**:
    - Click the **Move Tool** button and left-drag on the video to reposition your framing, **OR**
    - **Middle-Mouse Drag** directly on the video anytime when zoomed or cropped!
  - **Double-Click to Center**: Double-click the video viewport when zoomed/cropped to snap framing back to center (`0.0, 0.0`).
  - **Real-Time Output Framing**: Pan offset (`pan_x`, `pan_y`) applies to Live Preview, Snapshots, Video Recording, and Virtual Camera, and persists in SQLite.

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
