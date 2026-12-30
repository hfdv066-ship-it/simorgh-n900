# Simorgh OS for Nokia N900

Bootable microSD image.

## Flash
1. Download simorgh-sd.img.xz from the release assets (or build from source).
2. Decompress: `xz -d simorgh-sd.img.xz`
3. Write to microSD: `sudo dd if=simorgh-sd.img of=/dev/sdX bs=1M status=progress && sync`
   Windows: use balenaEtcher, select the .img file.
4. Insert microSD into N900, power on, choose Simorgh in boot menu.

## What works in QEMU (vexpress)
- Boot, home, all apps open, language toggle, Persian RTL, auto-lock.

## Unverified on real N900 hardware
- DSS display, TSC2005 touch, wl1251 Wi-Fi, SMIA camera, TWL4030 power, Maemo chainload.
