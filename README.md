# Walk Path Bench

Can an off-the-shelf SLAM pipeline turn a handheld fisheye walk into a camera path that is
accurate, smooth, fast and cheap enough for a product? This repo measures that for five
pipelines on the TUM VI walks. Each walk gets one table row: path error, jitter, runtime and
the hosting cost to process an hour of walking.

The rules, targets and dev/test split are in [eval/CRITERIA.md](eval/CRITERIA.md). They were
committed (`a67bdb2`) before any pipeline ran. The two amendments were committed before any
test run. Each pipeline's configuration was tuned on two dev walks only, then frozen in
[eval/FROZEN.md](eval/FROZEN.md) (`e315e78`). Only after that did the code let the test walks run
(`src/tumvi.py: check_allowed`).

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
[results/dev/REPORT.md](results/dev/REPORT.md). An interactive viewer: `web/index.html`.

## What I found

1. **The IMU is what makes it work.** ORB-SLAM3 stereo-inertial (ORB-SI) met all four targets on
   8 of 9 test walks: every room and 3 of 4 corridors. Median path error was 1.0 cm, jitter
   0.41 cm, runtime 0.81×, so about US$0.16 per hour of walking. The miss was corridor4, at
   14.7 cm of drift (1 of 3 runs met).
2. **Camera-only pipelines break in blank corridors.** On dev corridor1 the camera sees almost
   no texture for about a second (grid frames 883–887, ~221 s in: 28–46 SIFT keypoints against a
   median of 384). COLMAP's map splits there, and ORB-M loses scale. ORB-SI's IMU carries it
   across. The same pattern shows on every test corridor. COLMAP-I's largest map covers only
   17–40 % of a corridor walk. ORB-M meets targets on 0 of 4 corridors.
3. **Monocular ORB-SLAM3 is cheap but unreliable.** ORB-M is the cheapest (0.59×, about
   US$0.12/walk-hour) and met targets on 2 of 5 rooms. On room3, room5 and room6 at least one
   of its three runs drifted or shook past the targets: jitter 1.5–6.8 cm, up to 27 cm of
   error. Run-to-run spread is the problem, not the median.
4. **Offline SfM is not more accurate here, and it is 2–3× slower.** COLMAP incremental with
   CLAHE reached 3–4.4 cm on three rooms, still worse than ORB-SI. It took
   1.1–3.4× real time, so it missed the runtime target everywhere. Global SfM (COLMAP-G) was
   unstable: room1 6.4 cm on dev, but 24 cm on room2 and 95 cm on room3 on test, because its
   rotation-averaging step failed. CLAHE had fixed that failure on dev room1, but the fix did
   not hold on the test walks.
5. **The learned pipeline is the most accurate on a room, and the slowest and most expensive.**
   DPVO (released weights, loop closure on) had 0.5–0.6 cm path error and 0.2–0.4 cm jitter on
   all five test rooms: better than ORB-SI. But it took 1.7–4.6× real time on a GTX 1080 Ti,
   about US$1.0–2.7 per walk-hour on a GPU instance: roughly 15× ORB-SI's cost. In corridors
   its scale shrank along the walk (7–16× on dev corridor1), so loop closure never fired and
   it drifted 68–81 cm. It met targets on 0 of 9 walks: the runtime target on every one.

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
  bandwidth and turbo headroom, so runtimes are approximate, perhaps ±10–20 %. Verdicts
  near the 1.0× line should be read with that in mind (ORB-SI runs at 0.74–0.87×).
* **Frozen configurations.** ORB-M `base`; ORB-SI `feat750` (750 ORB features instead of 1000,
  which brought it under 1.0×); COLMAP `clahe_fast` (contrast-equalised input, sequential
  matching with overlap 10, bundle-adjustment growth 1.4); DPVO `s2-lc` (every second frame,
  loop closure on). [eval/DEV_LOG.md](eval/DEV_LOG.md) records every dev configuration tried.

## Amendments

1. **DPVO added** (`2eb6c02`). The GPUs were idle, so a learned pipeline was added under the
   same rules, before any test run.
2. **Whole-core CPU sets** (`b5c50b1`). On dev, two jobs shared each physical core's
   hyperthreads. Identical work took 38–74 s, and ORB-M's jitter tripled under load. Every
   frozen configuration was re-timed on dev under the new layout before the test run.

## Limits

* One dataset, one camera, 11 walks. The test set has 9 walks, so "8 of 9" is a small sample.
* TUM VI walks are a few minutes long, in one building. A site capture is longer and harder.
* Costs are compute-only on-demand list prices (third-party listings, 2026-12-09). They leave
  out storage, transfer, spot or reserved discounts, and the price of a GPU instance tuned for
  DPVO.
* Only light tuning: a handful of configurations per pipeline, on two walks.

## Reproduce

```bash
./scripts_fetch.sh room1 corridor1 ...        # download + verify TUM VI walks into data/
docker build -f docker/orbslam3.Dockerfile -t orbslam3 .
uv venv && uv pip install -r requirements.txt  # numpy, scipy, opencv, pycolmap, matplotlib
python src/run_frozen.py --walks room2 ...    # ORB-SLAM3 + COLMAP, pinned CPU sets
python src/run_dpvo.py room2 ... --name dpvo-s2-lc --stride 2 --opts LOOP_CLOSURE True --reps 3
python src/report.py --set test --runs runs/frozen --configs ORB-M ORB-SI+feat750 \
    colmap-i-clahe_fast colmap-g-clahe_fast dpvo-s2-lc
```

DPVO is built from source with CUDA 12.6 (`docker/dpvo-build.Dockerfile`) and run in its own
virtualenv; see `src/run_dpvo.py`.
