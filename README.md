# Pixel 5 Adreno 620 — Turnip Magisk build

This repository builds a Pixel 5-specific Magisk module containing Mesa Turnip (Freedreno) Vulkan for **redfin / Adreno 620**.

## Build

GitHub Actions builds Mesa **26.3.3** using the upstream
[v3kt0r-87/Mesa-Turnip-Builder](https://github.com/v3kt0r-87/Mesa-Turnip-Builder)
`stable-gcc-build` branch and Android API 34 target with the KGSL kernel interface.

The workflow runs a host dependency preflight, builds the driver, then repackages the installer for the Pixel 5. The final installer:

- Checks device codename `redfin`, 64-bit ARM ABI, Adreno Vulkan HAL, and `/dev/kgsl-3d0`.
- Requires system API 34 or newer.
- Overlays only `/vendor/lib64/hw/vulkan.adreno.so`; it does not create a duplicate `/system/vendor` overlay.
- Uses the SELinux label already used by the stock Vulkan HAL: `same_process_hal_file`.
- Does not delete application shader/GPU caches or modify the stock vendor partition.

## Install

1. Open the repository's **Actions** tab.
2. Open the latest successful **Build Pixel 5 Turnip Magisk module** run.
3. Download the **Pixel5-Adreno620-Turnip-26.3.3-Magisk** artifact.
4. Extract the downloaded artifact ZIP. The inner `Pixel5-Adreno620-Turnip-26.3.3-Magisk.zip` is the file to install through Magisk.
5. Keep a way to disable the module from recovery/safe mode if the driver causes a boot or graphics problem.

## Compatibility warning

A successful compile and ELF validation do not prove runtime stability. The module is built for the Pixel 5's Adreno 620/KGSL hardware, but it has not yet been runtime-tested on your exact LineageOS system/vendor combination. Magisk provides an overlay; the stock vendor file is not deleted.
