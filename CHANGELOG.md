# Changelog

All notable changes to **MchooseG75-OpenRGB** will be documented in this file.

## [1.0.5] - 2026-12-04

### Bug Fixes
- Prevent duplicate device registration in `ScanDeviceType` after `ReconnectLocked()` updates the HID path.
- Use `QPointer<QWidget>` in wired and wireless plugins to prevent potential double-free during `Unload()`.

### Cleanup & Build
- Remove unused `openrgb/RGBController_MchoseG75.cpp` from `MchoseG75CommonObjects` plugin target in `CMakeLists.txt`.
- Clean up obsolete reverse-engineering and packaging patterns in `.gitignore`.
- Standardize `README.md`, `AGENTS.md`, and `.github/workflows/build.yml` release title format.
