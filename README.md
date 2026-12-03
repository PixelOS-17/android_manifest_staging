# PixelOS

This is the PixelOS-17 staging manifest for Android 17 QPR2 test builds.
It tracks PixelOS-17 forks that are not in the production manifest yet.
For production sources, use [PixelOS-AOSP/android_manifest](https://github.com/PixelOS-AOSP/android_manifest).

## Getting Started

To get started with the PixelOS source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

To initialize your local repository, run:

```bash
repo init -u https://github.com/PixelOS-17/android_manifest_staging.git -b seventeen-qpr2 --git-lfs
```

Then, sync the repository:

```bash
repo sync
```

## Building the System

Initialize the ROM build environment by sourcing the envsetup.sh script:

```bash
source build/envsetup.sh
```

After cloning the device-specific sources, use breakfast to configure the build for your device:

```bash
breakfast devicecodename
```

Start the compilation:

```bash
m pixelos
```

## Submitting Patches
Patches are always welcome! Feel free to submit your patches via [PixelOS Gerrit](https://review.pixelos.net/).
