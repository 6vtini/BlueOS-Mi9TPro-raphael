# BlueOS for Xiaomi Mi 9T Pro (`raphael`)

Unofficial BlueOS 1.0.1 (Android 17 / LineageOS 24.0) OTA repository and release archive for **Xiaomi Mi 9T Pro / Redmi K20 Pro (`raphael`, `raphaelin`)**.

> **Attribution**
> This build is based on **BlueOS by m89wppy**: <https://github.com/m89wppy/BlueOS>
> License and third-party notices are included in [NOTICE](NOTICE), [NOTICE.md](NOTICE.md), and [LICENSE](LICENSE).

## Highlights in this build
- **Base**: BlueOS 1.0.1 (`ce646f87` / `v1.0.1-bluejay` codebase) on LineageOS 24.0 (`lineage-24.0`, Android 17, Security Patch `2026-10-01`)
- **Official BlueOS 1.0.1 Features**: Official Korean (`ko`) & 6 more languages, Arona/Plana character replies, 26-provider Voice Assistant overhaul, custom nickname setting, independent Arona/Plana widgets, `init.lineage-updater.rc` OTA directory fix
- **LG U+ (`450/06`) CarrierConfig**: Enabled VoLTE, VT, Wi-Fi Calling, Enhanced 4G LTE toggle editability, and APN editing in `CarrierConfigOverlayCommon`
- **OTA Updates**: Configured `lineage.updater.uri` to point to this repository's `updates/raphael.json`
- **Signing**: Signed with private release keys (`release-keys`)

## Clean Installation (`raphael`)
- **Required Base Firmware**: Android 11 / MIUI 12.5 (`V12.5.1.0.RFKEUXM` EEA, `V12.5.2.0.RFKMIXM` Global, or `V12.5.1.0.RFKRUXM` Russia) with an **unlocked bootloader**.
- **Steps**:
  1. Boot into Fastboot (`Power + Volume Down`), check `fastboot getvar product` (`raphael` or `raphaelin`).
  2. Run `fastboot flash recovery recovery.img`.
  3. Boot straight into Recovery (`Power + Volume Up`, release Power at the Xiaomi logo).
  4. Select **Factory reset → Format data / factory reset** and confirm. (The OTA initializes the dynamic partition layout and flashes `dtbo` / `vbmeta`.)
  5. Choose **Apply update → Apply from ADB** and run `adb -d sideload BlueOS-1.0.1-raphael-YYYYMMDD.zip`.
  6. If recovery prompts to reboot for add-ons, choose **No** (MindTheGapps is already included) and tap **Reboot system now**.
- **Future Updates**: Available wirelessly in **Settings → System → System updates** (Updater downloads and applies via recovery without wiping data).

## Source & Kernel
- BlueOS upstream: <https://github.com/m89wppy/BlueOS>
- Device trees:
  - <https://github.com/LineageOS/android_device_xiaomi_raphael>
  - <https://github.com/LineageOS/android_device_xiaomi_sm8150-common>
- Kernel source: <https://github.com/LineageOS/android_kernel_xiaomi_sm8150>
- Vendor blobs: <https://github.com/TheMuppets/proprietary_vendor_xiaomi_raphael> & <https://github.com/TheMuppets/proprietary_vendor_xiaomi_sm8150-common>

## Updating OTA metadata (`updates/raphael.json`)
```bash
python3 scripts/make-update-json.py <path/to/BlueOS-1.0.1-raphael-YYYYMMDD.zip> \
  https://github.com/6vtini/BlueOS-Mi9TPro-raphael/releases/download/<tag>/<zip-filename>
```
