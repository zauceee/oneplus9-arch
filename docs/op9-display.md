# OnePlus 9 Linux display notes

Date: 2026-12-04
Kernel: 7.3.0-op9+ (sm8250-mainline fork)

## Branches

- `op9-wip-422` — default RGB path. The YUV 4:2:2 WIP is reverted here in
  commit `a5905d51d`; the installed `msm.ko` matches this code.
- `op9-yuv422-wip` — preserved YUV 4:2:2 work (`8e23a7a98`) for a future
  native-DP test.
- `op9-altmode-debounce` — preserved 500 ms alt-mode teardown debounce
  (`ce1734013`); fixes the mux power-cycle transient but not the lane loss.

## Current stable modes

| Mode | Lanes | bpp | Notes |
|---|---|---|---|
| 1080p90 RGB | 1 lane HBR2 | 18 (6-bit) | Stable, ~89% of 4.32 Gbps |
| 1080p60 RGB | 1 lane HBR2 | 24 (8-bit) | Stable, ~82% bandwidth |

The 90 Hz mode is the merged AOC EDID at 214.16 MHz (CVT-RB).

## 2-lane 8-bit — the second lane is marginal

The dock advertises `max_lanes=4`, and the phone does train **2 lanes** in the
working orientation:

```
lane_count=2, rate=540000
updated bpp = 24           (8-bit)
stream DP_CONFIGURATION_CTRL=0x4157
link training #1/#2 on 2 lanes: successful
pixel_rate=107080 (90 Hz, wide bus)
```

2-lane HBR2 is ~8.64 Gbps, so 1080p90 8-bit RGB (5.14 Gbps) fits easily.
But the link is not stable: in repeated tests it held 2 lanes for 6–19 s and
then dropped to 1 lane with **no alt-mode or HPD event**. `dp_debug` briefly
still reported `bpp=24` on one lane before falling back to `bpp=18` / 6-bit.
That is a PHY/signal-integrity limit on the second lane, not the earlier
HPD/alt-mode flap.

## Alt-mode teardown debounce — preserved, not deployed

The first blocker was a short USB↔DP / HPD-low transient from the dock that
power-cycled the QMP combo PHY and tore down the 2-lane link. A 500 ms
teardown debounce in `pmic_glink_altmode.c` (hold a USB-only/HPD-low
transition for 500 ms, PAN ACK immediate) removed the mux power-cycle and
extended the 2-lane hold from ~4 s to ~19 s.

It did not fix the lane loss, and the replug path can still WARN in
`qmp_combo_typec_mux_set` (`DP PHY is still in use, delaying switch`). The
patch is preserved on branch `op9-altmode-debounce` (`ce1734013`); the
default tree and the installed module are the original driver.

## Next steps for 8-bit at 90 Hz

1. A direct USB-C→DisplayPort cable to the monitor's DP input. The dock uses
   2 DP lanes + USB3 (Pin D); a direct cable may expose more lanes and removes
   the dock's DP→HDMI converter.
2. 8-bit at 60 Hz is stable today on 1 lane; use that when colour depth
   matters more than refresh rate.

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
