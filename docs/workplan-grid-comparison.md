# III. Workplan Grid Comparison

<p class="updated">Last updated: 22 Dec 2026</p>

How does the simulation grid change the simulated snowpack, its stability and the avalanche hazard? This page is the
workplan of November 2026 with its current status, including the later decisions for paper 1.

- [x] Done
- [ ] Open. **Partly** marks work that has started.

## Status in short

- **Ready:** the InfoEx tables, AvAPro v3 on xsnow, and SNOWPACK for 6 of the 8 hexagon and grid runs of 2025/26.
- **Behind plan:** the rerun was due on 19 Dec and the InfoEx data in xsnow form on 12 Dec.
- **Not started:** the paper 1 analysis code. It was meant to be written before the rerun, so that January is for
  analysis and writing.

## Research questions

| | Question |
|---|---|
| RQ1 Consistency | How much do coarser configurations differ from finer ones? Is it due to fewer points or to averaged weather? |
| RQ2 Skill | Which configuration best matches the forecasters' assessment and the observed avalanches? |
| RQ3 Products | Does the configuration change what AvAPro and QMAH would tell forecasters? |
| RQ4 Cost and benefit | How does skill grow with the number of simulated points? |
| RQ5 Snow climate | Do the answers differ between operations? |

**Paper 1** compares stability indicators between configurations, with the full grid as reference, and relates them to
avalanche activity and danger ratings. **Paper 2** validates the AvAPro avalanche problems against InfoEx.

## Configurations

| | Description | Runs daily 2026/27 | Rerun 2025/26 |
|---|---|---|---|
| GRID | One point per HRDPS 2.5 km cell | yes | Whistler done, Rogers Pass without AvAPro, Banff and MWHS to do |
| HEX50 | 15 km hexagons × 3 elevation bands, median weather | yes | done, all four operations |
| SP-STN | Station simulation, gaps filled with HRDPS | yes | to do |
| SP-HRDPS | One point with HRDPS averaged over the operation | no | to do |
| HEX10 / HEX90 | As HEX50, with 10th / 90th percentile weather | no | later |
| PRA | Downscaled to potential release areas | no | later |

## Milestones

| | Milestone | Planned | Status on 22 Dec |
|---|---|---|---|
| M0 | Scope agreed with supervisor | 1 Dec | To confirm |
| M1 | Toolchain frozen and documented | 1 Dec | Partly: runs use fixed recipes; no freeze documented |
| M2 | AvAPro v3 on xsnow | 12 Dec | Done, running daily. See the note below |
| M3 | InfoEx data in xsnow form | 12 Dec | Partly: tables built, xsnow form open |
| M4 | Rerun 2025/26, all configurations | 19 Dec | Partly: 6 of 8 hexagon and grid runs with SNOWPACK, 5 with AvAPro |
| M5 | Paper 1 analyses A1–A8 | mid Jan 2027 | Open |
| M6 | Paper 1 first draft | end Jan 2027 | Open |
| M7 | Paper 1 full draft | end Apr 2027 | Open |

!!! note "AvAPro v3 compared with v2"
    v3 reproduces v2 at the four station sites when layer heights are stored in double precision. With the single
    precision heights of the daily run there are differences. Deep persistent slabs could not be tested, because there
    were none. AvAPro is not needed for paper 1.

## WP1: Simulation data

- [ ] **Partly:** rerun 2025/26 with one set of settings
    - [x] HRDPS weather for the whole season prepared (1 Sep 2025 to 31 May 2026)
    - [x] Hexagons: Rogers Pass, MWHS, Whistler, Banff
    - [x] Grid: Whistler, Rogers Pass
    - [ ] Grid: Banff, MWHS
    - [ ] Stations and SP-HRDPS
- [ ] Inventory: period, versions, settings and computing cost per run
- [ ] Freeze the data: archive copy and checksum
- [ ] Table of all points: band, slope, aspect, area weight, inside the operation or not
- [ ] Daily indicators: snow height, new snow, Sk38, Punstable, wet-snow indices, critical layer
- [ ] Common list of weak layer dates per operation, and the layer table
- [ ] Share of unstable area per band, aspect and day
- [ ] Random subsets of grid points, to separate "fewer points" from "averaged weather"
- [ ] Quality check: failed cells, station gap filling, simulated against measured snow height

## WP2: InfoEx data

- [x] Download 2025/26 for all four operations
- [x] Hazard assessment table per day, band and problem, with "not present" coded explicitly
- [x] Danger ratings per band
- [x] Avalanche table and daily avalanche activity index, natural and triggered separately
- [x] Avalanche days defined
- [x] Observation effort per day
- [ ] **Partly:** weak layer table. Layers and dates are listed, but not yet matched to the model layers
- [x] Local dashboard to look at the validation data
- [ ] Rule for days without a new assessment
- [ ] Convert to xsnow form
- [ ] Short note on data quality and decisions

## WP3: Main analyses

- [ ] Season overview per operation
- [ ] Consistency between configurations
- [ ] Instability periods: number, start, end and length
- [ ] Weak layers: simulated against assessed (core analysis)
- [ ] Bands and days against the hazard assessments
- [ ] Link to avalanche activity

## WP4: Derived products

- [ ] **Partly:** AvAPro on every configuration of 2025/26. Done for all hexagon runs and the Whistler grid
- [ ] QMAH on every configuration
- [ ] Score both against InfoEx and count the days on which the product changes

## WP5: Synthesis

- [ ] Scorecard per operation
- [ ] Main figure: skill against number of simulated points
- [ ] Comparison between operations

## Decisions

**Settled:**

- One season (2025/26), each operation analysed on its own.
- InfoEx assessments are independent: forecasters did not see the model output that season.
- The full grid is the reference for paper 1.
- Avalanche days (D8): defined from the activity index and from natural avalanches, with adjustable thresholds.

**Open, for discussion with the supervisor:**

| | Decision | Recommendation |
|---|---|---|
| D1 | Which grain types count as persistent weak layers | Include surface hoar and depth hoar. The rerun already does |
| D2 | Which time of day represents a day | Fixed hour, close to the assessment time |
| D3 | Bands assigned to a single point | Report both: own band only, and all bands |
| D4 | Station aspects: 8, or the shared 5 | Shared 5, with 8 as a side check |
| D5 | Weak layer dates per configuration or common | Common per operation, ± 3 days |
| D6 | Weather for the percentile hexagons | One representative cell |
| D7 | Days without a new InfoEx assessment | Depends on how each operation records |
| D9 | Pilot operation | Rogers Pass |
| D12 | One continuous run, or a replay of the daily cycle | Not decided. The runs so far are continuous |
| D13 | Fix the known toolchain issues before the rerun: 06:00 UTC (00:00 MT) restart, 72 h new snow, drifting snow | Fix the first two, decide on drift |

## Next steps

1. Finish the rerun: AvAPro for the Rogers Pass grid, the Banff and MWHS grids, then the single points.
2. Settle D12 and D13, because they decide whether the finished runs can be kept.
3. Start the analysis code with Rogers Pass.
4. Convert the InfoEx tables to xsnow form.
