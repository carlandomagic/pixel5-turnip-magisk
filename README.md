# Pixel 5 Adreno 620 — Turnip Magisk build

This repository builds a Pixel 5-specific Magisk module containing Mesa Turnip (Freedreno) Vulkan for **redfin / Adreno 620**.

## Version and reproducibility

The exact build inputs are kept in [versions.env](versions.env):
- `MESA_VERSION`: exact Mesa source tag from the Mesa mirror.
- `BUILDER_REF`: exact 40-character commit of the upstream Android Turnip builder.

The scheduled upstream checker compares stable Mesa tags and the builder's `stable-gcc-build` branch. When either advances, it opens a pull request updating the pinned inputs. The build workflow runs against that pull request; failed builds do not publish releases. Review and merge a successful update PR to build and publish a new release. Release builds never use a moving upstream branch.

The build keeps the Android GCC/NDK sysroot at API 34 while setting Mesa's strict Android platform target to API 37 for the Pixel 5 LineageOS runtime and Vulkan extension allowlist. The installer requires Android API 35 or newer because the tested extension dependency chain includes `VK_KHR_map_memory2`, which Mesa's Android allowlist enables from API 35.

## Magisk app updates

The module includes Magisk's standard `updateJson` feed. After the updater-enabled module has been installed once, Magisk can check the feed and offer newer releases in its Modules interface. The app asks the user to initiate the update; this module does **not** silently replace a live GPU driver or install updates in the background.

The feed is published at [update.json](update.json) after a successful release. Releases include the flashable ZIP and SHA-256 files.

**One-time migration:** The original `v26.3.3` ZIP predates the update feed. Devices already running that original package must manually install the first updater-enabled release once. Subsequent releases can be offered by Magisk.

## Build and verification

GitHub Actions:
1. Checks host build dependencies.
2. Fetches the pinned builder commit and exact Mesa source tag.
3. Builds with the Pixel 5 KGSL configuration and Android strict filtering.
4. Checks the required Vulkan extension allowlist, AArch64 ELF, required extension strings, and absence of debug sections.
5. Checks the Magisk ZIP and records the driver and package SHA-256 hashes.
6. Publishes a release only after a successful build on `main`.

The release tag identifies the Mesa version, builder commit, and repository commit used for the build.

## Magisk overlay layout

The driver is packaged at:

```
system/vendor/lib64/hw/vulkan.adreno.so
```

On the device, this overlays:

```
/vendor/lib64/hw/vulkan.adreno.so
```

The installer checks the Pixel 5 codename, 64-bit ARM userspace, Android API level, stock Adreno Vulkan HAL, KGSL device node, and driver ELF header. It applies the stock Vulkan HAL SELinux type `same_process_hal_file`.

## Runtime diagnostics

Open the module's **Action** button in Magisk to write:

```
/sdcard/Download/turnip-pixel5-diagnostics.txt
```

The report includes module metadata, module and active driver paths, KGSL identification, and recent Vulkan/Turnip/Freedreno log messages.

## Compatibility and recovery

A successful compile and ELF validation do not prove runtime stability. The module is built for Pixel 5 Adreno 620/KGSL, but compatibility still depends on the device's Android and vendor combination. Android Vulkan HAL loading, KGSL initialization, Android buffer interoperability, synchronization, and application rendering must be tested on-device. The module does not force Android's system renderer or applications to use Vulkan.

Magisk provides a systemless overlay; the stock vendor partition is not modified. Disable or remove the module in Magisk to restore the stock driver. If Android cannot boot, use Magisk Safe Mode or ADB to disable/remove the module.
