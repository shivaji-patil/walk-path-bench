# Frozen configurations (committed before any test walk ran)

Chosen on the dev walks only (room1, corridor1). Every variant tried is in `eval/DEV_LOG.md`.
The runners refuse test walks until this file is committed unmodified (`tumvi.check_allowed`).
Test runs use Amendment 2's isolated CPU sets: A, B and E for the CPU pipelines, and C and D (one GPU each) for DPVO.

| Pipeline | Frozen config | Command | Why this one |
|---|---|---|---|
| ORB-M | `base` (shipped TUM-VI monocular settings) | `src/run_frozen.py` → `run_orb.py ORB-M <walk> --variant base` | No variant met targets on corridor1; 2000 features was worse and unstable. Plain baseline kept. |
| ORB-SI | `feat750` (ORBextractor.nFeatures 750, otherwise shipped stereo-inertial settings) | `run_orb.py ORB-SI <walk> --variant feat750` | Only setting that met all four targets on both dev walks. Default (1250 features) is more accurate but misses the runtime target (1.04-1.14x); 500 features drifts 23 cm on corridor1. |
| COLMAP-I | `clahe_fast` (CLAHE on 8-bit images, sequential overlap 10, global BA ratio 1.4) | `run_colmap.py <walk> --variant clahe_fast` | Best completeness on both dev walks; half the mapping time of `clahe` at equal accuracy. Expected to fail runtime. |
| COLMAP-G | `clahe_fast` (same features and matches as COLMAP-I; the BA ratio does not apply) | same run as COLMAP-I | CLAHE fixes the failed rotation averaging on room1 (78 cm → 5-6 cm). `quad` fails jitter and gives a wrong corridor path. |
| DPVO | `dpvo-s2-lc`: released weights, `configs/dpvo/default.yaml`, frame stride 2, `LOOP_CLOSURE True`, fisheye undistorted to a 90° pinhole, no CLAHE | `run_dpvo.py <walks> --name dpvo-s2-lc --stride 2 --opts LOOP_CLOSURE True --reps 3` | Only DPVO setting meeting any accuracy target (room1: 0.5 cm, 0.35 cm jitter). Fails runtime (4-5x on a GTX 1080 Ti) and corridor1 (scale shrinks 7-16x along the walk). |

Dev re-timing of the CPU configs under Amendment 2 is in `runs/frozen/` and `runs/logs/frozen_dev_retime.log`.
DPVO's frozen-config dev runs (`runs/dpvo-s2-lc/`) already used Amendment 2's GPU sets.
