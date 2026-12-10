# Walk Path Bench

Can an off-the-shelf SLAM pipeline turn a handheld fisheye walk into a camera path that is
accurate, smooth, fast and cheap enough for a product? This repo measures that for five
pipelines on the TUM VI walks. Each walk gets one table row: path error, jitter, runtime and
the hosting cost to process an hour of walking.

The rules, targets and dev/test split are in [eval/CRITERIA.md](eval/CRITERIA.md). They were
committed (`baebbbd`) before any pipeline ran. The two amendments were committed before any
test run. Each pipeline's configuration was tuned on two dev walks only, then frozen in
[eval/FROZEN.md](eval/FROZEN.md) (`265947b`). Only after that did the code let the test walks run.

## Targets (per walk)

| Metric | Target |
|---|---|
| Completeness: share of 4 Hz frames with a pose in the largest map | ≥ 95 % |
| Path error: ATE RMSE after Sim(3) alignment to motion capture | ≤ 10 cm |
| Jitter: RMS of the error minus its 1 s moving average | ≤ 1.0 cm |
| Runtime: processing time ÷ walk duration, on 2 physical cores (4 vCPU) | ≤ 1.0× |

Hosting cost = runtime × AWS on-demand price. CPU pipelines use c7i.xlarge (US$0.1953/h). DPVO
uses g4dn.xlarge (US$0.584/h); it was timed on a GTX 1080 Ti, not the T4 that instance has, so
its cost is an estimate.

## Results on the 9 test walks

| Pipeline | Meets targets on | Median path error (cm) | Median jitter (cm) | Median runtime (x walk) | Median US$ / walk-hour |
|---|---|---|---|---|---|
| ORB-SI (feat750) | 8 of 9 walks | 1.0 | 0.41 | 0.81 | 0.157 |
| ORB-M | 2 of 9 walks | 5.9 | 1.64 | 0.59 | 0.116 |
| COLMAP-I (clahe_fast) | 0 of 9 walks | 3.1 | 0.26 | 1.40 | 0.273 |
| COLMAP-G (clahe_fast) | 0 of 9 walks | 69.9 | 6.10 | 1.95 | 0.380 |
| DPVO (s2-lc) | 0 of 9 walks | 0.6 | 0.36 | 3.99 | 2.329 |

DPVO's cost is an estimate (see above). Rows are medians over walks; per-walk rows are medians of 3 runs, except COLMAP (one seeded run).

Full per-walk table and figures: [results/test/REPORT.md](results/test/REPORT.md). Dev walks:
[results/dev/REPORT.md](results/dev/REPORT.md).

## What I found

1. **Stereo-inertial ORB-SLAM3 is the only pipeline that meets the targets.** ORB-SI met all four
   targets on 8 of 9 test walks: every room and 3 of 4 corridors. Median path error was 1.0 cm,
   jitter 0.41 cm, runtime 0.81×, about US$0.16 per hour of walking. The miss was corridor4
   (median 14.7 cm after Sim(3) alignment; 1 of 3 runs met). This run does not separate what the
   IMU contributes from what the second camera and the feature setting contribute.
2. **Corridors defeat the camera-only pipelines.** On every test corridor, ORB-M, COLMAP-I,
   COLMAP-G and DPVO miss the targets. COLMAP-I's largest map covers only 17–40 % of a corridor
   walk. COLMAP-G and DPVO keep one map, but Sim(3) alignment has to shrink their paths to
   0.7–27 % of their size to fit both ends of the walk, so their 68–81 cm path errors are close
   to the 76–91 cm a path collapsed to a single point would score. Those paths are unusable,
   not "70 cm off". On dev corridor1, five consecutive low-texture frames (about one second,
   28–46 SIFT keypoints against a median of 384 on the raw images) coincide with a break in
   COLMAP's baseline map, while ORB-SI keeps tracking through them. With CLAHE contrast
   equalisation those frames have 108–218 keypoints, so texture alone does not explain every
   failure; I have not isolated the cause on the test corridors.
3. **Monocular ORB-SLAM3 is the cheapest, but it fails more often than it passes.** ORB-M
   runs at 0.59× (about US$0.12/walk-hour) and met targets on 2 of 5 rooms and 0 of 4
   corridors. Its median jitter misses the target on room3, room5 and room6 (1.5–4.7 cm), and
   single runs reach 27 cm of path error.
4. **Offline SfM is less accurate than ORB-SI here, and 1.7–2.4× slower.** COLMAP incremental
   (COLMAP-I) reached 3.0–4.4 cm on room4–room6, worse than ORB-SI on every room, at
   1.1–3.4× real time; it missed the runtime target on every walk, as did COLMAP global. The
   global mapper (COLMAP-G) was unstable: 6.4 cm on dev room1, but 24 cm on room2 and 95 cm on
   room3. On dev room1 the same kind of failure came from rotation averaging, which CLAHE
   fixed there; I have not diagnosed room2 and room3.
5. **The learned pipeline is the most accurate in rooms, and the slowest and most expensive.**
   DPVO (released weights, with the DPV-SLAM loop closure enabled) had 0.5–0.6 cm path error and
   0.2–0.4 cm jitter on all five test rooms, better than ORB-SI. It took 1.7–4.6× real time on a
   GTX 1080 Ti, about US$1.0–2.7 per walk-hour on a GPU instance, roughly 15× ORB-SI's median
   cost. In corridors its path collapses as described above; on dev corridor1 its scale shrank
   along the walk. It met targets on 0 of 9 walks.

## Predictions, checked

The predictions were written in CRITERIA.md before any run.

