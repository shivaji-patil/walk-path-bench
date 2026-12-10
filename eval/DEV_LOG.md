# Dev log (dev walks only: room1, corridor1)

Every variant tried, including the ones that made things worse.

## ORB-SLAM3

Setup: ORB-SLAM3 v1.0 in Docker (`docker/orbslam3.Dockerfile`); viewer off, real-time sleep removed, SLAM source untouched.
Shipped `Examples/*/TUM-VI.yaml`, `TUM_TimeStamps` and `TUM_IMU` files. Each configuration ran 3 times per walk, in parallel on
CPUs 8-11, 12-15 and 16-19, while the COLMAP runs used CPUs 0-3 (corrected: an earlier version of this note said 0-7). Runtime is container wall-clock, including about 9 s of
vocabulary loading (measured on a one-frame walk). Medians over the 3 runs; a missing value (largest map has no
ground-truth overlap) counts as the worst. "Meets" means at least 2 of 3 runs meet all four targets.
Produced by `src/orb_batch.sh`, `src/orb_smooth.py` and `src/orb_aggregate.py`.

Variants: `featN` = `ORBextractor.nFeatures: N` (defaults are 1500 for ORB-M and 1000 for ORB-SI). `sg05` = Savitzky-Golay
smoothing of the raw 20 Hz path (0.5 s window, order 2, within continuous stretches) before resampling to the 4 Hz grid.

| Variant | Walk | Completeness | ATE Sim(3) cm | ATE SE(3) cm | Jitter cm | Runtime x | Runs meeting | Meets | Missed (any run) |
|---|---|---|---|---|---|---|---|---|---|
| ORB-M | corridor1 | 0.533 | 7.6 | – | 1.88 | 0.55 | 0/3 | **no** | ate_m, completeness, jitter_m |
| ORB-M | room1 | 0.963 | 2.4 | – | 1.58 | 0.76 | 0/3 | **no** | jitter_m |
| ORB-M+feat2000 | corridor1 | 0.945 | 9.9 | – | 1.86 | 0.64 | 0/3 | **no** | ate_m, completeness, jitter_m |
| ORB-M+feat2000 | room1 | 0.965 | 18.1 | – | 3.66 | 0.85 | 0/3 | **no** | ate_m, jitter_m |
| ORB-M+sg05 | corridor1 | 0.533 | 7.3 | – | 1.49 | 0.55 | 0/3 | **no** | ate_m, completeness, jitter_m |
| ORB-M+sg05 | room1 | 0.963 | 1.9 | – | 1.17 | 0.76 | 1/3 | **no** | jitter_m |
| ORB-SI | corridor1 | 0.989 | 0.7 | 1.1 | 0.46 | 1.06 | 0/3 | **no** | rt_factor |
| ORB-SI | room1 | 0.977 | 0.7 | 1.0 | 0.44 | 1.13 | 0/3 | **no** | rt_factor |
| ORB-SI+feat500 | corridor1 | 0.989 | 22.9 | 22.9 | 1.51 | 0.68 | 0/3 | **no** | ate_m, jitter_m |
| ORB-SI+feat500 | room1 | 0.959 | 0.8 | 1.2 | 0.52 | 0.79 | 3/3 | yes | – |
| ORB-SI+feat750 | corridor1 | 0.989 | 5.3 | 5.3 | 0.65 | 0.87 | 3/3 | yes | – |
| ORB-SI+feat750 | room1 | 0.959 | 0.7 | 1.0 | 0.46 | 0.99 | 3/3 | yes | – |
| ORB-SI+feat750+sg05 | corridor1 | 0.989 | 5.3 | 5.3 | 0.66 | 0.87 | 3/3 | yes | – |
| ORB-SI+feat750+sg05 | room1 | 0.959 | 0.7 | 1.0 | 0.40 | 0.99 | 3/3 | yes | – |
| ORB-SI+sg05 | corridor1 | 0.989 | 0.6 | 1.1 | 0.40 | 1.06 | 0/3 | **no** | rt_factor |
| ORB-SI+sg05 | room1 | 0.977 | 0.7 | 1.0 | 0.38 | 1.13 | 0/3 | **no** | rt_factor |

