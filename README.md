# Pixel 5 Adreno 620 — Turnip Magisk build

This repository builds a Magisk ZIP containing Mesa Turnip (Freedreno) for the
Pixel 5 / redfin (Adreno 620).

## Build

GitHub Actions builds the module using the upstream
[v3kt0r-87/Mesa-Turnip-Builder](https://github.com/v3kt0r-87/Mesa-Turnip-Builder)
`stable-gcc-build` branch. The workflow overrides the builder's Mesa version
pin to **26.3.3** and targets Android API 34 with the KGSL kernel interface.

1. Open the **Actions** tab.
2. Select **Build Pixel 5 Turnip Magisk module**.
3. Choose **Run workflow** if it has not started automatically.
4. Open the completed run and download the
   **Pixel5-Adreno620-Turnip-Magisk** artifact.
5. Extract the downloaded artifact ZIP; the inner
   `Pixel5-Adreno620-Turnip-Magisk.zip` is the file to install in Magisk.

The workflow validates the ZIP structure and publishes a SHA-256 checksum.

## Important compatibility warning

This is a community driver build, not a Pixel 5-validated release. A successful
compile does **not** prove that Android's Vulkan HAL will load it on this
device or that it will be stable. Keep a way to disable/remove the Magisk module
if the device boot-loops or graphics become unusable. Do not remove the stock
vendor driver; Magisk should provide the overlay.

The build uses the upstream builder as-is. It is not the same package as the
standalone app-loadable driver ZIP from nihui/mesa-turnip-android-driver.
