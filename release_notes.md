### 🚀 AutoCam v0.0.29: Fully Responsive Settings Cards & Font Scaling Layout

AutoCam v0.0.29 fixes text clipping in Settings when using **Large (115%)** font scaling or narrower Settings window sizes.

#### 🔧 What's Fixed in v0.0.29:
- **Appearance & Theme Cards**: Stacked label/descriptions above option buttons (`Dark / Light / System`, `Compact (90%) / Standard (100%) / Large (115%)`) and balanced the 7 Accent Color swatches into clean 3-item rows so nothing clips at the card edge.
- **Application Toolbar Toggles**: Automatically switches between 3 columns (wide) and 2 columns (compact `< 720px`).
- **Fluid Toggle Rows (`setting_toggle_row`)**: Text descriptions now use `width(Fill)` so long descriptions wrap gracefully instead of pushing `Active / Off` buttons off-screen.