What the numbers say:

* **ORB-SI is accurate but too slow at its defaults.** Path error is 0.7 cm, even after the 5-minute corridor loop, but it
  runs at 1.06-1.13x real time on 4 CPUs. Fewer features trade drift for speed: 1000 features give 0.7 cm and 1.06-1.13x;
  750 give 5.3 cm and 0.87-0.99x; 500 give 22.9 cm and 0.68-0.79x. Only 750 meets all four targets on both
  dev walks, and its room1 runtime (0.97-1.00x across the 3 runs) leaves no margin.
* **ORB-M fails on both walks, and the tried variants do not fix it.** On room1 the jitter target fails because of one
  transient in the first 2-3 s after the monocular map starts (grid samples 24-33). Elsewhere the median high-pass
  error is 0.35 cm. A single ORB-M run alone on an idle machine (smoke test, not counted) had 0.42 cm jitter and 0.6 cm
  ATE, so the transient is a matter of chance and may get worse when the machine is shared. On corridor1 the map splits
  into 2-4 maps, and the largest covers only 53 % of the walk. 2000 features made it less stable (room1 ATE 3.2-23 cm). The
  smoother cut room1 jitter from 1.58 to 1.17 cm but did not reach 1.0 cm.
* **Smoothing is almost free** (under 0.1 s per walk) and slightly lowers jitter everywhere, but it changes no verdict.

Recommended freeze: **ORB-SI = `feat750`** (the only setting that meets targets on both walks; its runtime margin is thin).
**ORB-M = defaults** (no variant met targets; `sg05` is a small improvement but is left out to keep the baseline plain).

## COLMAP

Setup: `src/run_colmap.py`, pycolmap 4.2.1, CPU only, 4 threads, process pinned to the CPUs listed. Input is the
4 Hz grid of cam0 (every 5th frame: 565 frames for room1, 1198 for corridor1). The 16-bit PNGs hold 12-bit data
shifted left by 4 (values are multiples of 16, up to 65520), so frames are converted to 8 bits by keeping the top
byte (`>> 8`, linear, full range). Camera: `OPENCV_FISHEYE` from `dso/camchain.yaml` cam0 (fx, fy, cx, cy,
equidistant k1..k4), one shared camera, intrinsics held fixed (checked: unchanged after mapping). Matching:
sequential, overlap 10, no loop detection, seed 0. Feature extraction and matching are shared by COLMAP-I and
COLMAP-G, and their time is charged to both. Scored with `src/score.py`.

Variants:
* `base`: as above, SIFT `max_num_features` 8192.
* `quad`: adds COLMAP's `quadratic_overlap` pairs (longer baselines, some long-range links).
* `fast`: `max_num_features` 4096 and incremental global-BA ratios 1.1 → 1.4. **The feature cap never binds:** SIFT
  finds 583 keypoints per frame on average (max 1244) on the dark frames, so `fast` changes only the incremental
  mapper's global-BA interval. COLMAP-G does not use that setting.
* `clahe`: CLAHE (clip 3.0, 8x8 tiles) on the 8-bit frames. It raises keypoints to 1422 per frame on average and
  verified matches per consecutive pair from 145 to 208.
* `clahe_fast`: `clahe` plus `fast`'s settings.

Loop detection was not tried: it needs a vocabulary-tree file that pycolmap does not ship.

