# II. Local Research Mode

<p class="updated">Last updated: 22 Dec 2026</p>

The full chain also runs on Martin's Mac, separate from AWS. Nothing done here changes the live sites.

## Two local setups

| | Current season | Rerun 2025/26 |
|---|---|---|
| Purpose | Test changes on the 2026/27 season | Data for paper 1 |
| Docker container | `awsomebc_v1` | `awsome_hist2526` |
| Dashboard | [localhost:8004](http://localhost:8004) | [localhost:8005](http://localhost:8005) |
| Weather input | HRDPS 4 Oct to 27 Nov 2026, stations | HRDPS 1 Sep 2025 to 31 May 2026, from the external drive |
| How it runs | Resumes from the last run, like AWS | One continuous run over the whole season per node |
| Scripts | `local/` in the `aws` repository | `~/awsome/hist2526_tools/` |

The dashboard links only work on that Mac, with Docker running.

A third local dashboard shows the [InfoEx validation data](#infoex-validation-dashboard).

## Where we are

**Current season:** all 12 nodes last ran for 27 Nov 2026. The scripts have changed since then, so the next run is also
a test.

**Rerun 2025/26:**

| Operation | Hexagons | Grid | Stations |
|---|---|---|---|
| Rogers Pass | done | SNOWPACK done, AvAPro to do | to do |
| MWHS | done | to do | to do |
| Whistler | done | done | to do |
| Banff | done | to do | to do |

- "Done" means that SNOWPACK and AvAPro both finished. A systematic quality check is still to do.
- In the Whistler grid, 7 of 261 cells failed. In the Rogers Pass grid, 6 of 162 failed.
- The single point with averaged HRDPS weather (SP-HRDPS) is not set up in this rerun yet.

## Run the current season

Start in the repository, on branch `local-research`:

```bash
cd ~/Documents/docker_fun/aws
export AVAPRO_CONTAINER=awsomebc_v1
PY=~/awsome/awsomebc_v1_ops/bin/python
```

Without the `export`, the avalanche problem step looks for the AWS container.

**Only open the dashboard** (needed after every restart of Docker):

```bash
local/web_local.sh start
```

**Run a day**, for example all hexagon nodes, or one grid node:

```bash
$PY local/run_local.py --part hex --day 2026-11-27 --sync
```

```bash
$PY local/run_local.py --part grid --day 2026-11-27 --nodes mwhs_grid
```

| Option | Meaning |
|---|---|
| `--part` | `hex`, `stn` or `grid` |
| `--day` | Nowcast to 06:00 UTC (00:00 MT) of that day, plus 48 h forecast |
| `--sync` | First copy new weather from the archive; needed for days after 27 Nov |
| `--nodes` | Only these nodes |
| `--steps` | Only these steps: `smet`, `model`, `extras`, `dcfg`, `stage`, `web` |

From a cold start a hexagon node takes about 2 min, a station node 1 min and a grid node 10 to 25 min.

## Run the 2025/26 season

**Only open the dashboard:**

```bash
bash ~/awsome/hist2526_tools/web_hist.sh start
```

**Rerun SNOWPACK for a hexagon node** (overwrites its results):

```bash
~/awsome/awsomebc_v1_ops/bin/python ~/awsome/hist2526_tools/hist_run.py --steps model --nodes mwhs_hex
```

!!! warning "The other steps need a fix first"
    The `extras` step (map values and AvAPro) of `hist_run.py` no longer matches the daily pipeline script, which has
    changed since 1 Dec. Without `--steps model`, the run stops after SNOWPACK.

A hexagon node took 8 to 16 min for SNOWPACK. The Whistler grid took 90 min, plus about 2 h for AvAPro. The Whistler
grid is stored on a disk image, `hist2526_grid`, which must be mounted.

## InfoEx validation dashboard

A map page with the InfoEx danger ratings, avalanche problems and avalanche observations of 2025/26, day by day for each
operation. It is what the 2025/26 rerun will be compared with.

**Open it:** [localhost:8766](http://localhost:8766), after starting it with:

```bash
python3 -m http.server 8766 --bind 127.0.0.1 --directory ~/Documents/infoex/dashboard
```

The address leads straight to a day: `#<operation>/<date>/<view>`, for example `#glacier_n/2025-12-23/avalanches`.

| Operation | Name in the address |
|---|---|
| Rogers Pass | `glacier_n` |
| Banff | `banff_n` |
| Whistler Blackcomb | `blackcomb` |
| Mike Wiegele | `mike_wieg` |

!!! warning "Confidential data"
    InfoEx data must not be published. This dashboard stays on the Mac: `--bind 127.0.0.1` keeps it closed to other
    computers on the network.

## Where is what

| What | Current season | Rerun 2025/26 |
|---|---|---|
| Results per node | `~/awsome/awsomebc_v1_base/<node>/` | `~/awsome/hist2526_base/<node>/` (Whistler grid: `/Volumes/hist2526_grid/`) |
| Weather input | `~/awsome/awsomebc_v1_data/cache/` | `~/awsome/hist2526_data/cache/` |
| Run logs | `~/awsome/awsomebc_v1_data/logs/` | `~/awsome/hist2526_data/logs/` |

In each results folder:

| File | Content |
|---|---|
| `xsnowpack.zarr` | The full profiles as an xsnow dataset: **start here for analysis** |
| `avapro/` | Avalanche problems |
| `simplified.zarr` | Reduced data for the dashboard charts |
| `geojson/` | Dashboard maps |

| Related project | Folder |
|---|---|
| Grid comparison (paper 1) | `~/Documents/Projects_PhD/grid_config_validation/` |
| AvAPro v3 | `~/Documents/Projects_PhD/avapro_jul26/` |
| InfoEx tools and data | `~/Documents/infoex/` (validation dashboard: `dashboard/`) |

## Watch out

- **A new run overwrites the node's results.** Copy the node's folder first if you need the old ones.
- **Run grid nodes one at a time.** Docker has 8 GB of memory.
- **Local and AWS results are not identical.** For `mwhs_hex` they matched until 4 Nov, then the local run had about 5 cm
  more snow. The cause is not confirmed, and no other node has been compared.
- **SNOWPACK is not the same build** as on AWS. atoolchain and xsnow in `awsomebc_v1` are pinned to the AWS versions of
  3 Nov.
