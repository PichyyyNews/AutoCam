### 🚀 AutoCam v0.0.31: Borderless Aspect-Matched Picture-in-Picture (PiP)

AutoCam v0.0.31 eliminates black letterbox/pillarbox bars in **Picture-in-Picture (PiP)** mode when using `4:3`, `1:1`, `9:16`, or `21:9` aspect ratios.

#### 🔧 What's Fixed in v0.0.31:
- **Dynamic Aspect-Matched PiP Window Sizing**:
  - Entering PiP (or changing Aspect Ratio while in PiP) automatically resizes the PiP window to match the active ratio (`320×240` for `4:3`, `280×280` for `1:1`, `220×391` for `9:16`, `420×180` for `21:9`, `384×216` for `16:9`) so there are **zero black bars**.
- **FitMode Support in PiP**:
  - PiP now respects `Adaptive`, `Crop`, and `Stretch` with `.clip(true)` and restores your previous main window size when exiting PiP.