| Variant | Walk | Completeness | ATE Sim(3) cm | Jitter cm | Runtime x (old layout) | Map s | CPUs | Meets | Missed |
|---|---|---|---|---|---|---|---|---|---|
| COLMAP-I base | room1 | 0.989 | 3.1 | 0.47 | 1.92 | 210 | 0,1,2,3 | **no** | rt_factor |
| COLMAP-I base | corridor1 | 0.149 | – | – | 1.00 | 119 | 0,1,2,3 | **no** | completeness, ate_m, jitter_m, rt_factor |
| COLMAP-I quad | room1 | 0.989 | 0.5 | 0.29 | 8.59 | 1156 | 0,1,2,3 | **no** | rt_factor |
| COLMAP-I quad | corridor1 | 0.183 | – | – | 0.86 | 118 | 0,1,2,3 | **no** | completeness, ate_m, jitter_m |
| COLMAP-I fast | room1 | 0.989 | 3.1 | 0.47 | 1.96 | 195 | 0,1,2,3 | **no** | rt_factor |
| COLMAP-I clahe | room1 | 1.000 | 3.0 | 0.35 | 3.82 | 420 | 0,1,2,3 | **no** | rt_factor |
| COLMAP-I clahe | corridor1 | 0.357 | – | – | 1.85 | 330 | 8,9,10,11 | **no** | completeness, ate_m, jitter_m, rt_factor |
| COLMAP-I clahe_fast | room1 | 1.000 | 2.9 | 0.35 | 2.51 | 220 | 12,13,14,15 | **no** | rt_factor |
| COLMAP-I clahe_fast | corridor1 | 0.357 | – | – | 1.40 | 198 | 16,17,18,19 | **no** | completeness, ate_m, jitter_m, rt_factor |
| COLMAP-G base | room1 | 1.000 | 78.4 | 13.51 | 1.38 | 134 | 0,1,2,3 | **no** | ate_m, jitter_m, rt_factor |
| COLMAP-G base | corridor1 | 0.737 | 0.5 | 0.25 | 1.17 | 170 | 0,1,2,3 | **no** | completeness, rt_factor |
| COLMAP-G quad | room1 | 1.000 | 2.8 | 2.45 | 1.49 | 154 | 0,1,2,3 | **no** | jitter_m, rt_factor |
| COLMAP-G quad | corridor1 | 0.996 | 57.0 | 14.69 | 1.07 | 181 | 0,1,2,3 | **no** | ate_m, jitter_m, rt_factor |
| COLMAP-G fast | room1 | 1.000 | 71.9 | 10.87 | 1.51 | 132 | 0,1,2,3 | **no** | ate_m, jitter_m, rt_factor |
| COLMAP-G clahe | room1 | 1.000 | 5.5 | 0.82 | 2.17 | 188 | 0,1,2,3 | **no** | rt_factor |
| COLMAP-G clahe | corridor1 | 0.705 | 0.5 | 0.27 | 1.50 | 226 | 8,9,10,11 | **no** | completeness, rt_factor |
| COLMAP-G clahe_fast | room1 | 1.000 | 5.4 | 0.82 | 2.33 | 193 | 12,13,14,15 | **no** | rt_factor |
| COLMAP-G clahe_fast | corridor1 | 0.738 | 0.5 | 0.27 | 1.62 | 265 | 16,17,18,19 | **no** | completeness, rt_factor |

**Runtimes in this table are not valid for verdicts.** They were measured under the old CPU layout (4 consecutive
logical CPUs, sharing physical cores with other jobs; see CRITERIA Amendment 2), and some runs overlapped other
pipelines: a DPVO smoke test on CPUs 0-1 during `fast` and `clahe` on room1, and 3 parallel COLMAP jobs during the
corridor1 runs. The same feature extraction timed 38 s (`base`) and 55 s (`fast`) on room1. `clahe` on room1 is the
most affected run. Accuracy columns are valid.

**Corridor ATE caveat.** For COLMAP-G `base`, `clahe` and `clahe_fast` on corridor1, the largest model covers grid
frames 0-883 (`clahe`: 0-844) and misses the end ground-truth segment (frames 1098-1197). Their 0.5 cm ATE is the
start segment only and says nothing about drift around the loop. They fail on completeness anyway.

### Findings

