### 🚀 AutoCam v0.0.26: High-Performance UI Rendering & Responsive Basic Settings

AutoCam v0.0.26 delivers major UI performance optimizations to eliminate stuttering when scrolling Settings, dragging windows, or entering fullscreen, along with a cleaner, fully responsive Settings layout.

#### ⚡ Performance Upgrades:
- **Zero-Copy Camera Frame Pipeline**: Eliminated per-frame 8.3 MB RGBA `Vec<u8>` buffer cloning in `FrameReceived` by moving frame buffers directly into `image::Handle` and sharing via `Arc` only when Recording or Virtual Cam is active.
- **Global SVG Handle Cache**: Cached all Lucide SVG icon handles in memory (`OnceLock`), eliminating ~1,800 redundant SVG parses/allocations per second.
- **Smart Secondary-Window Frame Pacing**: Automatically paces live camera preview updates when Settings, Album, or Media Viewer is open (when not recording/streaming), freeing CPU cycles so scrolling and window dragging stay silky-smooth.

#### 🎨 Settings UI & Responsiveness:
- **Clearer Basic Mode**: Reorganized `Orientation, Zoom & Composition Framing` with readable labels, helpful descriptions, and spacious stacked pill groups (`Mirror & Rotation`, `Composition Grid`, `Aspect Ratio`, `Scaling / Fit Mode`, `Output & Window`).
- **Responsive Sidebar Collapse**: When the Settings window is resized below `720px`, the left sidebar automatically collapses into a compact top tab bar so content always gets full width without clipping.
- **Accurate Version Display**: About page now dynamically displays the exact running version (`v0.0.26`).