| Prediction | Outcome |
|---|---|
| ORB-SI meets targets on most rooms and is best on corridors | **Right**: 5 of 5 rooms; 3 of 4 corridors, the best of the five |
| ORB-M loses track or scale in corridors more often than ORB-SI | **Right**: 0 of 4 corridors met, against 3 of 4 |
| COLMAP-I is the most accurate on rooms but misses runtime | **Half right**: it misses runtime everywhere, but ORB-SI was more accurate on every room, and COLMAP-I mapped only 23 % of room3 |
| COLMAP-G is faster than COLMAP-I and slightly less accurate | **Wrong**: its median runtime is higher (1.95× vs 1.40×), and it is far less accurate (median 70 cm vs 3 cm) |

## How it was run

* **Data.** TUM VI 512×512 EuRoC export, cam0 (and cam1 + IMU for ORB-SI). Equidistant fisheye
  calibration from the dataset. Ground truth is the motion-capture pose, moved to cam0 with
  the dataset's extrinsics. Corridor walks have motion capture only at the start and end, so
  their path error measures loop drift. The report marks rows whose map touches only one end
  (†/‡).
* **Split.** Dev: room1 and corridor1. Test: room2–6 and corridor2–5.
* **Pipelines.** ORB-SLAM3 v1.0, monocular (ORB-M) and stereo-inertial (ORB-SI), in Docker with
  the viewer off and the real-time sleep removed; the SLAM code is untouched. COLMAP
  incremental and global mapping (pycolmap 4.2.1), with OPENCV_FISHEYE intrinsics fixed; the
  two share one feature-extraction run. DPVO (Teed et al., 2023) with the released weights, on
  a 90° pinhole undistortion of cam0.
* **Repeats.** Non-deterministic pipelines (ORB-SLAM3, DPVO) ran 3 times per walk. Each row
  reports the median, and a walk meets targets if at least 2 of 3 runs do. COLMAP ran once
  with a fixed seed.
* **Timing.** Each timed job was pinned to 2 whole physical cores of an i9-7900X (Amendment 2):
  at most 5 jobs at once, DPVO with one GPU each. The jobs still shared L3 cache, memory
  bandwidth and turbo headroom, so runtimes are approximate; I did not measure their spread.
  Verdicts near the 1.0× line should be read with that in mind (ORB-SI's walk medians are
  0.74–0.85×). COLMAP times its stages, ORB-SLAM3 its container, DPVO its worker process.
* **Frozen configurations.** ORB-M `base`; ORB-SI `feat750` (750 ORB features instead of 1000,
  which brought it under 1.0×); COLMAP `clahe_fast` (contrast-equalised input, sequential
  matching with overlap 10, bundle-adjustment growth 1.4); DPVO `s2-lc` (every second frame,
  loop closure on). [eval/DEV_LOG.md](eval/DEV_LOG.md) records every dev configuration tried.

## Amendments

1. **DPVO added** (`1bdd5b8`). The GPUs were idle, so a learned pipeline was added under the
   same rules, before any test run.
2. **Whole-core CPU sets** (`f1c2d1b`). On dev, two jobs shared each physical core's
   hyperthreads. The same COLMAP feature extraction took 38 s in one run and 55 s in another, and
   ORB-M's jitter was 0.42 cm on an idle machine against 1.4–1.7 cm under load. The four CPU
   configurations were re-timed on dev under the new layout before the test run; DPVO's dev runs
   already used it.

## Limits

* One dataset, one camera rig, 11 walks (1.5–6 minutes each). The test set has 9 walks, so "8 of 9" is a small sample.
* All walks are in one building, recorded with a research rig, not a 360° camera on a site.
* Costs are compute-only on-demand list prices (third-party listings, 2026-12-09). They leave
  out storage, transfer, spot or reserved discounts, and the price of a GPU instance tuned for
  DPVO.
* Only light tuning: a handful of configurations per pipeline, on two walks. This is
  configuration and evaluation of existing implementations, not algorithm changes.
* Path error is Sim(3)-aligned ATE as pre-registered. It has a ceiling (see finding 2), and on
  corridors it measures drift only through the start and return segments.
* The code refuses to run a test walk until FROZEN.md is committed and unchanged. It does not
  check that the configuration and repeat count match FROZEN.md; the archived runs do.

## Errata (2026-12-10, after the test run)

An independent review of this repository found these errors in files written before the test run.
They are corrected here rather than in the committed files:

* `eval/FROZEN.md` says ORB-SI's default is 1,250 features. It is 1,000 (the run logs print
  "Features per image: 1000"). The runtime it quotes for the default (1.04–1.14×) was measured
  under the first CPU layout and was not re-timed under Amendment 2.
* `eval/FROZEN.md` and the dev log describe DPVO's corridor scale loss using the configuration
  without loop closure (`dpvo-s2`). The frozen loop-closure configuration also changes scale
  along dev corridor1, by different factors in each repeat.
* Earlier versions of the reports labelled coverage of corridor5 (which has three ground-truth
  segments) as "start only", labelled every room "full", drew one runtime-target line at the CPU
  price for all pipelines, and labelled the jitter figure with the median over repeats instead of
  the plotted repeat's value. All are fixed; no verdict changed.

## About this repository

This public repository holds the rules, the dev log and the results. The pipeline code (runners,
scorer, report generator, Docker builds) and the per-run trajectories are kept private and are
available on request. File names such as `src/run_orb.py` in the logs refer to that private code.

The commit history is the private repository's history with the code removed. Commit dates and
order are unchanged, so it still shows the rules were committed before the runs they govern.

Data: [TUM VI](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset) (Schubert et al.,
IROS 2018), 512×512 export.
