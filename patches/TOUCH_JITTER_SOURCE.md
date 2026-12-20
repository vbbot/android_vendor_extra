# Touch jitter fix

Issue: https://github.com/LineageOS/issues/issues/1215

The Q25 stock 0120 firmware smooths stationary-finger coordinate noise with a
fixed-point One Euro filter in the Synaptics DSX touchscreen driver:

- `drivers/input/touchscreen/mtk_touchscreen_hodafonehw/synaptics_dsx/synaptics_dsx_core.c`
- `.../synaptics_dsx_core.h`

Originally this repository carried the filter as a local patch and pinned the
kernel to `6337c9c5` so the patch would apply. LineageOS has since restored the
filter upstream:

- `LineageOS/android_kernel_xelex_mt6789` commit
  `f8573ccc77d5b56749b08f8c8c16811d5e6cdfe8`
  ("input: mtk_touchscreen_hodafonehw: Restore One Euro touch filter")

The upstream commit restores the filter on top of the P26 import with the same
module parameters and defaults, and also resets the filter state of stale slots
released by the F12 handler.

Therefore the local patch (`patches/kernel_xelex_mt6789/0001`) and the kernel
pin (`manifest/local_manifests/zz-q25-kernel.xml`) were removed; `repo sync`
now takes the Lineage kernel branch head (`01e6fe60` at the time of writing),
which contains the filter.

Acceptance: press and hold on a scrollable screen; the content must stay still.
Test slow drag, fast flick, multi-touch, and a normal tap. Verify the driver
exposes `one_euro_min_cutoff`, `one_euro_beta`, `one_euro_d_cutoff` and
`one_euro_deadzone` module parameters.
