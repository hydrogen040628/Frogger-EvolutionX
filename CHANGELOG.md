# Evolution X 11.13 — Nothing Phone (4a) (`frogger`)

## Build Information
- **ROM**: Evolution X `11.13` (Android `16` / `BP4A.251205.006`)
- **Build Date**: `2026-12-01`
- **Build Type**: Unofficial (`userdebug`), **GApps / GMS included** (`WITH_GMS=true`)
- **Security Patch**: `2026-11-01` (Vendor: `2026-04-05`)
- **Kernel**: Linux `6.1.177` (inline build + QCOM SM7635 techpack modules)
- **SELinux**: Enforcing
- **Signing**: Signed with private release keys (`release-keys`, Bluetooth SELinux cert matched)
- **Filename**: `EvolutionX-16.0-20261201-frogger-11.13-Unofficial.zip` (`3.2 GiB`)
- **SHA-256**: `66a43ec70e4c4994a7886042c9a3abefe5258ac96cd89555370acde75e1273af`
- **MD5**: `86e015244c28fff6c2a24ad62d7b33cd`

---

## Device Changelog (`frogger`)
- **Initial Evolution X 11.13 bring-up** for Nothing Phone (4a) (`frogger`, SM7635)
- **Audio**: Switched to stock Nothing OS C5.0 audio stack (HAL/PAL/AGM), stock C5.0 mixer paths, resource manager, volume curves, and LVACFS configs
- **Telephony / IMS / VoLTE**: Imported B4.1 system-side telephony blobs & `QtiTelephonyService` (with `libdmabufheap_shim` and `libcxx_shim` in `hardware/nothing`)
- **Glyph Lights**: Built `aw20036` Glyph LED kernel driver (`led_aw20036.ko`) and bundled `FroggerGlyph` app with drag-and-drop priority reordering and crash fix
- **NFC**: Fixed ST21NFCL chip detection
- **Wireless Display (WFD)**: Restored WFD/Miracast stack from B4.1 blobs
- **SELinux**: Enforcing policy including ADSP glink wakeup node labeling and face unlock policies
- **Kernel (`6.1.177`)**: Added `frogger.config` fragment, Nothing OIS regulator control, thermal/power supply fixes, and techpack module build fixes (`aw882xx`, `qcacld-3.0`, `video-driver`, `touch-drivers`, `graphics-kernel`)

---

## Source Changelog (Evolution X 11.13)
- Bumped Evolution X to **`11.13`**
- Enabled Material Design 3 Expressive (`is_expressive_design_enabled=true`) and updated Settings About Phone / Model page with Material 3 Expressive redesign & holographic logo
- Updated bootanimation from Pixel 11 series and default wallpaper from `CD1A`
- Enabled `enable_create_any_bubble` flag and speed-compiled `AppLocker` & `GameSpace`
- **SystemUI & Fonts**: Fixed volume panel not showing in legacy keyguard mode; Material 3 Expressive fonts now follow selected font; fixed font NPE/reset and cache override issues; alphabetical sorting in Evolver font picker
- **Evolver & PIF**: Updated keybox repo URL, updated PIF default fingerprint, redesigned spoofing reset buttons, and animated Evolution X logo in About
- **Settings**: Backported new Settings icon, fixed auto-confirm PIN checkbox tint, tinted volume slider icons, and fixed tether offload reset

---

## Notes / Things to Test on First Boot
- **Stock `frameworks/base` & `Settings` patches**: The local manifest kept Evolution X's upstream `frameworks/base` and `packages/apps/Settings`, so the two small Lineage-specific device patches from `frogger-lineage` (60 Hz minimum refresh rate floor and `config_face_enroll_hal_preview`) are not cherry-picked yet. If brightness flickers at 30 Hz or face enrollment preview is blank, those two patches can be ported directly onto Evolution X.
