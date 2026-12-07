### 🚀 AutoCam v0.0.32: Fix Camera Freeze After Selecting Microphone / Camera

AutoCam v0.0.32 fixes a bug where selecting an item from the Microphone or Camera dropdown left `IS_DROPDOWN_OPEN` active and paused live camera frame updates.

#### 🔧 What's Fixed in v0.0.32:
- **Immediate Stream Resume on Selection**:
  - Reset `IS_DROPDOWN_OPEN` immediately inside `AudioDeviceSelected`, `DeviceSelected`, and `CloseSettingsWindow` so live camera video continues streaming smoothly right after switching microphones or cameras.
