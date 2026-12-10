# Product targets and rules (written before any pipeline ran)

This file was committed to git before the first pipeline run. The git log is the
proof. Targets are not moved after seeing numbers.

## The question

Can off-the-shelf SLAM and structure-from-motion pipelines turn a handheld
fisheye walk into a camera path that is **accurate, smooth, fast and cheap
enough to ship**, and which settings get them there? Benchmark scores alone are
not the goal. Each walk is judged against product targets.

## Data and split

TUM VI (Schubert et al., IROS 2018), 512x512 fisheye stereo + IMU, `512_16` export.

| Set | Walks | Ground truth |
|---|---|---|
| **Dev** (all tuning happens here) | room1, corridor1 | room: motion capture for the whole walk; corridor: only the start and end, inside the motion-capture room |
| **Test** (locked; run once after configs are frozen) | room2, room3, room4, room5, room6, corridor2, corridor3, corridor4, corridor5 | same |

No pipeline may be run on a test walk before the frozen configs are committed.

## Pipelines (all off the shelf; algorithm source is not edited)

| ID | Pipeline | Input |
|---|---|---|
| ORB-M | ORB-SLAM3 v1.0, monocular, fisheye (Kannala-Brandt) | cam0 |
| ORB-SI | ORB-SLAM3 v1.0, stereo-inertial | cam0 + cam1 + IMU |
| COLMAP-I | COLMAP incremental SfM (pycolmap 4.2.1), known intrinsics held fixed | cam0 keyframes |
| COLMAP-G | COLMAP global SfM (pycolmap 4.2.1 `global_mapping`), same features and matches as COLMAP-I | cam0 keyframes |

The only changes allowed to ORB-SLAM3 are build fixes, turning the viewer off,
and removing the real-time sleep in the example drivers, so walks are processed
as fast as possible, as a cloud worker would process an uploaded walk.

## How each walk is scored

Every pipeline is scored on the same **4 Hz grid**: every 5th cam0 frame
(cam0 runs at 20 Hz). A grid sample has a pose if the pipeline gives a pose for
that frame in its **largest** map. Poses in a second, disconnected map count as
missing: a walk that splits in two is a failure for the user.

Ground-truth camera positions come from the motion-capture body pose and the
dataset's camera-IMU calibration. The estimated camera centres are aligned to
ground truth with a similarity transform (Umeyama Sim(3)) over all grid samples
that have both a pose and ground truth. Sim(3) is used for every pipeline so
that monocular and stereo-inertial runs are compared the same way. For ORB-SI,
which has metric scale, the rigid SE(3) result is reported as well.

| Metric | Definition | Product target |
|---|---|---|
| Completeness | share of grid samples, first frame to last, that have a pose | >= 95 % |
| Path error | ATE RMSE after Sim(3), on samples with ground truth (corridors: start and end segments only, so this measures drift around the loop) | <= 10 cm |
| Jitter | e(t) = aligned estimate minus ground truth. Jitter is the RMS of e(t) minus its centred 1-second moving average, over stretches of at least 5 consecutive grid samples with ground truth. It is the shake a viewer sees in the walk path. | <= 1.0 cm |
| Runtime | wall-clock seconds to process the walk on 4 logical CPUs (`taskset`), divided by the walk's duration | <= 1.0x |
| Hosting cost | runtime x US$0.1953 per hour (AWS c7i.xlarge, 4 vCPU, on-demand, ca-central-1, as listed by DoIT on 2026-12-09), reported per hour of walk | reported; it follows runtime, because every pipeline uses the same CPU-only instance |

A walk **meets targets** if completeness, path error, jitter and runtime all
meet their targets.

ORB-SLAM3 is multi-threaded and not deterministic. Each ORB-SLAM3 configuration
runs **3 times** per walk. Each metric is reported as the median of the 3 runs, and
the walk meets targets if at least 2 of the 3 runs do. COLMAP runs once per walk
with a fixed seed.

Runs may share the machine (Intel i9-7900X, 20 logical CPUs), each pinned to its
own 4 CPUs. This is noted beside the runtime results.

## Tuning protocol (dev walks only)

1. Run all four pipelines with their default settings on the dev walks.
2. Try changes to settings, image preprocessing, keyframe selection or path
   post-processing (for example smoothing). Every variant tried, including the
   ones that made things worse, goes into `eval/DEV_LOG.md` with its numbers.
3. Freeze one configuration per pipeline and commit it.
4. Only then run the test walks, once.

## Final report

Per test walk and pipeline: completeness, path error, jitter, runtime and cost.
The headline is how many of the 9 test walks each frozen pipeline meets targets
on. Ties are broken by hosting cost. Failures are reported and analysed, not
dropped.

## Predictions (written now, checked later)

* ORB-SI meets targets on most room walks. Its IMU carries it through blank
  corridor stretches, so it is the best on corridors.
* ORB-M loses track or scale in corridors more often than ORB-SI.
* COLMAP-I is the most accurate on rooms but fails the runtime target.
* COLMAP-G is faster than COLMAP-I and slightly less accurate.

## Amendment 1 (2026-12-09, after dev baselines had started, before any test run)

A fifth pipeline is added because the machine's GPUs were idle:

| ID | Pipeline | Input |
|---|---|---|
| DPVO | Deep Patch Visual Odometry (Teed, Lipson and Deng, NeurIPS 2023), released weights, no retraining; monocular | cam0 |

It is scored by the same rules and targets. DPVO is a learned method and needs a GPU, so its
runtime is measured on one GTX 1080 Ti plus 2 logical CPUs. Its hosting cost uses AWS
g4dn.xlarge (4 vCPU, one T4 GPU, on-demand, ca-central-1): US$0.584 per hour, as listed by
DoIT on 2026-12-09. A T4 is not a 1080 Ti, so DPVO's cost is an estimate, and it is marked as
one in the report. DPVO is non-deterministic on GPU, so it runs 3 times per walk, like
ORB-SLAM3. Nothing else in this file changes.

## Amendment 2 (2026-12-09, during dev tuning, before any test run)

**Problem found on dev.** On this CPU, logical CPUs N and N+10 are the two hyperthreads of one
physical core. The 4-CPU sets used so far (0-3, 8-11, 12-15, 16-19) each spread over 4
physical cores, and each core was shared with another job. Identical COLMAP feature
extraction took between 38 s and 74 s, and an ORB-M run on an idle machine had 0.42 cm
jitter against 1.4 to 1.7 cm under load.

**Change.** From the freeze on, every timed job gets 2 whole physical cores with both of
their hyperthreads. That is what an AWS 4-vCPU instance is.

| Set | Logical CPUs |
|---|---|
| A | 0, 1, 10, 11 |
| B | 2, 3, 12, 13 |
| C | 4, 5, 14, 15 |
| D | 6, 7, 16, 17 |
| E | 8, 9, 18, 19 |

At most 5 timed jobs run at once, one per set. DPVO's jobs get a whole set like the others,
plus one GPU each. The sets still share the L3 cache, memory bandwidth and turbo headroom, so
timings remain approximate, and the report says so.

**Consequence for runtime verdicts.** Runtime verdicts on dev were measured under the old
layout. Before the test run, each frozen configuration is re-run on the dev walks under the
new layout. Those re-runs, together with the test runs, are the ones whose runtimes are
reported. Accuracy targets and every other rule stay unchanged.