1. **COLMAP-G on room1, `base`: rotation averaging failed.** All 565 frames register with 0.26 px reprojection
   error, but after a best-fit global rotation the camera orientations are off by 15° (median; 90th percentile
   22°). COLMAP-I is at 0.47° on the same matches. Global positioning then packs the cameras into clumps: the median
   step between grid frames is 0.076 model units, 7% of COLMAP-I's, with jumps of up to 2.4. Sequential-only pairs at
   4 Hz give mostly short baselines. CLAHE fixes it: more and better-spread matches per pair, 5.5 cm ATE and 0.82 cm
   jitter, so every path target is met on room1. `quad` also fixes the room1 path (2.8 cm), but its jitter is 2.45 cm.
2. **Corridor1 breaks at grid frames 883-887 (about 221 s in, roughly 1.25 s of walk).** Those frames have 28-46
   SIFT keypoints against a corridor median of 384, and no verified match to the next frame. A blank or dark view,
   with no IMU to carry through it. COLMAP-G stops there in every variant except `quad`. COLMAP-I splits into 8-17
   models; its largest covers 15-36% of the walk and never includes a ground-truth segment.
3. **`quad` bridges the gap on corridor1 but the path is wrong.** COLMAP-G keeps 99.6% of the walk in one model, with
   57 cm ATE and 14.7 cm jitter. The long-range pairs connect the model, but the geometry across the gap is wrong.
4. **COLMAP-I `quad` on room1 is the most accurate result here, 0.5 cm ATE, but its mapping took 1156 s (8.6x).**
   Not shippable.
5. **The incremental mapper's global-BA ratio 1.4 roughly halves COLMAP-I mapping time with CLAHE** (420 → 220 s on
   room1, 330 → 198 s on corridor1) at the same accuracy (3.0 → 2.9 cm). Contention adds noise, but a halving is
   larger than the ±40% noise seen elsewhere. Without CLAHE it barely matters (210 → 195 s).
6. **COLMAP-G is not deterministic despite `random_seed = 0`.** `base` and `fast` run identical COLMAP-G
   configurations (`fast` only touches the incremental mapper) and gave 78.4 vs 71.9 cm on room1. `clahe` and
   `clahe_fast` gave 0.705 vs 0.738 completeness on corridor1. The likely cause is multi-threaded order. COLMAP-I
   gave identical accuracy for `base` and `fast` on room1.
7. **No COLMAP configuration meets every target on either dev walk.** Runtime fails everywhere except two
   corridor1 runs, and those fail on path. The best clean case is COLMAP-G `clahe_fast` on room1: path, completeness
   and jitter met, runtime 2.3x under the old layout.

### Recommended freeze

* **COLMAP-I: `clahe_fast`.** Best completeness on both dev walks (1.000 room1, 0.357 corridor1), same accuracy as
  `clahe` at about half the mapping time.
* **COLMAP-G: `clahe_fast`.** For COLMAP-G it is the same configuration as `clahe`. Freezing the same variant for
  both lets one run produce both pipelines, with features and matches charged to each. `quad` was rejected: it
  fails jitter on room1, and on corridor1 it gives a complete but wrong path.
* Expectation, not yet measured: both will still fail runtime on the clean layout (room1 needs about 130 s of
  extraction and matching plus about 200 s of mapping, against a 141 s walk), and both will fail corridors on
  completeness.

## DPVO

DPVO at commit 0ac95b6 with the released weights `dpvo.pth` (sha256 30d02dc2…c0ff12) and no
retraining. The input is cam0 at 20 Hz, cut to 8 bits and remapped with `cv2.fisheye` to a
512x512 pinhole view with a 90° field of view (f = 256 px, centred). Every row has 3 repeats,
with the median shown. Two repeats run at a time, one per GPU (GTX 1080 Ti). Runtime counts the
whole process: Python start-up, CUDA initialisation, model loading, every frame and the final
optimisation. Cost uses the g4dn.xlarge price (Amendment 1) and is an estimate.

