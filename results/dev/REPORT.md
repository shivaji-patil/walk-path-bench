# Results: dev walks

Rules: [eval/CRITERIA.md](../../eval/CRITERIA.md), committed before any run. Targets per walk: completeness >= 95 %, path error (ATE RMSE after Sim(3)) <= 10 cm, jitter <= 1.0 cm, runtime <= 1.0x the walk's duration on 4 logical CPUs. Hosting cost = runtime x US$0.1953/h (AWS c7i.xlarge on-demand, ca-central-1), per hour of walk. DPVO runs on one GPU plus 4 logical CPUs; its cost uses AWS g4dn.xlarge (US$0.584/h) and is an estimate, since it was timed on a GTX 1080 Ti, not a T4.

ORB-SLAM3 and DPVO rows are the median of 3 runs; a walk meets targets if at least 2 of the 3 runs do. COLMAP rows are one run with a fixed seed. Runs shared the machine, each pinned to its own 4 CPUs.

## Per walk

| Walk | Pipeline | Completeness | GT covered | Path error (cm) | SE(3) error (cm) | Jitter (cm) | Runtime (x walk) | US$ / walk-hour | Runs meeting | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| room1 | ORB-M | 96.3 % | full | 1.0 | – | 0.70 | 0.63 | 0.124 | 3/3 | **meets** |
| room1 | ORB-SI (feat750) | 95.9 % | full | 0.7 | 1.2 | 0.48 | 0.84 | 0.164 | 3/3 | **meets** |
| room1 | COLMAP-I (clahe_fast) | 100.0 % | full | 3.1 | – | 0.35 | 2.41 | 0.470 | 0/1 | misses: runtime |
| room1 | COLMAP-G (clahe_fast) | 100.0 % | full | 6.4 | – | 0.94 | 2.09 | 0.409 | 0/1 | misses: runtime |
| room1 | DPVO (s2-lc) | 100.0 % | full | 0.5 | – | 0.35 | 5.15 | 3.010 | 0/3 | misses: runtime |
| corridor1 | ORB-M | 98.7 % | start+end | 38.4 | – | 4.98 | 0.53 | 0.104 | 0/3 | misses: path error, jitter |
| corridor1 | ORB-SI (feat750) | 98.2 % | start+end | 1.2 | 1.8 | 0.52 | 0.77 | 0.151 | 2/3 | **meets** |
| corridor1 | COLMAP-I (clahe_fast) | 35.7 % | none | – | – | – | 1.32 | 0.259 | 0/1 | misses: completeness, path error, jitter, runtime |
| corridor1 | COLMAP-G (clahe_fast) | 73.8 % | start only | 0.5† | – | 0.26 | 1.44 | 0.282 | 0/1 | misses: completeness, runtime |
| corridor1 | DPVO (s2-lc) | 100.0 % | start+end | 66.6 | – | 13.25 | 4.01 | 2.340 | 0/3 | misses: path error, jitter, runtime |

† start segment only: does not measure drift

GT covered: for corridors, which ground-truth segments of the walk (the start, and any later one) hold at least 10 poses of the run's largest map; for rooms, 'full' if the largest map covers at least 95 % of the ground-truth samples, else the share it covers. Verdicts follow eval/CRITERIA.md unchanged, whatever the coverage.

Path error has a ceiling. Sim(3) alignment may shrink a path, and a path shrunk to a single point scores the spread of the ground truth around its centre: corridor1 76 cm. A path error near that value, with a fitted scale far below 1, means the path is unusable rather than drifted by that amount.

DPVO processes every second frame; at grid times between two processed frames (0.1 s apart) its pose is interpolated, and those poses count toward its completeness.

SE(3) error is the rigid (no scale) alignment, shown only for ORB-SI, which has metric scale. Corridor path errors use the start and end of each walk only, where ground truth exists, so they measure drift around the loop.

## Per pipeline

Ranked by walks meeting all targets, ties broken by median hosting cost.

| Pipeline | Meets targets on | Walks with a path error | Median path error (cm) | Median jitter (cm) | Median runtime (x walk) | Median US$ / walk-hour |
|---|---|---|---|---|---|---|
| ORB-SI (feat750) | 2 of 2 walks | 2 of 2 | 1.0 | 0.50 | 0.81 | 0.158 |
| ORB-M | 1 of 2 walks | 2 of 2 | 19.7 | 2.84 | 0.58 | 0.114 |
| COLMAP-G (clahe_fast) | 0 of 2 walks | 2 of 2 | 3.5 | 0.60 | 1.77 | 0.345 |
| COLMAP-I (clahe_fast) | 0 of 2 walks | 1 of 2 | 3.1 | 0.35 | 1.87 | 0.364 |
| DPVO (s2-lc) | 0 of 2 walks | 2 of 2 | 33.6 | 6.80 | 4.58 | 2.675 |

## Figures

![Top-down paths](trajectories.png)

Top-down camera paths after Sim(3) alignment to ground truth (black). Gaps are frames without a pose in the largest map.

![Accuracy vs cost](accuracy_vs_cost.png)

Path error against hosting cost, one point per pipeline and walk. Dashed lines are the targets; the lower-left box is where a walk has to land. Hollow markers: the run's map covers only one ground-truth segment, so its path error does not measure drift. Dashed and dotted verticals: the 1.0x runtime target at the CPU and GPU prices.

![Jitter](jitter.png)

The shake the jitter metric measures: the error minus its centred 1-second average, for one walk. Each panel shows the repeat with the median path error, labelled with that repeat's own jitter.
