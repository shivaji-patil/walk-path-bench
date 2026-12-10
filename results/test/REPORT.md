# Results: test walks

Rules: [eval/CRITERIA.md](../../eval/CRITERIA.md), committed before any run. Targets per walk: completeness >= 95 %, path error (ATE RMSE after Sim(3)) <= 10 cm, jitter <= 1.0 cm, runtime <= 1.0x the walk's duration on 4 logical CPUs. Hosting cost = runtime x US$0.1953/h (AWS c7i.xlarge on-demand, ca-central-1), per hour of walk. DPVO runs on one GPU plus 4 logical CPUs; its cost uses AWS g4dn.xlarge (US$0.584/h) and is an estimate, since it was timed on a GTX 1080 Ti, not a T4.

ORB-SLAM3 and DPVO rows are the median of 3 runs; a walk meets targets if at least 2 of the 3 runs do. COLMAP rows are one run with a fixed seed. Runs shared the machine, each pinned to its own 4 CPUs.

## Per walk

| Walk | Pipeline | Completeness | GT covered | Path error (cm) | SE(3) error (cm) | Jitter (cm) | Runtime (x walk) | US$ / walk-hour | Runs meeting | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| room2 | ORB-M | 98.8 % | full (repeats differ: full, full, partial (79 %)) | 0.7 | – | 0.48 | 0.59 | 0.116 | 2/3 | **meets** |
| room2 | ORB-SI (feat750) | 97.9 % | full | 0.6 | 1.5 | 0.28 | 0.81 | 0.159 | 3/3 | **meets** |
| room2 | COLMAP-I (clahe_fast) | 100.0 % | full | 16.5 | – | 1.30 | 1.71 | 0.334 | 0/1 | misses: path error, jitter, runtime |
| room2 | COLMAP-G (clahe_fast) | 100.0 % | full | 23.8 | – | 1.80 | 2.02 | 0.394 | 0/1 | misses: path error, jitter, runtime |
| room2 | DPVO (s2-lc) | 100.0 % | full | 0.5 | – | 0.25 | 4.16 | 2.427 | 0/3 | misses: runtime |
| room3 | ORB-M | 99.5 % | full | 9.7 | – | 4.53 | 0.60 | 0.116 | 0/3 | misses: jitter |
| room3 | ORB-SI (feat750) | 97.7 % | full | 0.8 | 0.9 | 0.35 | 0.81 | 0.157 | 3/3 | **meets** |
| room3 | COLMAP-I (clahe_fast) | 23.0 % | partial (25 %) | 1.1 | – | 0.16 | 1.40 | 0.273 | 0/1 | misses: completeness, runtime |
| room3 | COLMAP-G (clahe_fast) | 100.0 % | full | 95.0 | – | 6.10 | 1.95 | 0.380 | 0/1 | misses: path error, jitter, runtime |
| room3 | DPVO (s2-lc) | 100.0 % | full | 0.5 | – | 0.21 | 4.57 | 2.671 | 0/3 | misses: runtime |
| room4 | ORB-M | 97.3 % | full | 0.7 | – | 0.46 | 0.66 | 0.128 | 3/3 | **meets** |
| room4 | ORB-SI (feat750) | 97.3 % | full | 1.0 | 1.1 | 0.47 | 0.84 | 0.165 | 3/3 | **meets** |
| room4 | COLMAP-I (clahe_fast) | 100.0 % | full | 3.2 | – | 0.35 | 2.60 | 0.508 | 0/1 | misses: runtime |
| room4 | COLMAP-G (clahe_fast) | 100.0 % | full | 6.7 | – | 2.45 | 2.26 | 0.442 | 0/1 | misses: jitter, runtime |
| room4 | DPVO (s2-lc) | 100.0 % | full | 0.6 | – | 0.27 | 2.34 | 1.366 | 0/3 | misses: runtime |
| room5 | ORB-M | 98.2 % | full | 2.0 | – | 1.50 | 0.61 | 0.119 | 1/3 | misses: jitter |
| room5 | ORB-SI (feat750) | 97.9 % | full | 0.9 | 1.1 | 0.57 | 0.82 | 0.160 | 3/3 | **meets** |
| room5 | COLMAP-I (clahe_fast) | 100.0 % | full | 3.0 | – | 0.39 | 2.70 | 0.528 | 0/1 | misses: runtime |
| room5 | COLMAP-G (clahe_fast) | 100.0 % | full | 3.7 | – | 0.44 | 1.98 | 0.387 | 0/1 | misses: runtime |
| room5 | DPVO (s2-lc) | 100.0 % | full | 0.6 | – | 0.36 | 4.60 | 2.684 | 0/3 | misses: runtime |
| room6 | ORB-M | 98.3 % | full | 23.1 | – | 4.68 | 0.64 | 0.125 | 1/3 | misses: path error, jitter |
| room6 | ORB-SI (feat750) | 99.2 % | full | 0.6 | 0.6 | 0.29 | 0.85 | 0.167 | 3/3 | **meets** |
| room6 | COLMAP-I (clahe_fast) | 100.0 % | full | 4.4 | – | 0.16 | 3.36 | 0.656 | 0/1 | misses: runtime |
| room6 | COLMAP-G (clahe_fast) | 100.0 % | full | 3.7 | – | 0.15 | 2.17 | 0.424 | 0/1 | misses: runtime |
| room6 | DPVO (s2-lc) | 99.8 % | full | 0.5 | – | 0.23 | 1.72 | 1.006 | 0/3 | misses: runtime |
| corridor2 | ORB-M | 72.0 % | none | – | – | – | 0.52 | 0.101 | 0/3 | misses: completeness, path error, jitter |
| corridor2 | ORB-SI (feat750) | 97.9 % | start+end | 1.7 | 2.0 | 0.51 | 0.74 | 0.145 | 3/3 | **meets** |
| corridor2 | COLMAP-I (clahe_fast) | 29.9 % | none | – | – | – | 1.10 | 0.216 | 0/1 | misses: completeness, path error, jitter, runtime |
| corridor2 | COLMAP-G (clahe_fast) | 100.0 % | start+end | 74.0 | – | 10.47 | 1.40 | 0.274 | 0/1 | misses: path error, jitter, runtime |
| corridor2 | DPVO (s2-lc) | 100.0 % | start+end | 76.9 | – | 10.96 | 3.99 | 2.329 | 0/3 | misses: path error, jitter, runtime |
| corridor3 | ORB-M | 83.5 % | start only (repeats differ: start only, start+end, start only) | 1.2† | – | 0.63 | 0.49 | 0.096 | 0/3 | misses: completeness |
| corridor3 | ORB-SI (feat750) | 98.1 % | start+end | 1.4 | 1.5 | 0.41 | 0.74 | 0.144 | 2/3 | **meets** |
| corridor3 | COLMAP-I (clahe_fast) | 16.9 % | none | – | – | – | 1.20 | 0.235 | 0/1 | misses: completeness, path error, jitter, runtime |
| corridor3 | COLMAP-G (clahe_fast) | 100.0 % | start+end | 78.8 | – | 9.10 | 1.37 | 0.268 | 0/1 | misses: path error, jitter, runtime |
| corridor3 | DPVO (s2-lc) | 100.0 % | start+end | 81.3 | – | 8.85 | 4.17 | 2.435 | 0/3 | misses: path error, jitter, runtime |
| corridor4 | ORB-M | 99.0 % | start+end | 70.0 | – | 8.77 | 0.58 | 0.113 | 0/3 | misses: path error, jitter |
| corridor4 | ORB-SI (feat750) | 97.2 % | start+end | 14.7 | 14.8 | 0.81 | 0.80 | 0.156 | 1/3 | misses: path error |
| corridor4 | COLMAP-I (clahe_fast) | 40.4 % | end only | 0.3‡ | – | 0.18 | 1.32 | 0.257 | 0/1 | misses: completeness, runtime |
| corridor4 | COLMAP-G (clahe_fast) | 100.0 % | start+end | 69.9 | – | 8.72 | 1.36 | 0.265 | 0/1 | misses: path error, jitter, runtime |
| corridor4 | DPVO (s2-lc) | 100.0 % | start+end | 68.0 | – | 8.19 | 2.28 | 1.332 | 0/3 | misses: path error, jitter, runtime |
| corridor5 | ORB-M | 99.1 % | start+end | 35.8 | – | 1.79 | 0.49 | 0.095 | 0/3 | misses: path error, jitter |
| corridor5 | ORB-SI (feat750) | 98.1 % | start+end | 2.5 | 2.6 | 0.32 | 0.74 | 0.144 | 2/3 | **meets** |
| corridor5 | COLMAP-I (clahe_fast) | 31.2 % | none | – | – | – | 1.13 | 0.221 | 0/1 | misses: completeness, path error, jitter, runtime |
| corridor5 | COLMAP-G (clahe_fast) | 100.0 % | start+end | 74.3 | – | 6.77 | 1.41 | 0.276 | 0/1 | misses: path error, jitter, runtime |
| corridor5 | DPVO (s2-lc) | 100.0 % | start+end | 74.2 | – | 6.83 | 3.94 | 2.300 | 0/3 | misses: path error, jitter, runtime |

