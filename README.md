# TWRP Device Tree for Realme C21 (RMX3201) - GKI 6.6

This TWRP device tree for **Realme C21 (`RMX3201` / Project `20701`)** is updated with the ported **Android Common Kernel (`android15-6.6`, Linux 6.6.144 GKI 2.0)** and modular hardware drivers.

## Included GKI Prebuilts & Modules
- `prebuilt/kernel`: Compressed GKI 6.6 kernel (`Image.gz`)
- `prebuilt/dtb/mt6765.dtb`: MT6765 + RMX3201 Device Tree (`rmx3201.dtimg`)
  - includes the `i2c5_pins` state (GPIO48/49 = `SCL5`/`SDA5`); the mainline
    mt65xx I2C driver does not implement the vendor `scl-gpio-id` /
    `sda-gpio-id`, so without this state the charger bus never works
- `prebuilt/recovery_dtbo`: GKI recovery DTBO (`recovery_dtbo_gki.img`)
- `recovery/root/lib/modules/`: 29 stripped `.ko` modules + `modules.load` + `modules.dep`
  - Display (`simpledrm.ko` with XBGR->XRGB blit)
  - **Backlight** (`rmx3201_backlight.ko`): the hx83102d panel is a video-mode
    DSI panel with no PWM line, so the brightness is MIPI DCS `0x51` pushed to
    DSI0 (`0x14014000`) through the vendor VM-command registers, with CABC
    disabled.  Exposes `/sys/class/leds/lcd-backlight` (0..255, piecewise
    mapping: 204 -> level 400, 255 -> 4095).
  - Storage / eMMC (`mtk-sd.ko`, `cqhci.ko`)
  - USB / ADB / MTP (`musb_hdrc.ko`, `mediatek.ko`, `phy-mtk-tphy.ko`, `phy-generic.ko`, `usb_f_mtp.ko`)
  - **I2C** (`i2c-mt65xx.ko`): built in *polling* mode.  The IRQ path storms on
    this platform (`mtk_i2c_probe` requests the IRQ after the clocks are gated,
    with `INTR_STAT` pending and `INTR_MASK` not covering it), which wedges the
    CPU for minutes at boot with no USB and a black screen.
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
