### 🚀 AutoCam v0.0.23: Accurate Aspect Ratio Display in Crop & Stretch Modes

AutoCam v0.0.23 fixes a display issue where selecting an Aspect Ratio (such as `21:9`, `4:3`, `1:1`, or `9:16`) while `Crop (Fill)` or `Stretch` was active caused the viewport to re-crop or re-stretch the already-framed output to the window's shape.

#### 🔧 What's Fixed in v0.0.23:
- **Preserve Target Aspect Ratio in Viewport**:
  - When a custom Aspect Ratio (`16:9`, `4:3`, `1:1`, `9:16`, `21:9`) is active with **Output + Preview**, `camera.rs` applies `Adaptive (Fit)`, `Crop (Fill)`, or `Stretch` into that exact target aspect ratio, and the viewport renders that framed result cleanly via `ContentFit::Contain` without re-cropping it to the window bounds.
  - When **Native** is selected, `FitMode` (`Adaptive`, `Crop`, `Stretch`) directly controls how the camera feed fills the resizable window.
