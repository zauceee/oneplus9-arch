# AGENTS.md

A guide for AI coding agents (and humans) working on this repository.

This repo installs and maintains **Arch Linux ARM on the OnePlus 9 / 9 Pro
(`lemonade` / `lemonadep`, SM8350)**. It is a real-device port: a wrong flash
can erase Android, corrupt a partition, or leave the phone unbootable. Treat
every install, flash and partition command as destructive until the user has
explicitly approved it.

This file is intentionally generic. It must not contain a maintainer's
filesystem paths, IP addresses, SSH keys, passwords or other personal data.

---

## 1. Read this before touching anything

Read, in this order:

1. `README.md` — what the port supports.
2. `docs/INSTALL.md` — the destructive install path. Read it fully before
   suggesting any flash command.
3. `docs/STATUS.md` — known problems, measurements, and what is actually
   tested.
4. `docs/HARDWARE.md` — SoC/display/touch/USB/charging details and traps.
5. `docs/op9-display.md` — fork display findings (stable modes, 2-lane,
   YUV, alt-mode debounce, debug warning).
6. `docs/op9-linux-charging.md` — fork charging/OTG findings.

Then inspect the actual tree:

```sh
git status
git log --oneline -10
git branch -a
```

Do not assume a branch is the deployed one. Confirm with the user.

---

## 2. Golden rules

- **Never write** `xbl`, `persist`, `modem`, the EFS partitions, or `param`
  unless the user has a verified, specific recovery plan. Those hold
  phone-unique data.
- **Never rewrite the boot GPT with `sgdisk`.** The boot GPT is on a UFS LUN
  with 4096-byte sectors and only 96 entries. Use `tools/op9-slot.c`
  (`op9-slot`) for slot attributes.
- **Never flash `boot_a`/`boot_b`, `super`, or `userdata` just to "try
  something".** Flash only the slot and image the user asked for. Android and
  Linux may share slots differently on each deployment.
- **Never leave `drm.debug` enabled.** `drm.debug=0x102` logs the internal DSI
  IRQ at ~120 Hz, floods dmesg, and has wedged the compositor in `D` state.
  Set it back to `0` immediately after a short capture.
- **Do not deploy experimental branches by default.** YUV 4:2:2 and the
  alt-mode debounce are preserved for reference, not for the stable image.
- **Ask before destructive or irreversible actions.** Inspection, building,
  and reading logs are safe. Flashing, partitioning, formatting and `fastboot
  boot` are not.
- **Back up before changing layout.** `persist`, modem/EFS partitions, boot
  images and the current root filesystem are not reproducible.
- **No secrets or personal data in commits.** No firmware dumps, `persist`
  images, sensor calibration, SSH keys, passwords, personal paths or private
  IPs. Check `git diff` before committing.

---

## 3. Repository map

| Path | Purpose |
|---|---|
| `kernel/patches/` | Kernel patch series applied to Linux v7.3, in numeric order |
| `kernel/op9.config` | Kernel config used by the build and CI |
| `kernel/build.sh` | Fetches v7.3, applies the series, builds Image/DTB/modules |
| `initramfs/` | USB NCM + telnet rescue initramfs and its build scripts |
| `scripts/op9-boot-image.sh` | Packs Image + stock DTB + initramfs into a flashable boot image |
| `scripts/mkboot.sh` | `mkbootimg` wrapper; `CMDLINE=` is passed through |
| `rootfs/` | Config files and systemd services copied onto Arch Linux ARM |
| `userspace/` | PKGBUILDs/patches for libcamera, hexagonrpc, iio-sensor-proxy, phoc, wlroots, modem tools, FEX |
| `firefox/` | FFmpeg patch and shim for hardware video decoding |
| `tools/` | Small helper programs (`op9-slot`, `touchboost`, `dmcreate`, …) |
| `docs/` | Install guide, status, hardware, charging and display notes |
| `.github/workflows/` | CI that proves the patch series applies and packages releases |

`kernel/work/` is ignored build state. Do not commit it.

---

## 4. Reference stable profile

These are the settings this fork is expected to keep unless a task explicitly
targets an experiment:

- Kernel release: `7.3.0-op9+` (`CONFIG_LOCALVERSION="-op9"`). Do not rename
  the release suffix casually; modules and boot images depend on it.
- `drm.debug = 0`.
- Linux charge limit: `80` (`charge_limit_soc`), applied immediately.
- External display: **1080p90 6-bit RGB, 1 lane** is the stable daily mode.
  **1080p60 8-bit RGB, 1 lane** is the stable alternative when colour depth
  matters more than refresh rate.
- Alt-mode module: the **original** driver. The 500 ms debounce is not
  deployed.
- YUV 4:2:2: not deployed.
- Linux OTG: not working; see §8.

Treat this as the "known good" point. Do not regress it for an experiment
without the user's explicit approval.

The fork's kernel work is maintained in the companion kernel tree linked from
`docs/op9-linux-charging.md` (branch `op9-wip-422` at the time of writing).
Access may be required. The **in-repo `kernel/patches/` series is the upstream
baseline**, and historically does not contain the fork's `qcom_battmgr`
charge-limit commits. If you do not have the companion tree:

- The recipe build still produces a bootable upstream-baseline kernel.
- The 80% charge limit and OTG notification changes are **not** included.
- Port them deliberately from the companion tree / commit hashes listed in
  `docs/op9-linux-charging.md`; do not silently claim the repo already
  contains them.

Experimental kernel branches:

| Branch | Purpose | Stable? |
|---|---|---|
| `op9-wip-422` | Default RGB + charging work | Yes, reference |
| `op9-yuv422-wip` | YUV 4:2:2 phone-side work | No; dock rejects it |
| `op9-altmode-debounce` | 500 ms alt-mode debounce | No; lane loss remains |

Reference kernel checkpoint at the time of writing: `op9-wip-422` =
`a5905d51d`. Re-check the branch before relying on a hash.

### Reference dual-boot deployment

The maintainer's reference phone dual-boots:

- Android on slot `_a`.
- Arch Linux ARM on slot `_b`.
- Arch rootfs on a dedicated ext4 partition labelled `LINUX_ROOT`, not on
  Android `userdata`.
- The boot image's initramfs searches `LINUX_ROOT` first.
- Android keeps its own native charge limit (Lineage/crDroid Charging control).

This is **not** the upstream single-boot install in `docs/INSTALL.md`. The
in-repo `initramfs/init` still searches `userdata`; a reference dual-boot boot
image uses a locally modified init that searches `LINUX_ROOT`. If you rebuild
the initramfs, adapt the root lookup first. Do not ship a boot image that
cannot find its root filesystem.

---

## 5. Build commands

### Prerequisites

A Linux host with an AArch64 cross toolchain and Android boot-image tools:

```sh
aarch64-linux-gnu-gcc
make, bc, bison, flex, libssl-dev, libelf-dev
cpio, kmod, python3, zstd, bzip2
mkbootimg, unpack_bootimg
fastboot, adb          # only for flashing/testing
```

### Full build (what CI does)

```sh
git clone <this-repo-url> oneplus9-arch
cd oneplus9-arch

kernel/build.sh work
initramfs/busybox.sh work/busybox
initramfs/build.sh work/busybox work/initramfs.gz
```

Outputs:

```
work/build/arch/arm64/boot/Image
work/build/op9-builtin.dtb
work/modroot/lib/modules/
work/initramfs.gz
```

Notes:

- `kernel/build.sh` applies `kernel/patches/*.patch` with `git am` and writes
  a `work/patches.sha256` marker. If the series changes, it resets the work
  tree to v7.3 and reapplies from scratch.
- **Do not run `kernel/build.sh` against a dirty live kernel checkout.** The
  reset can discard uncommitted work. Use a separate scratch `work` directory
  or commit/push first.
- The kernel uses `CONFIG_ARM64_OP9_BUILTIN_DTB`; the bootloader needs the
  stock DTBs in the boot image, but the kernel ignores them and uses its
  built-in DTB.

### Incremental module build

For a single driver, from the kernel checkout:

```sh
make O=../build ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
     M=drivers/power/supply modules -j"$(nproc)"
```

With `M=`, the `.ko` is written **into the source tree**, not into `../build`.
Strip it and copy it to the phone's matching module directory:

```sh
aarch64-linux-gnu-strip --strip-debug drivers/power/supply/qcom_battmgr.ko
# on the phone:
#   install into /usr/lib/modules/$(uname -r)/kernel/drivers/...
#   depmod -a
#   modprobe -r <module> && modprobe <module>
```

Rebuilding a module does not rebuild the kernel `Image`. Keep Image and
modules coherent if you change built-in code or module ABI.

### CI

`.github/workflows/kernel.yml` runs on every push/PR touching `kernel/`,
`initramfs/`, `scripts/` or the workflow:

- Builds the initramfs.
- Fetches Linux v7.3.
- Applies the series and builds `Image`, the built-in DTB and modules.
- Packages `Image`, `modules-*.tar.zst` and the boot-image scripts.

`.github/workflows/release.yml` publishes those artifacts on a `v*` tag.
Do not push a series that fails CI.

---

## 6. Boot image and flashing

Build a boot image with the user's own `vendor_boot.img`:

```sh
CMDLINE="fw_devlink=permissive deferred_probe_timeout=30 fw_devlink.sync_state=timeout mem_sleep_default=s2idle console=tty0" \
  scripts/op9-boot-image.sh \
  vendor_boot.img \
  work/build/arch/arm64/boot/Image \
  work/initramfs.gz \
  op9-boot.img
```

The stock DTB blob must come from the user's `vendor_boot.img`; it is not in
the repo. The custom 90 Hz EDID is also device/monitor-specific and is not in
the repo; see `docs/op9-display.md` before adding `drm.edid_firmware=...`.

Test without flashing:

```sh
adb reboot bootloader          # or: systemctl reboot --reboot-argument=bootloader
fastboot devices
fastboot getvar current-slot
fastboot boot op9-boot.img     # send once
```

`fastboot boot` changes nothing, but the bootloader may change the active slot
if bootloader commands are repeated in a loop. Send it once and check the
result over USB/serial, not by assuming the screen should light up.

Flash only after confirming the slot and that the user has backups:

```sh
fastboot flash boot_b op9-boot.img   # example: Arch slot _b
fastboot reboot
```

On the reference dual-boot phone, `_a` is Android and `_b` is Arch. On a
single-boot install the slot may differ. **Confirm with the user; never flash
the Android boot slot by accident.**

Switch slots:

```sh
fastboot --set-active=b      # Arch on the reference phone
fastboot --set-active=a      # Android on the reference phone
fastboot reboot
```

Slot state:

```sh
op9-slot show
```

Do not edit GPT attributes by hand.

### Recovery

- Initramfs rescue: the boot image's initramfs provides USB NCM + telnet and a
  serial shell. `op9.noswitch` stays in the initramfs; `op9.reboot_after=N`
  warm-reboots after N seconds for log capture. Addresses are documented in
  `initramfs/init`.
- Boot Android on its slot if Arch will not boot.
- Reflash a known-good boot image before changing partitions.
- Keep offline copies of the original `boot`, `vendor_boot`, `dtbo` and
  `vbmeta` images. `OPBACKUP`-style images are for the maintainer's own phone;
  do not expect them in the repo.

---

## 7. Runtime verification

Use these checks after any kernel, boot-image, charging or display change.

```sh
# Kernel and boot
uname -r
cat /proc/cmdline
op9-slot show

# Debug state (must be 0)
cat /sys/module/drm/parameters/debug

# Charge limit
cat /sys/module/qcom_battmgr/parameters/charge_limit_soc
cat /sys/module/qcom_battmgr/parameters/otg_switch
for p in /sys/class/power_supply/*; do
    [ -r "$p/capacity" ] && \
      echo "$(basename "$p"): $(cat "$p/capacity")% $(cat "$p/status")"
done

# External display
cat /sys/class/drm/card1-DP-1/status
cat /sys/class/drm/card1-DP-1/enabled
sudo cat /sys/kernel/debug/dri/1/DP-1/dp_debug
```

Interpretation:

- `bpp = 24` → 8-bit; `bpp = 18` → 6-bit.
- `num_lanes = 1` is the stable reference; `2` is the experimental/unstable
  path.
