# OnePlus 9 Linux charging / OTG status

Date: 2026-12-04
Kernel: 7.3.0-op9+ (sm8250-mainline fork)
Kernel repo: https://github.com/zauceee/op9-kernel (branch `op9-wip-422`)

## Battery charge limit — WORKING

Implemented in `drivers/power/supply/qcom_battmgr.c`.

- Default limit is **80%**.
- Module parameter: `/sys/module/qcom_battmgr/parameters/charge_limit_soc`
  - `echo 80 > ...` sets 80%
  - `echo 0 > ...` disables the limit
- Stops charging at the limit while the charger stays connected; resumes two
  percent below it.
- A change takes effect in ~1 s (`module_param_cb` kicks `chg_work`).
- The AP-side charging policy was previously gated behind the OTG boost GPIO
  and never ran. It is now decoupled, so Linux negotiates fast charging:
  **9 V / 2 A input, 3 A battery, ~24–26 °C**.
- Verified: `charging stopped: 8854 mV, 501 mA` at the limit,
  `charging resumed: 8428 mV, 147 mA` after raising it.

Build/install (host):

```sh
make O=../build ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     M=drivers/power/supply modules -j8
# NOTE: with M=, the .ko is written into the source tree:
#   drivers/power/supply/qcom_battmgr.ko   (NOT ../build/...)
aarch64-linux-gnu-strip --strip-debug drivers/power/supply/qcom_battmgr.ko
# copy to the phone:
#   /usr/lib/modules/7.3.0-op9+/kernel/drivers/power/supply/qcom_battmgr.ko
sudo depmod -a
sudo modprobe -r qcom_battmgr && sudo modprobe qcom_battmgr
```

Backups: old module in `WORKINGSTUFF/kernel-backups/qcom_battmgr.ko.old`
(host) and `qcom_battmgr.ko.bak` next to the installed module (phone).

## OTG — not working on Linux (hardware driver gap)

- USB role/typec is set correctly: `role=host`, `data_role=host`,
  `power_role=source`.
- VBUS regulator: `/sys/devices/platform/usb_vbus_toggle/state` is `enabled`
  (`usb1_host_vbus`, TLMM GPIO 8; the regulator reports 5 V).
- Firmware OTG notifications `0x46`/`0x47` are now handled by `qcom_battmgr`
  (OTG worker registered unconditionally; `otg_switch` parameter added).
- The vendor DT shows the real boost is the **MP2650 charger at I²C 0x5c**:
  - `qcom,mps_otg_en-gpio = <&pm8350c_gpios 1 GPIO_ACTIVE_HIGH>` (MPS boost)
  - `op,vbus-ctrl-gpio = <&pm8350c_gpios 7 GPIO_ACTIVE_HIGH>` (VBUS control)
  - `oplus,ext1-otg-en = <&tlmm 8 GPIO_ACTIVE_HIGH>` (external OTG enable)
- Setting all of those plus the firmware OTG properties still produces no 5 V.
  The MP2650 needs its OTG mode programmed over I²C; the vendor
  `oplus_chg`/`mp2650-charger` driver does that on Android. Mainline has no
  MP2650 driver.
- Conclusion: Linux OTG needs an MP2650 (or equivalent) driver/register
  sequence. It is not a sysfs or device-tree toggle.

## Kernel commits

- `19c91405e` decouple charging policy from OTG boost, add 80% limit
- `1057971b2` honor OTG notifications, fix charger notification gating
- `d20fbb184` apply charge limit immediately on parameter change
- `553d27f1f` drop unused unknown notification label

All pushed to https://github.com/zauceee/op9-kernel (`op9-wip-422`).