| Variant | Walk | Completeness | ATE (cm) | SE(3) ATE (cm) | Jitter (cm) | Runtime (x walk) | USD / walk-h (g4dn, est.) | Runs meeting all | CPUs |
|---|---|---|---|---|---|---|---|---|---|
| dpvo-base | room1 | 1.00 | 23.7 | 68.3 | 3.09 | 3.22 | 1.88 | 0/3 | ['4,5', '6,7'] |
| dpvo-base | corridor1 | 1.00 | 66.5 | 311.7 | 13.20 | 2.95 | 1.72 | 0/3 | ['4,5', '6,7'] |
| dpvo-s2 | room1 | 1.00 | 21.8 | 46.6 | 2.92 | 1.46 | 0.85 | 0/3 | ['4,5,14,15', '6,7,16,17'] |
| dpvo-s2 | corridor1 | 1.00 | 66.7 | 502.2 | 13.23 | 1.49 | 0.87 | 0/3 | ['4,5,14,15', '6,7,16,17'] |
| dpvo-s2-clahe | room1 | 1.00 | 20.8 | 25.1 | 2.79 | 1.46 | 0.85 | 0/3 | ['4,5,14,15', '6,7,16,17'] |
| dpvo-s2-clahe | corridor1 | 1.00 | 66.5 | 330.9 | 13.17 | 1.49 | 0.87 | 0/3 | ['4,5,14,15', '6,7,16,17'] |
| dpvo-s2-lc | room1 | 1.00 | 0.5 | 40.8 | 0.35 | 5.15 | 3.01 | 0/3 | ['4,5,14,15', '6,7,16,17'] |
| dpvo-s2-lc | corridor1 | 1.00 | 66.6 | 2198.5 | 13.25 | 4.01 | 2.34 | 0/3 | ['4,5,14,15', '6,7,16,17'] |

Notes:

* **dpvo-base** ran on 2 hyperthreads (4,5 or 6,7), whose sibling threads other jobs may have
  been using. All later rows ran on whole cores (Amendment 2). Its runtime is not comparable
  with the later rows.
* **SE(3) ATE** is shown for completeness only. DPVO is monocular and has no metric scale, so
  the Sim(3) column is the one scored.
* **Stride 2** (dpvo-s2) feeds every 2nd frame. Grid frames that are not fed get positions
  interpolated in time. This halved the runtime (3.2x to 1.5x) with no loss of accuracy. Even
  so, no stride-2 run meets the runtime target.
* **CLAHE** (dpvo-s2-clahe) uses the same settings as ORB-SLAM3's TUM-VI driver (clip 3.0,
  8x8 tiles). The change from dpvo-s2 is within run-to-run spread, so CLAHE is not a measured
  improvement.
* **Loop closure** (dpvo-s2-lc, DPV-SLAM proximity loop closure, `LOOP_CLOSURE True`)
  takes room1 from about 21 cm to **0.5 cm** ATE and from 2.9 cm to **0.35 cm** jitter. The
  scale is also consistent across repeats (1.65 every time). It meets the accuracy and jitter
  targets on room1, but its runtime rises to 5.2x, so it fails the runtime target.
* **corridor1 fails with every setting, at about 66 cm.** This is monocular scale drift.
  Aligned on the start segment alone, dpvo-s2 rep1 has 0.6 cm ATE at scale 2.4. By the end
  segments the estimate has shrunk 7 to 16 times (segment scales 17 and 40). One Sim(3) cannot
  fit both ends, so it shrinks the whole path towards a point, giving scales of 0.00 to 0.10 across the corridor runs and
  jitter that is mostly the true motion. Proximity loop closure does not trigger, because after
  that much drift the return to the start room is not near the start in the estimated map.
  DPV-SLAM's image-retrieval ("classic") loop closure might catch it, but it needs DBoW2 and
  DPRetrieval built, and it was not tried.

No DPVO configuration met all targets on either dev walk.
