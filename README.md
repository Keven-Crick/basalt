Raw logs for basalt pull requests #3093, #3095, #3097 and #3138.

Paths are shortened, GPU UUIDs removed and build names replaced (`baseline`, `main`, `candidate`, `combined`); nothing else is edited. `meta.json`, or the head of each `slots` JSON, holds the
revision, the full command, the power limits and the machine's load. File names carry the run order.

- `3138/abba-above`, `abba-below`: the final runs, main-card reserve 1,536 and 2,304 MiB.
- `3138/kld-fixed`, `tokens-and-dispatch`: `--diag-gpu-check` and greedy IDs with the stride fix. `1gpummq` is one card reading
  its NVFP4 prompt rows through MMQ.
- `3138/*before-fix*`: runs made before the stride fix, with two placements that were not taken.
- `3138/logging.patch`, `baseline.patch`: applied in this order on `e2851dca6` to get the measured builds.