† start segment only: does not measure drift
‡ end segment only: does not measure drift

GT covered: for corridors, which ground-truth segments of the walk (the start, and any later one) hold at least 10 poses of the run's largest map; for rooms, 'full' if the largest map covers at least 95 % of the ground-truth samples, else the share it covers. Verdicts follow eval/CRITERIA.md unchanged, whatever the coverage.

Path error has a ceiling. Sim(3) alignment may shrink a path, and a path shrunk to a single point scores the spread of the ground truth around its centre: corridor2 85 cm, corridor3 91 cm, corridor4 76 cm, corridor5 80 cm. A path error near that value, with a fitted scale far below 1, means the path is unusable rather than drifted by that amount.

DPVO processes every second frame; at grid times between two processed frames (0.1 s apart) its pose is interpolated, and those poses count toward its completeness.

SE(3) error is the rigid (no scale) alignment, shown only for ORB-SI, which has metric scale. Corridor path errors use the start and end of each walk only, where ground truth exists, so they measure drift around the loop.

## Per pipeline

Ranked by walks meeting all targets, ties broken by median hosting cost.

| Pipeline | Meets targets on | Walks with a path error | Median path error (cm) | Median jitter (cm) | Median runtime (x walk) | Median US$ / walk-hour |
|---|---|---|---|---|---|---|
| ORB-SI (feat750) | 8 of 9 walks | 9 of 9 | 1.0 | 0.41 | 0.81 | 0.157 |
| ORB-M | 2 of 9 walks | 8 of 9 | 5.9 | 1.64 | 0.59 | 0.116 |
| COLMAP-I (clahe_fast) | 0 of 9 walks | 6 of 9 | 3.1 | 0.26 | 1.40 | 0.273 |
| COLMAP-G (clahe_fast) | 0 of 9 walks | 9 of 9 | 69.9 | 6.10 | 1.95 | 0.380 |
| DPVO (s2-lc) | 0 of 9 walks | 9 of 9 | 0.6 | 0.36 | 3.99 | 2.329 |

## Figures

![Top-down paths](trajectories.png)

Top-down camera paths after Sim(3) alignment to ground truth (black). Gaps are frames without a pose in the largest map.

![Accuracy vs cost](accuracy_vs_cost.png)

Path error against hosting cost, one point per pipeline and walk. Dashed lines are the targets; the lower-left box is where a walk has to land. Hollow markers: the run's map covers only one ground-truth segment, so its path error does not measure drift. Dashed and dotted verticals: the 1.0x runtime target at the CPU and GPU prices.

![Jitter](jitter.png)

The shake the jitter metric measures: the error minus its centred 1-second average, for one walk. Each panel shows the repeat with the median path error, labelled with that repeat's own jitter.
