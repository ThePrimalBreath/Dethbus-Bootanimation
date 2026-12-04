<div align="center">

# Dethbus Boot Animation

**Custom Android boot animation with the Vancouver Dethbus logo**

[![Release](https://img.shields.io/github/v/release/ThePrimalBreath/dethbus-bootanimation?style=flat-square)](https://github.com/ThePrimalBreath/dethbus-bootanimation/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ThePrimalBreath/dethbus-bootanimation/total?style=flat-square)](https://github.com/ThePrimalBreath/dethbus-bootanimation/releases)
[![License](https://img.shields.io/github/license/ThePrimalBreath/dethbus-bootanimation?style=flat-square)](LICENSE)

<img src="assets/preview.webp" alt="The Vancouver Dethbus logo spins up throwing sparks, zips away, then flashes back in and spins down to a stop" width="260">

</div>

> [!CAUTION]
> Replacing the boot animation needs root and changes a system file. Keep a copy of your stock `bootanimation.zip`, and know how to disable modules from your root manager's safe mode or recovery before you start.

A full-screen boot animation built around the Vancouver Dethbus logo. The logo holds still, spins up throwing sparks, zips off screen, then flashes back in and spins down to a stop. The loop ends on its first frame, so it repeats without a jump for as long as your phone takes to boot.

## Features

- **Seamless loop:** still logo, slow-to-fast spin, sparks and lens-distortion waves, zip out, short pause, accelerating flash back in, spin down to the starting frame.
- **Short logo hold** of about 1.25 seconds before the spin starts.
- **256-colour frames** to keep the zip small without visible banding.
- **Standard format:** a stored (uncompressed) `bootanimation.zip` with `desc.txt` and PNG part folders, as described in the [AOSP bootanimation format](https://android.googlesource.com/platform/frameworks/base/+/main/cmds/bootanimation/FORMAT.md).

## Install

1. Download `bootanimation.zip` from [Releases](https://github.com/ThePrimalBreath/dethbus-bootanimation/releases/latest).
2. Find where your phone keeps its stock animation:

   ```sh
   su -c "ls -l /system/media/bootanimation.zip /product/media/bootanimation.zip /oem/media/bootanimation.zip 2>/dev/null"
   ```

3. If that folder is writable, rename the stock file to `bootanimation.zip.bak`, copy the new `bootanimation.zip` in its place, set its permissions to `644` (`rw-r--r--`) and reboot.

> [!NOTE]
> On most phones from Android 10 on, `/system` and `/product` are read-only and step 3 fails. A flashable KernelSU / Magisk / APatch module version is planned for those phones.

To go back, delete the new file and rename `bootanimation.zip.bak` back to `bootanimation.zip`.

## Usage

Nothing to run: it plays on every boot. The preview above is a reduced version of the real animation.

## Limitations

- Made and tested on a Redmi Note 15 5G (HyperOS, 720 x 1594 preview). Other screen sizes scale it to fit, so it may look slightly stretched or letterboxed.
- On kernels with SUSFS, mount hiding can stop the boot animation service from seeing a module-mounted file. The planned module will need to account for that.

## Contributing

Bug reports and ideas are welcome through the [issue forms](https://github.com/ThePrimalBreath/dethbus-bootanimation/issues/new/choose). Read the [contributing guide](https://github.com/ThePrimalBreath/.github/blob/main/CONTRIBUTING.md) first. Changes are listed in the [CHANGELOG](CHANGELOG.md).

## License

Free to use with credit; derivative works must use the same license. [GPL-3.0](LICENSE) © Primal Breath, with an attribution term under section 7(b) set out in [NOTICE.md](NOTICE.md).
