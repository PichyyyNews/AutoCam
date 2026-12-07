### 🚀 AutoCam v0.0.30: Media Album Thumbnail Overflow & Clipping Fix

AutoCam v0.0.30 fixes a layout issue in the **AutoCam Media Album** window where `ContentFit::Cover` thumbnails could overflow their tiles and paint over the top title bar and filter tabs (`All / Photo / Video`).

#### 🔧 What's Fixed in v0.0.30:
- **Album Thumbnails Strictly Contained & Clipped**:
  - Switched Album and Tooltip thumbnails to `ContentFit::Contain` with `.clip(true)` so full photos and videos display cleanly inside their tiles without overflowing into adjacent tiles or obscuring the top bar.
- **Z-Order Protection for Album Header & Tabs**:
  - Rendered the Album title bar and filter tabs above the scrollable media grid.
