# Arch Linux ARM on the OnePlus 9

## This is a direct fork of [this repo](https://github.com/LuCiLuna/oneplus9pro-arch/)
[![Kernel build](https://github.com/LuCiLuna/oneplus9pro-arch/actions/workflows/kernel.yml/badge.svg)](https://github.com/LuCiLuna/oneplus9pro-arch/actions/workflows/kernel.yml)

Native Arch Linux ARM on the OnePlus 9 (`lemonade`, Snapdragon 888 / SM8350) with a
mainline Linux 7.3 kernel, the Phosh phone interface and no Android underneath.

This runs on a real phone. It isn't a polished distribution yet: releases carry a kernel that
runs on every phone, but there's no installer or prebuilt root filesystem, and installing means
wiping the phone.

## ⚠️ Read this first

- **Installing erases Android and everything on the phone.** Back up your partitions first,
  especially `persist`, `modem` and the EFS partitions. They hold data unique to your phone.
- **You can brick your phone,** and no one here can repair it.
- **Only one phone has been tested:** a T-Mobile **LE2127** (project `2085A`). Other models may
  need different device tree IDs or firmware.
- **The install steps have never been replayed from scratch.** They're written from how this
  phone got here, so expect to troubleshoot.
- **Never write to** `xbl`, `persist`, `modem`, the EFS partitions or `param`.

## Status

| Feature | Status | Notes |
|---|---|---|
| Display | ✅ | 1440x3216 and 1080x2412 at up to 120 Hz. Stock's sunlight boost (600-800 nits) switches on in bright light. A quick setting picks Natural (sRGB) or Vivid colour |
| Touch | ✅ | 10 points. A quick setting raises the report rate from 120 Hz to stock's 360 Hz |
| GPU | ✅ | OpenGL 4.6, ES 3.2, Vulkan 1.3 |
| Wi-Fi | ✅ | Up to 6 GHz, 160 MHz; the phone's own address is read from the modem at boot |
| USB-C | ✅ | Device and host modes, 5 Gbps USB 3 |
| HDMI over USB-C | ✅ | With a USB-C to HDMI adapter. Two USB-C docks gave USB 3 but no display |
| Desktop mode | 🟡 | Plugging in a display offers to open full GNOME on it, with the phone screen as a keyboard and trackpad that vibrate under your fingers. Docks and MST hubs don't work yet |
| Charging | ✅ | USB-C PD, about 25 W, to stock's limits: stops at 100% and reports the battery full until unplugged. Plugging in wakes the phone, and it stays awake while charging so the temperature limits keep running. This fork defaults to an **80% stop** (see Fork additions) |
| Wireless charging | 🟡 | Slow: about 2 W, tested only on a phone's reverse charging. Works the same as USB otherwise; USB takes over if both are attached |
| Charging status | ✅ | The screen lights up with a buzz when charging starts, and the lock screen shows the type and speed. fastfetch shows USB or Wireless Connected |
| Speakers and mics | ✅ | A limiter and high-pass filter guard the speakers; it's not stock's full speaker protection |
| Earpiece | ✅ | The top speaker in stock's receiver mode, chosen as a separate audio profile; loudness not yet checked by ear |
| Sensors | ✅ | Accelerometer, light, proximity, compass, auto-rotate |
| Video decoding | ✅ | H.264 and VP9 in hardware up to 4K60, including Firefox (no AV1 hardware on this chip) |
| Memory and CPU scaling | ✅ | DDR, LLCC and L3 scale with load; the scheduler knows which cores are fast |
| Bluetooth | ✅ | Pairing and music tested with a headset, headset mic untested; Bluetooth LE scanning works; the phone's own address is read from the modem at boot |
| Buttons | ✅ | Power, volume up and volume down |
| Alert slider | ✅ | Top silent, middle vibrate, bottom ring |
| Vibration | ✅ | Works with Phosh feedback, including keyboard buzz |
| Flashlight | ✅ | Quick settings toggle with adjustable brightness |
| NFC | 🟡 | Detects cards; no app included, and tap-to-pay isn't possible |
| Cameras | 🟡 | Main, ultrawide, telephoto and front work with autofocus, using software processing with stock's colour matrices. Mono is raw only. |
| Firefox | ✅ | Phone layout with mobile sites, using `mobile-config-firefox`; smooth after the scheduler fix. YouTube's mobile page clips its left edge unless zoomed to 80% |
| Android apps | ✅ | Waydroid with Android 13 (LineageOS 20): GPU acceleration, internet, sound and Google Play. A **Stop Android** launcher shuts it down |
| App launching | ✅ | No loading splash, since apps here usually open before it would go away |
| Sleep | 🟡 | Sleeps and wakes at about 40–44 mA, measured before the modem was running; the chip doesn't reach its deepest sleep state |
| USB-C analog headset | 🟡 | Routing is set up; untested without an analog adapter |
| Mobile data | ✅ | LTE, IPv4 and IPv6, tested on AT&T |
| Calls | ✅ | VoLTE on AT&T, both directions, with audio through the earpiece; speaker and mute from the call screen. Headsets and Bluetooth aren't routed during calls yet |
| SMS | ✅ | Sending and receiving, over IMS on AT&T |
| MMS | ✅ | Sending and receiving pictures with mmsd-tng and Chatty, on AT&T |
| GPS | ✅ | Apps get it through geoclue; first fix in about a minute outdoors without assistance data, fixes within about 11 m of each other. Turn on Location Services in Settings |
| x86 games | 🟡 | Steam and Half-Life 2's Linux version run through the FEX emulator; Steam's interface is slow to start. Optional, see the [install guide](docs/INSTALL.md) |
| Fingerprint | ❌ | Driven by TrustZone secure apps; the apps load on mainline but enroll hit a boot-time secure-storage wall, see [FINGERPRINT](docs/FINGERPRINT.md) |

More detail is in [docs/STATUS.md](docs/STATUS.md).

## Fork additions

This fork ([`zauceee/oneplus9-arch`](https://github.com/zauceee/oneplus9-arch)) carries the
OnePlus 9 charging work:

- **80% charge limit** on the Linux side, in `qcom_battmgr`:
  `/sys/module/qcom_battmgr/parameters/charge_limit_soc` (default `80`, `0` disables).
  It stops charging while the charger stays connected and resumes 2% below the limit.
- The AP-side OnePlus charging policy now runs, negotiating **9 V / 2 A input** and
  **3 A battery current**; the 80% limit applies on top of that.
- **OTG 5 V is not working on Linux yet.** The port switches to host/source correctly,
  but the MP2650 boost charger needs a mainline driver. See
  [docs/op9-linux-charging.md](docs/op9-linux-charging.md).
- **Display / 90 Hz:** the stable external modes are 1080p90 6-bit RGB (1-lane
  HBR2) and 1080p60 8-bit RGB. A 2-lane link trains and selects 8-bit at
  90 Hz, but the second lane drops after 6–19 s with no alt-mode event — a PHY
  signal-integrity limit, not just the HPD flap. A 500 ms alt-mode debounce
  (`op9-altmode-debounce`) fixes the mux transient but not the lane. The YUV
  4:2:2 WIP is preserved on `op9-yuv422-wip`; the dock's DP→HDMI converter
  rejects 4:2:2. See [docs/op9-display.md](docs/op9-display.md).
- **Droidloom / EROFS:** the kernel config enables EROFS (`EROFS_FS` with
  XATTR, POSIX ACL, security labels and LZMA/deflate/zstd decompression) so
  Droidloom's read-only Android images mount through the kernel. Binder and
  binderfs were already enabled. Userspace `erofs-utils`/`erofsfuse` is not a
  substitute for kernel EROFS; without it Droidloom's `mount -t erofs` fails
  or hangs in the FUSE helper.

## What's here

| Folder | Contents |
|---|---|
| [`kernel/`](kernel) | 148 patches on Linux v7.3, the kernel config and a build script |
| [`initramfs/`](initramfs) | The early boot environment, which provides a USB rescue shell |
| [`rootfs/`](rootfs) | Config and services to copy onto Arch Linux ARM |
| [`userspace/`](userspace) | PKGBUILDs and patches for libcamera, hexagonrpc, iio-sensor-proxy, phoc and wlroots, the modem services and FEX |
| [`firefox/`](firefox) | The FFmpeg patch and shim that give Firefox hardware video decoding, and its settings |
| [`scripts/`](scripts) | Packing a boot image from a release and your phone's `vendor_boot.img`, and USB internet sharing |
| [`tools/`](tools) | Source for helper tools |
| [`docs/`](docs) | [Install guide](docs/INSTALL.md), [status](docs/STATUS.md), [hardware notes](docs/HARDWARE.md), [charging/OTG notes](docs/op9-linux-charging.md) and [display notes](docs/op9-display.md) |

**Firmware isn't included.** It's proprietary, so you copy it from your own phone, and so is the
stock device tree blob the bootloader insists on, which the boot image script takes from your
`vendor_boot.img`. Sensor calibration is specific to each phone, so it comes from your phone too.
The Wi-Fi and Bluetooth addresses are read from the modem at boot.

## Getting started

Follow [docs/INSTALL.md](docs/INSTALL.md). You'll need a Linux PC, an unlocked bootloader and
experience recovering a phone from fastboot, plus an `aarch64-linux-gnu` cross compiler if you
build the kernel yourself rather than taking it from a [release](https://github.com/LuCiLuna/oneplus9pro-arch/releases).

## Contributing

Reports from other models are especially useful. If you try this, please open an issue with your
model number, your firmware version and what happened, working or not.

If you are using an AI coding agent, start with [AGENTS.md](AGENTS.md): it lists the safe workflow,
build and recovery commands, the stable reference profile, and the known hardware limits.

## Patch quality

Many patches are marked `WIP` or `HACK` because they get this phone working but aren't ready for
upstream. Please review them before relying on them or submitting them elsewhere.

Much of this port was developed with Claude Code (Anthropic), and those commits say so in their
`Co-Authored-By` trailers.

## Credits

This builds on other people's work, and their authorship is kept in the patches:

- **LuCiLuna** and the [oneplus9pro-arch repository](https://github.com/LuCiLuna/oneplus9pro-arch),
  the original project this fork is based on
- **Nia Espera** and **Caleb Connolly**, and the
  [sm8350-mainline](https://gitlab.com/sm8350-mainline) project, for the original port
- **David Heidelberg** for the CAMSS C-PHY series
- **Vsevolod Nevorotov** for the Synaptics TouchComm driver
- **Stephan Gerhold**, **Richard Acayan**, **Vincent Knecht**, **Otto Pflüger**, **Bhushan Shah** and
  **Val Packett** for the q6voice call audio series, as carried by
  [sc7280-mainline](https://gitlab.com/sc7280-mainline) for the Fairphone 5
- **postmarketOS** for `81voltd` and `mobile-config-firefox`, and **linux-msm** for `rmtfs`,
  `tqftpserv`, `qrtr` and `hexagonrpc`
- The Linux, Arch Linux ARM, postmarketOS, Phosh, libcamera and linux-msm communities

## License

GPL-2.0-only, to match the kernel (see [LICENSE](LICENSE)). Patches for other projects are
under those projects' licenses.
