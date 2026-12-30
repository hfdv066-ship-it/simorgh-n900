# Simorgh OS for Nokia N900

Bootable microSD image (4 MB raw, 188 KB compressed).

## Download

Direct download (188 KB, xz-compressed):
https://simorgh-n900-dl-faffgc-preview.freebuff.site/simorgh-sd.img.xz

SHA256 (raw .img): `62f97fd5694938661563989982eeda0edd14684fffde3349a740a953f397b287`

## Flash to microSD

Windows (balenaEtcher):
1. Download `simorgh-sd.img.xz` from the link above.
2. Decompress with 7-Zip to get `simorgh-sd.img`.
3. Open balenaEtcher, select `simorgh-sd.img`, select your microSD card, click Flash.

Linux/macOS:
```
xz -d simorgh-sd.img.xz
sudo dd if=simorgh-sd.img of=/dev/sdX bs=1M status=progress
sync
```

## Boot the N900
1. Insert the microSD card.
2. Power on the phone.
3. Boot menu appears: "Simorgh" and "Maemo".
4. Touch a row to choose, or wait 5 seconds to boot Simorgh.
5. Your choice is saved; next boot uses it as default.

## Contents
- Kernel (graphics, second batch of apps, Persian RTL)
- calc app
- Wi-Fi firmware: wl1251-fw.bin, wl1251-nvs.bin

## QEMU test (vexpress ARMv7)
- Boot, home, all 19 apps open, language toggle, Persian RTL, auto-lock: 21/21 checks pass.

## Unverified on real N900 hardware
- DSS display, TSC2005 touch, wl1251 Wi-Fi, SMIA camera, TWL4030 power, Maemo chainload.
