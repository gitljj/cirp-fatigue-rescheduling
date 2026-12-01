# A human-centric digital twin for dynamic scheduling: the trade-off between tardiness and fatigue

Companion repository of the paper by Junjie Lin and Giovanni Lugaresi (Department of Mechanical Engineering,
KU Leuven; Flanders Make at KU Leuven).

## Contents

| Path | Content |
|---|---|
| `instances/` | The eight problem instances of the paper, one MATLAB file each, and `instances.csv`, the table that describes them |
| `supplementary-material.pdf` | The supplementary material of the paper |
| `visualisation/closed-loop-replay.html` | An interactive replay of the simulation runs, which opens in a web browser without an internet connection |

## Instances

The eight instances form the half-fraction factorial design ($2^{4-1}$) of the paper, generated after the rules of
Li et al. [1]: 13 or 26 jobs, 5 workers with 7 machines or 10 with 13, 5 or 8 operations per job, and multitasking
levels among 1, 2, 3 or 1, 3, 5.

| Instance | File | Jobs | Operations per job | Manual operations | Machines | Workers | Multitasking levels | Capacity | Options | Processing times | Release times | Due dates | Planned TWT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `J13-W5-O5-A.mat` | 13 | 5 | 14 | 7 | 5 | 1, 2, 3 | 6 | 3.31 | 1–13 | 1–13 | 29–62 | 403 |
| 2 | `J26-W5-O5-B.mat` | 26 | 5 | 25 | 7 | 5 | 1, 3, 5 | 7 | 3.57 | 1–13 | 1–13 | 23–50 | 1963 |
| 3 | `J13-W10-O5-B.mat` | 13 | 5 | 13 | 13 | 10 | 1, 3, 5 | 18 | 10.32 | 1–13 | 1–13 | 27–50 | 28 |
| 4 | `J26-W10-O5-A.mat` | 26 | 5 | 17 | 13 | 10 | 1, 2, 3 | 14 | 9.19 | 2–14 | 1–14 | 27–53 | 952 |
| 5 | `J13-W5-O8-B.mat` | 13 | 8 | 12 | 7 | 5 | 1, 3, 5 | 7 | 3.16 | 1–14 | 1–13 | 42–75 | 363 |
| 6 | `J26-W5-O8-A.mat` | 26 | 8 | 34 | 7 | 5 | 1, 2, 3 | 6 | 3.69 | 2–14 | 1–14 | 35–83 | 5030 |
| 7 | `J13-W10-O8-A.mat` | 13 | 8 | 14 | 13 | 10 | 1, 2, 3 | 14 | 10.12 | 1–13 | 1–13 | 50–72 | 70 |
| 8 | `J26-W10-O8-B.mat` | 26 | 8 | 24 | 13 | 10 | 1, 3, 5 | 18 | 9.98 | 1–14 | 1–14 | 42–78 | 1413 |

Multitasking levels: the levels among which the workers' levels lie, as in Li et al.'s instance groups A and B;
`instances.csv` lists each worker's level. Capacity: sum of the workers' multitasking levels. Options: mean number of
(machine, worker) options per operation. Processing times, release times, and due dates: smallest and largest values.
Planned TWT: total weighted tardiness of the initial schedule under nominal processing times. The priority weights
are 1, 2, and 3 in every instance.

File names give the levels of the four factors: `J13-W5-O5-A` has 13 jobs, 5 workers (with 7 machines; 10 workers
come with 13 machines), and 5 operations per job, and its workers' multitasking levels lie among those of group A
(1, 2, 3); group B has 1, 3, 5.

The files follow the format of Li et al.'s benchmark instances. For job `j` and operation `o`, `Jm{j,o}` lists the
eligible machines (0 marks a manual operation), `Jw{j,o}` the workers qualified for each of them, and `T{j,o}`
their nominal processing times; `rt`, `dt`, and `pjob` give the jobs' release times, due dates, and priority weights,
`multitask` the workers' multitasking levels, and `JmNumber` the number of machines.

## Visualisation

`visualisation/closed-loop-replay.html` replays 40 runs of the paper's trade-off experiment: the eight instances
under closed-loop rescheduling (CLR) and under fatigue-aware selection (CLR-τ) at τ = 2, 5, 10, and 20%, first
replication. Download the file and open it in a web browser.

## Citation

The citation of the paper will be added on publication.

## Licence

The contents of this repository are licensed under the Creative Commons Attribution 4.0 International licence
(CC BY 4.0); see `LICENSE`. The replay page embeds three.js r128 under the MIT licence; see
`visualisation/three.js-LICENSE.txt`.

## References

[1] Li J, Li X, Gao L, Wang C, Chen H. A multitasking workforce-constrained flexible job shop scheduling problem: an application from a real-world workshop. Journal of Manufacturing Systems 2025;83:196-215. https://doi.org/10.1016/j.jmsy.2025.09.004
