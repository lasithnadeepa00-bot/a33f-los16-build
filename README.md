# A33f (OPPO A33f / Neo 7, msm8916_32) - LineageOS 16.0 (Android 9) build scaffold

This folder is a **build scaffold** (manifest + GitHub Actions workflow + notes). It does **not** contain a prebuilt ROM.

## Why LOS 16.0
- Stock is Android 5.1 (too old).
- Current Havoc/LOS 17.1 is Android 10 (a bit heavy for 2GB RAM).
- LineageOS 16.0 (Android 9 Pie) is a lighter middle option.

## Important warnings
- **Wipe required (you confirmed OK):** switching from Havoc (Android 10) to LOS 16.0 (Android 9) is a downgrade. Do a clean flash / wipe data. Back up photos, chats, etc first.
- **Bringup risk:** A33f trees exist for 17.1 (`LayeardDevMod`), not officially for 16.0. Expect build/fix work (camera, RIL, sensors, sepolicy). Do not flash until a build boots and you have stock boot.img / recovery backup.
- **No wipe/flash performed by this repo.** Flashing is manual.

## Device facts (confirmed)
- Model: OPPO A33f (`A33F` / prjVersion 15035), msm8916, 32-bit userspace
- Kernel source used by 17.1 tree: `LayeardDevMod/kernel_oppo_A37f` (msm8939 tree name, arm64 kernel)

## Sources (known)
- Device: https://github.com/LayeardDevMod/device_oppo_a33 (branch `lineageos-17.1`)
- Vendor: https://github.com/LayeardDevMod/vendor_oppo_a33 (branch `lineage-17.1`)
- Kernel: https://github.com/LayeardDevMod/kernel_oppo_A37f (branch `lineage-17.1`)
- Local manifest refs (LOS 15.1-era, for context): https://github.com/LayeardDevMod/local_manifests

## How to build (Linux, recommended local)
You need Ubuntu 20.04/22.04 (or similar), 200GB+ free disk, 16GB RAM (8GB possible with swap), good internet.

```bash
# deps (Ubuntu)
sudo apt-get update
sudo apt-get install -y git-core gnupg flex bison build-essential zip curl zlib1g-dev \
  gcc-multilib g++-multilib libc6-dev-i386 libncurses5 lib32ncurses5-dev x11proto-core-dev \
  libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig python3 rsync

# repo tool
mkdir -p ~/bin && curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo && export PATH=~/bin:$PATH

mkdir -p ~/android/los16 && cd ~/android/los16
repo init -u https://github.com/LineageOS/android.git -b lineage-16.0 --git-lfs
mkdir -p .repo/local_manifests
# copy local_manifests/a33f.xml from this scaffold into .repo/local_manifests/
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags

# bringup: copy device/vendor/kernel into place (see BRINGUP.md)
source build/envsetup.sh
lunch lineage_A33-userdebug   # device name may differ; confirm in device tree
m bacon -j$(nproc)
```

## How to build (GitHub Actions)
See `.github/workflows/build-los16-a33f.yml`. It is a **template**: you must fork/create the device/vendor/kernel repos/branches it references and expect to iterate on build errors.

## Flash (manual, after you have a working build)
- Backup everything (wipe required).
- Keep stock boot.img / a working recovery.
- Clean flash via recovery (system/vendor/boot + data wipe as required).
- First boot can take 10-15 minutes.

## Files
- `local_manifests/a33f.xml` - roomservice/local manifest template
- `BRINGUP.md` - what to adapt from 17.1 -> 16.0
- `.github/workflows/build-los16-a33f.yml` - CI build template