- `refresh rate = 90`, `pixel clock khz = 214160` is the merged 90 Hz mode.
- `drm.debug` must be `0`.
- Charge limit `80`, `otg_switch=N` is the reference state.

System health:

```sh
systemctl --failed
journalctl -b -p warning --no-pager | tail -100
dmesg | grep -iE 'altmode|typec|dp|drm|warn|error' | tail -100
```

For a suspected freeze, capture `journalctl -b -1`, dmesg and, if present,
`/sys/fs/pstore/console-ramoops-0` before rebooting. The known debug-flood
freeze is not a kernel bug; do not re-enable `drm.debug` to "reproduce" it
without a timer that turns it off.

---

## 8. Hardware-specific findings

### External display / 90 Hz

- Stable: 1080p90 6-bit RGB on 1 HBR2 lane; 1080p60 8-bit RGB on 1 lane.
- 2-lane 8-bit trains and selects `bpp=24`, but the second lane drops after
  roughly 6–19 seconds with no alt-mode/HPD event. This is a PHY/lane
  signal-integrity limit, not just the dock's HPD flap.
- The 500 ms alt-mode teardown debounce fixes the mux power-cycle transient
  and extended the 2-lane hold, but did not fix the lane loss. It is preserved
  on `op9-altmode-debounce`; the deployed module is the original.
- Replugging can still warn in `qmp_combo_typec_mux_set` (`DP PHY is still in
  use, delaying switch`). Do not present the debounce as a fix.
- YUV 4:2:2 is verified on the phone side but a DP→HDMI converter may show
  black. It is preserved on `op9-yuv422-wip`; only useful with a native-DP sink
  that accepts 4:2:2.
- The reference dock works only in one USB-C orientation. If there is no
  image, flip the plug before changing the kernel.
- A direct USB-C→DisplayPort cable is the next hardware experiment for more
  lanes. It is not required for the stable 1-lane modes.
- Leave `drm.debug` at `0`. If a user asks for display logs, capture briefly,
  then turn it off.

### Charging

- `qcom_battmgr` implements the Linux 80% limit:
  `/sys/module/qcom_battmgr/parameters/charge_limit_soc`.
- `80` stops at the limit while the charger stays connected, resumes 2% below.
  `0` disables the limit. A write applies in about a second.
- The AP-side policy negotiates fast charging (about 9 V / 2 A input, 3 A
  battery). This is independent of the charge-limit setting.
- Android's own charge limit is a separate Lineage/crDroid feature; do not
  assume Linux settings affect Android.

### OTG

Linux USB OTG 5 V does **not** work yet.

- The port and role switch correctly, and the VBUS regulator reports enabled,
  but there is no 5 V because the **MP2650** boost charger at I²C `0x5c` is not
  programmed.
- Mainline has no MP2650 driver. The vendor `oplus_chg`/`mp2650-charger`
  driver provides the register sequence on Android.
- Do not waste time toggling sysfs or device-tree GPIOs; they are already set.
  This needs a driver.
- Android OTG works and has been verified physically.

### Droidloom (optional Android runtime)

- Droidloom's read-only Android images are **EROFS**. The kernel config must
  keep `CONFIG_EROFS_FS=y` plus `EROFS_FS_XATTR`, `EROFS_FS_POSIX_ACL`,
  `EROFS_FS_SECURITY` and the compression options (`EROFS_FS_ZIP`,
  `EROFS_FS_ZIP_LZMA`, `EROFS_FS_ZIP_DEFLATE`, `EROFS_FS_ZIP_ZSTD`). Binder
  and binderfs are already enabled in this fork.
- Verify with `grep -w erofs /proc/filesystems` and
  `zcat /proc/config.gz | grep EROFS` before debugging Droidloom.
- Do not treat `erofs-utils`/`erofsfuse` as kernel EROFS. Installing them adds
  `/usr/bin/mount.erofs`, so `mount -t erofs` may appear to work via FUSE, but
  the Droidloom cell can hang in `D` state and still fail to execute
  `/system/bin/cmd`. Use a kernel with EROFS built in; reboot clears stuck
  FUSE/D-state leftovers and the Droidloom cell cgroup.

### Known platform traps

