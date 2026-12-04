# OnePlus 9 Linux display notes

Date: 2026-12-04
Kernel: 7.3.0-op9+ (sm8250-mainline fork)

## Branches

- `op9-wip-422` — default RGB path. The YUV 4:2:2 WIP is reverted here in
  commit `a5905d51d`; the installed `msm.ko` matches this code.
- `op9-yuv422-wip` — preserved YUV 4:2:2 work (`8e23a7a98`) for a future
  native-DP test.

## Current stable modes

| Mode | Lanes | bpp | Notes |
|---|---|---|---|
| 1080p90 RGB | 1 lane HBR2 | 18 (6-bit) | Stable, ~89% of 4.32 Gbps |
| 1080p60 RGB | 1 lane HBR2 | 24 (8-bit) | Stable, ~82% bandwidth |

The 90 Hz mode is the merged AOC EDID at 214.16 MHz (CVT-RB).

## 2-lane 8-bit — works, but the HPD flap kills it

The dock advertises `max_lanes=4`, and the phone trained **2 lanes** in the
working orientation:

```
lane_count=2, rate=540000
updated bpp = 24           (8-bit)
stream DP_CONFIGURATION_CTRL=0x4157
link training #1/#2 on 2 lanes: successful
pixel_rate=107080 (90 Hz, wide bus)
```

2-lane HBR2 is ~8.64 Gbps, so 1080p90 8-bit RGB (5.14 Gbps) fits easily.
About 7 s later an **HPD unplug/replug** occurred; the re-probe reported
`lane_count=1`, and the link fell back to bpp=18 / 6-bit. That USB-C
HPD/alt-mode flap is the blocker, not bandwidth.

Next steps for this path:

1. Stabilise/avoid the alt-mode flap (project notes candidates: remove
   `orientation-switch`, drop `pd_ignore_unused`, guard
   `qmp_combo_typec_mux_set`), then the stock RGB module should keep
   2 lanes and select 24 bpp automatically.
2. Try a direct USB-C→DisplayPort cable to the monitor's DP input.
   The dock uses 2 DP lanes + USB3 (Pin D); a direct cable may expose
   more lanes and removes the dock's DP→HDMI converter.

## YUV 4:2:2 — verified on the phone, rejected by the dock

The phone side was fully verified:

- DPU CDM: `RGB->YUV BT.601` + horizontal 2:1, output `YUYV`, 8-bit.
- DP: 16 bpp YCbCr 4:2:2, MISC0 colorimetry `01`, 8-bit, 1-lane HBR2.
- Both no-VSC and with-VSC SDP variants were tried.

The AOC behind the dock's **DP→HDMI converter** shows black at 90 Hz/4:2:2;
1080p60 RGB works. The converter/sink appears not to pass 4:2:2. The work is
kept on `op9-yuv422-wip` but is only useful with a native DP path that
accepts 4:2:2.

## Debugging warning

Do **not** leave `drm.debug=0x102` enabled. The DRIVER category logs the
internal DSI host IRQ at ~120 Hz (~1 MB of log in minutes), which wedged
quickshell in `D` state and froze the UI. Enable it only for short captures,
then `echo 0 > /sys/module/drm/parameters/debug`.
