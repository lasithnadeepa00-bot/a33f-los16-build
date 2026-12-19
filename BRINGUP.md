# LOS 16.0 (Android 9) bringup notes for A33f

Base sources are 17.1-oriented. To make a real 16.0 build, fork and adapt.

## 1) Create bringup branches
Fork these (or create your own):
- `device_oppo_a33` -> new branch `lineage-16.0-a33f` (from `lineageos-17.1`)
- `vendor_oppo_a33` -> `lineage-16.0-a33f` (from `lineage-17.1`, may mostly work as-is)
- `kernel_oppo_A37f` -> `lineage-16.0-a33f` (from `lineage-17.1`)

Update `local_manifests/a33f.xml` to point to your forks/branches.

## 2) Device tree changes (17.1 -> 16.0)
Check/adjust:
- `AndroidProducts.mk` / product makefile name: 17.1 uses `lineage_A33.mk` (COMMON_LUNCH_CHOICES `lineage_A33-userdebug`). LOS 16.0 still uses `lineage_*.mk`, but verify.
- `PRODUCT_NAME` / `PRODUCT_DEVICE` must match lunch target.
- Remove/guard 17.1-only overlays/configs (AOSP/Lineage 17.1 APIs not in 16.0): livedisplay, trust HAL, some overlays, `PRODUCT_SOONG_NAMESPACES` differences.
- HIDL manifests/compatibility matrix: compare with a known msm8916 16.0 device (e.g. other msm8916_32 trees) and drop 17.1-only HAL entries.
- Sepolicy: 16.0 sepolicy layout differs from 17.0/17.1; expect denials/compile errors.
- `extract-files.sh` / `setup-makefiles.sh`: align with 16.0 templates.

## 3) Kernel
- `TARGET_KERNEL_SOURCE := kernel/oppo/msm8939` and defconfig `lineageos_a37f_defconfig` (from 17.1 tree). Keep arm64 kernel + 32-bit userspace as current.
- 16.0 build may need different toolchain defaults; test with LOS 16.0 default clang/gcc setup.
- DTB tool: `dtbToolOppo` (device tree sets this) must be available.

## 4) Vendor
- `vendor_oppo_a33` lineage-17.1 blobs may work on 16.0 for basic boot, but camera blobs are sensitive (we already saw msm8916 camera ABI issues). Prefer 16.0-compatible msm8916 camera stack if boot loops/hangs occur.
- Keep `proprietary-files.txt` in sync with actual blobs.

## 5) Known A33f-specific pitfalls
- Camera: msm8916 camera stack is fragile; kernel HAL ioctl ABI must match userspace (we hit `VIDIOC_MSM_SENSOR_INIT_CFG32` mismatch earlier). On a 16.0 ROM, prefer the camera HAL/blob set that matches that ROM's kernel.
- Double tap to wake: `/proc/touchpanel/double_tap_enable` (Synaptics S3203) — can be enabled via init script/module.
- Flashlight: torch node may not expose as LED on this kernel; depends on camera/flash stack.

## 6) Build sanity checklist
- `lunch lineage_A33-userdebug` resolves.
- `mka bootimage` succeeds before full `bacon`.
- If dtbTool fails, confirm `dtbToolOppo` host tool is built/present.
- If sepolicy fails, start by relaxing device-specific policies to match 16.0 style.

## 7) After a bootable build
- Backup before flash (wipe required for 10->9 downgrade).
- Test: boot, RIL/SIM, Wi-Fi, audio, touchscreen, DT2W, camera, flashlight, video, SELinux enforcing status.