- Do not unload `qcom_iris` after a decoder hang or `ath11k_pci` after a failed
  recovery; either can hang shutdown. Reboot instead.
- Do not set `/sys/kernel/reboot/mode` to `warm`; it has hung in firmware.
- The boot GPT has 96 entries; use `op9-slot`, not `sgdisk`.
- Firmware, stock DTBs and sensor calibration are phone-specific and not in
  the repo. Never publish them.

---

## 9. Task playbooks

### "Make 90 Hz 8-bit stable"

1. Read `docs/op9-display.md` first.
2. Confirm the current `dp_debug`: `bpp`, `num_lanes`, refresh.
3. Do not re-enable broad `drm.debug`.
4. Do not deploy the YUV or debounce branches as a shortcut.
5. A 1-lane 8-bit mode is only possible at 60 Hz; 90 Hz 8-bit needs 2 lanes.
6. The 2-lane failure is the second lane, not bandwidth; a direct cable is the
   next experiment.
7. If testing 2-lane, watch `num_lanes` and `bpp` for at least 60 seconds with
   no cable touches and report the exact drop time.

### "Fix Linux OTG"

1. Read `docs/op9-linux-charging.md`.
2. Confirm the role/regulator state; do not toggle them blindly.
3. The missing piece is an MP2650 driver/register sequence. Implement it in
   the kernel with a proper supply driver, not a sysfs hack.
4. Test with a known USB device and measure VBUS; Android OTG is the working
   reference.

### "Add or change the charge limit"

1. Work in `drivers/power/supply/qcom_battmgr.c`.
2. Keep the default at 80% unless the user says otherwise.
3. Keep `0` as "disable".
4. Apply immediately on parameter change; verify stop at the limit and resume
   below it.
5. Update `docs/op9-linux-charging.md` and the README fork additions.

### "Install from scratch"

1. This is destructive. Require backups of `persist`, modem/EFS, boot images
   and any data.
2. Follow `docs/INSTALL.md`; do not improvise partition writes.
3. Confirm the model and firmware level before flashing.
4. Never write `xbl`, `persist`, `modem`, EFS or `param`.
5. Keep a known-good boot image and a way back to Android.

### "Update docs or release notes"

1. Do not add personal paths, IPs, keys, passwords or firmware.
2. Keep the upstream credits; the original project is
   <https://github.com/LuCiLuna/oneplus9pro-arch>.
3. Update the status table only with things actually tested.
4. Mark WIP/HACK behavior clearly.

---

## 10. Patch and commit conventions

- Kernel changes go into `kernel/patches/` as numbered `git format-patch`
  files, in apply order. Keep the series bisectable.
- Match the existing patch style: descriptive subject, body explaining the
  hardware/firmware reason, `Co-Authored-By` when AI-assisted, and
  `WIP`/`HACK` in the subject when it is not upstream-ready.
- Do not reorder or renumber existing patches unless you are intentionally
  rebasing the whole series.
- Userland changes: keep scripts POSIX sh or bash as the surrounding files do;
  no hardcoded personal paths.
- Commit in focused chunks with a clear message. Update README/docs when
  behavior or status changes.
- Do not commit build artifacts, `.ko`, `.o`, firmware, `persist` dumps or
  backups; `.gitignore` covers the common ones.
- License: GPL-2.0-only, matching the kernel. New files must be compatible.

---

## 11. Agent checklist

Before finishing:

- [ ] Read the relevant docs and `git status`.
- [ ] Confirmed the device model, slot and backup situation with the user.
- [ ] Did not run destructive commands without approval.
- [ ] Built the kernel/initramfs or ran the relevant CI path.
- [ ] Tested the affected runtime path and recorded exact commands/results.
- [ ] Left `drm.debug=0` and the stable profile intact.
- [ ] Did not deploy experimental branches by default.
- [ ] Updated README/docs if behavior changed.
- [ ] Committed no secrets, personal data, firmware or binaries.
- [ ] Explained any remaining hardware limit instead of claiming a fix.

If a task cannot be completed safely on the available hardware, stop and say
what is missing (a direct DP cable, an MP2650 driver, a second phone, etc.)
rather than making a speculative change.
