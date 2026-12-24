Raw logs for basalt pull requests #3093, #3095, #3097 and #3138.

Paths are shortened, GPU UUIDs removed and build names replaced (`baseline`, `main`, `candidate`, `combined`); nothing else is edited. `meta.json`, or the head of each `slots` JSON, holds the
revision, the full command, the power limits and the machine's load. File names carry the run order.

- `3138/abba-above`, `abba-below`: the final runs, main-card reserve 1,536 and 2,304 MiB.
- `3138/kld-fixed`, `tokens-and-dispatch`: `--diag-gpu-check` and greedy IDs with the stride fix. `1gpummq` is one card reading
  its NVFP4 prompt rows through MMQ.
- `3138/*before-fix*`: runs made before the stride fix, with two placements that were not taken.
- `3138/logging.patch`, `baseline.patch`: applied in this order on `e2851dca6` to get the measured builds.

- `check_spills.py` note: on `-DPEER_AMPERE=ON` builds (`3093/checks-pr1.txt`, `3095/checks-pr3.txt`, `3138/checks-pr7.txt`), `cuobjdump` output was filtered to strip `sm_80`, `sm_86`, and `sm_89` sections so only `sm_120` (recorded in `tools/spill_baseline.txt`) was checked; the unfiltered run for #3138 is kept in `3138/ink-spills-pr.txt` (411 frames).
