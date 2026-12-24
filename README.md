# Pixel 5 Adreno 620 — Turnip Magisk build

This repository builds a Pixel 5-specific Magisk module containing Mesa Turnip (Freedreno) Vulkan for **redfin / Adreno 620**.

## Build

GitHub Actions builds Mesa **26.3.3** using the upstream
[v3kt0r-87/Mesa-Turnip-Builder](https://github.com/v3kt0r-87/Mesa-Turnip-Builder)
`stable-gcc-build` branch and the KGSL kernel interface. The GCC cross-compilation sysroot remains at API 34, while Mesa's strict Android platform target is API 37 to match the Pixel 5's LineageOS runtime and its Vulkan extension allowlist.

The workflow runs a host dependency preflight, verifies the exact Mesa tag and required Android extension allowlist entry, builds the driver with strict Android filtering, strips debug sections using LLVM, checks the resulting ELF architecture and required extension strings, records its dynamic section and SHA-256, and packages the Magisk module.

## Magisk overlay layout

The driver is packaged at:

```
system/vendor/lib64/hw/vulkan.adreno.so
```

Magisk module files intended for the vendor partition must be placed under the module's `system/vendor/` tree. A top-level `vendor/` directory is not used as the equivalent overlay path. On the device, this module path is intended to replace:

```
/vendor/lib64/hw/vulkan.adreno.so
```

The installer checks the Pixel 5 codename, 64-bit ARM userspace, Android API level, stock Adreno Vulkan HAL, KGSL device node, and driver ELF header. It applies the stock Vulkan HAL SELinux type `same_process_hal_file`.

## Runtime diagnostics

After installing and rebooting, open the module's **Action** button in Magisk to write:

```
/sdcard/Download/turnip-pixel5-diagnostics.txt
```

The report includes module metadata, the module and active driver paths, KGSL identification, and recent Vulkan/Turnip/Freedreno log messages.

The build also publishes `turnip-dynamic-section.txt` and `turnip-driver.sha256` so the packaged binary's ELF dependencies and identity can be inspected.

## Install

1. Open the repository's **Actions** tab.
2. Open the latest successful **Build Pixel 5 Turnip Magisk module** run.
3. Download the **Pixel5-Adreno620-Turnip-26.3.3-Magisk** artifact.
4. Extract the downloaded artifact ZIP. Install the inner `Pixel5-Adreno620-Turnip-26.3.3-Magisk.zip` through Magisk.

## Compatibility warning

A successful compile and ELF validation do not prove runtime stability. The module is built for the Pixel 5's Adreno 620/KGSL hardware, but it still needs runtime testing on the target LineageOS system/vendor combination. Android Vulkan HAL loading, KGSL initialization, Android buffer interoperability, synchronization, and application rendering must be tested on-device. This repository does not force Android's system renderer or applications to use Vulkan.

Magisk provides a systemless overlay; the stock vendor partition is not modified. Disable or remove the module in Magisk to restore the stock driver.
