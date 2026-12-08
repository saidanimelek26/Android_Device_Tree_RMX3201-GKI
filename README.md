# TWRP Device Tree for Realme C21 (RMX3201) - GKI 6.6

This TWRP device tree for **Realme C21 (`RMX3201` / Project `20701`)** is updated with the ported **Android Common Kernel (`android15-6.6`, Linux 6.6.144 GKI 2.0)** and modular hardware drivers.

## Included GKI Prebuilts & Modules
- `prebuilt/kernel`: Compressed GKI 6.6 kernel (`Image.gz`)
- `prebuilt/dtb/mt6765.dtb`: MT6765 + RMX3201 Device Tree (`rmx3201.dtimg`)
- `prebuilt/recovery_dtbo`: GKI recovery DTBO (`recovery_dtbo_gki.img`)
- `recovery/root/lib/modules/`: 31 stripped `.ko` modules + `modules.load` + `modules.dep`
  - Display (`simpledrm.ko` with XBGR->XRGB blit)
  - Storage / eMMC (`mtk-sd.ko`, `cqhci.ko`)
  - USB / ADB / MTP (`musb_hdrc.ko`, `mediatek.ko`, `phy-mtk-tphy.ko`, `phy-generic.ko`, `usb_f_mtp.ko`)
  - Touchscreen (`oppo_touchscreen.ko` supporting all 6 RMX3201/20701 ICs: `HX83102D`, `HX83112A`, `FT8006S`, `FT8722`, `NT36525B`, `ILI9882N`)
  - PMIC & Sensors (`mtk-pmic-wrap.ko`, `mt6397.ko`, `rmx3201_sensors.ko` for CPU thermal & battery capacity)
- `recovery/root/vendor/firmware/tp/20701/`: Touch firmware binaries for all 20701 panel variants

## Manual Build
```bash
export ALLOW_MISSING_DEPENDENCIES=true
. build/envsetup.sh
lunch twrp_RMX3201-eng
mka recoveryimage
```
