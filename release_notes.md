### 🚀 AutoCam v0.0.24: Grouped Dropdown Menus for Compact Responsive Toolbar

AutoCam v0.0.24 refines the responsive UI so the bottom toolbar always stays a clean, single-row bar by collapsing secondary controls into organized category dropdown popovers when the window is narrow.

#### 🔧 What's New in v0.0.24:
- **Always Single-Row Bottom Toolbar with Category Dropdowns (`< 780px`)**:
  - **Optics ▾ Popover**: Groups **Rotate (`0°/90°/180°/270°`)**, **Zoom (`- / 1.0x / +`)**, **Auto Focus**, and **Auto EV** into a sleek floating menu above the toolbar.
  - **View ▾ Popover**: Groups **Aspect Ratio (`Native/16:9/4:3/1:1/9:16/21:9`)**, **Scaling (`Adaptive/Crop/Stretch`)**, **Grid**, **Face HUD**, and **Fullscreen** into a single floating menu.
  - On wide desktop windows (`>= 780px`), all individual buttons remain directly accessible on the toolbar.
- **Improved Title Bar Mic Picker Responsiveness**:
  - Keeps the Microphone dropdown visible down to `540px` window width (`100px` compact width) before collapsing to the mic icon on ultra-narrow windows.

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
