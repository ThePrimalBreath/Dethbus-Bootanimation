<div align="center">

<h1><img src="assets/header.png" alt="Dethbus Boot Animation" width="820"></h1>

**Custom Android boot animation with the Vancouver Dethbus logo**

[![Release](https://img.shields.io/github/v/release/ThePrimalBreath/dethbus-bootanimation?style=flat-square&labelColor=1f092e&color=3f6e17)](https://github.com/ThePrimalBreath/dethbus-bootanimation/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ThePrimalBreath/dethbus-bootanimation/total?style=flat-square&labelColor=1f092e&color=3f6e17)](https://github.com/ThePrimalBreath/dethbus-bootanimation/releases)
[![License](https://img.shields.io/github/license/ThePrimalBreath/dethbus-bootanimation?style=flat-square&labelColor=1f092e&color=3f6e17)](LICENSE)

<img src="assets/preview.webp" alt="The Vancouver Dethbus logo spins up throwing sparks, zips away, then flashes back in and spins down to a stop" width="260">

</div>

> [!CAUTION]
> Replacing the boot animation needs root and changes a system file. Keep a copy of your stock `bootanimation.zip`, and know how to disable modules from your root manager's safe mode or recovery before you start.

A full-screen boot animation built around the Vancouver Dethbus logo. The logo holds still, spins up throwing sparks, zips off screen, then flashes back in and spins down to a stop. The loop ends on its first frame, so it repeats without a jump for as long as your phone takes to boot.

## Features

- **Seamless loop:** still logo, slow-to-fast spin, sparks and lens-distortion waves, zip out, short pause, accelerating flash back in, spin down to the starting frame.
- **Short logo hold** of about 1.25 seconds before the spin starts.
- **256-colour frames** to keep the zip small without visible banding.
- **Two downloads:** the source video (`bootvideo.mp4`) for the Video to Bootanimation module, and a ready `bootanimation.zip`.
- **Standard format:** a stored (uncompressed) `bootanimation.zip` with `desc.txt` and PNG part folders, as described in the [AOSP bootanimation format](https://android.googlesource.com/platform/frameworks/base/+/main/cmds/bootanimation/FORMAT.md).

## Install

There are two ways to install it. Option 1 needs no PC and works with a write-protected `/system`.

### Option 1: Video to Bootanimation module (recommended)

[Video to Bootanimation](https://github.com/Magisk-Modules-Alt-Repo/video-to-bootanimation) by rhythmcache turns an MP4 into a boot animation while it installs, for Magisk and KernelSU.

1. Download `bootvideo.mp4` from [Releases](https://github.com/ThePrimalBreath/Dethbus-Bootanimation/releases/latest).
2. Put it in the top of your internal storage, so the path is `/sdcard/bootvideo.mp4`.
3. Download the module from its [releases page](https://github.com/Magisk-Modules-Alt-Repo/video-to-bootanimation/releases) and flash it in your root manager. It builds the boot animation from the video during the install.
4. Reboot.

> [!NOTE]
> Tested and working on HyperOS 3 (Redmi Note 15 5G), even though the module's own README lists MIUI and HyperOS as not tested yet. It also notes that KernelSU can keep showing "flashing" after it finishes: once the log says "Done", go back. Optional settings (resolution, fps, install location) go in `/sdcard/cfg.txt`, as described in its README.

### Option 2: Replace the zip by hand

1. Download `bootanimation.zip` from [Releases](https://github.com/ThePrimalBreath/Dethbus-Bootanimation/releases/latest).
2. Find where your phone keeps its stock animation:

   ```sh
   su -c "ls -l /system/media/bootanimation.zip /product/media/bootanimation.zip /oem/media/bootanimation.zip 2>/dev/null"
   ```

3. If that folder is writable, rename the stock file to `bootanimation.zip.bak`, copy the new `bootanimation.zip` in its place, set its permissions to `644` (`rw-r--r--`) and reboot. To go back, delete the new file and rename the backup.

On most phones from Android 10 on, `/system` and `/product` are read-only and this fails; use Option 1.

## Usage

Nothing to run: it plays on every boot. The preview above is a reduced version of the real animation.

## Limitations

- Made and tested on a Redmi Note 15 5G (HyperOS, 720 x 1594 preview). Other screen sizes scale it to fit, so it may look slightly stretched or letterboxed.
- On kernels with SUSFS, mount hiding can stop the boot animation service from seeing a module-mounted file. If Option 1 installs but the stock animation still plays, this is the likely cause.

## Contributing

Bug reports and ideas are welcome through the [issue forms](https://github.com/ThePrimalBreath/dethbus-bootanimation/issues/new/choose). Read the [contributing guide](https://github.com/ThePrimalBreath/.github/blob/main/CONTRIBUTING.md) first. Changes are listed in the [CHANGELOG](CHANGELOG.md).

## Credits

Thanks to [rhythmcache](https://github.com/rhythmcache) for [Video to Bootanimation](https://github.com/Magisk-Modules-Alt-Repo/video-to-bootanimation), which makes installing this from a plain video possible.

## License

Free to use with credit; derivative works must use the same license. [GPL-3.0](LICENSE) © Primal Breath, with an attribution term under section 7(b) set out in [NOTICE.md](NOTICE.md).

<div align="center">
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png">
  <img src="assets/divider-light.png" alt="" width="420">
</picture>
<br>
<a href="https://github.com/ThePrimalBreath">More from Primal Breath</a>
</div>
