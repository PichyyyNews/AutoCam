### 🚀 AutoCam v0.0.25: Guaranteed Z-Order Layering for Crop Mode

AutoCam v0.0.25 fixes an `iced_tiny_skia` rendering issue where `Crop (Fill)` (`ContentFit::Cover`) could paint over the top title bar because the title bar was drawn before the video viewport.

#### 🔧 What's Fixed in v0.0.25:
- **Title Bar & Toolbar Always Above Video Viewport**:
  - Layered the main window with `title_bar` and `toolbar` rendered above `video_viewport`, guaranteeing that `Crop (Fill)` can never overlap or obscure the top title bar or bottom toolbar at any window aspect ratio.
