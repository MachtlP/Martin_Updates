# I. Overview

<p class="updated">Last updated: 22 Dec 2026</p>

What we are doing with AWSOME and xsnow in British Columbia, and where the research stands. Written as Martin's own
overview and for exchange with the supervisor.

**In short:** the model chain runs every day for four operations. The research question is how the choice of
simulation grid changes the simulated snowpack, its stability and the avalanche problems.

## Where we are

| Part | Status | Next |
|---|---|---|
| Daily operation 2026/27 | **Running** for 4 operations × grid, hexagons and stations | Keep stable |
| AvAPro v3 (avalanche problems on xsnow) | **Running** daily, experimental | Validate against InfoEx; settle the natural / triggered rules |
| Rerun of season 2025/26 | **In progress:** hexagons and Whistler grid done, Rogers Pass grid without AvAPro | AvAPro for Rogers Pass, Banff and MWHS grids, single points |
| InfoEx validation tables 2025/26 | **Built** for all 4 operations | Convert to xsnow form |
| Paper 1 analyses | **Not started** | Analysis code, then A1–A8 in January |

Details and milestones: [III. Workplan Grid Comparison](workplan-grid-comparison.md).

## Dashboards in operational mode

| Dashboard | Shows | Use it for |
|---|---|---|
| [snowpackbc.com](https://snowpackbc.com) | All four operations, all configurations | The main site |
| [dev.snowpackbc.com](https://dev.snowpackbc.com) | As the main site, plus the Banff regions view | New features are tried here first |
| [banff.snowpackbc.com](https://banff.snowpackbc.com) | Banff only | Area site |
| [mwhs.snowpackbc.com](https://mwhs.snowpackbc.com) | Mike Wiegele Heliskiing only | Area site |
| [whistler.snowpackbc.com](https://whistler.snowpackbc.com) | Whistler only | Area site |

The three area sites still show the older avalanche problem panel. The local dashboards, including
the InfoEx validation dashboard, are on [II. Local Research Mode](local-research.md).

## Documentation

| Site | Content |
|---|---|
| [User Guide](https://machtlp.github.io/AWSOME_BC_Docs/) | How to read the dashboard, how it is made, known issues and what's new |
| [Infrastructure](https://machtlp.github.io/AWSOMEBC_Infrastructure/) | The tool chain for modellers: weather input, SNOWPACK, xsnow |
| [Infrastructure: AvAPro](https://machtlp.github.io/AWSOMEBC_Infrastructure/avapro/) | Avalanche problem detection, method and status |
| [Infrastructure: Observations & Assessments](https://machtlp.github.io/AWSOMEBC_Infrastructure/observations/) | InfoEx data, Avalanche Canada forecasts and the validation design |
| [xsnow](https://xsnow.avacollabra.org/stable/) | The Python package for snowpack data |

## How it fits together

```mermaid
flowchart LR
    W[HRDPS and station weather] --> S[SNOWPACK]
    S --> X[(xsnow store)]
    X --> A[AvAPro v3]
    X --> D[Dashboards]
    A --> D
    X --> P1[Paper 1<br>stability by configuration]
    A --> P2[Paper 2<br>avalanche problems]
    I[InfoEx 2025/26] --> P1
    I --> P2
```

<p class="fig-caption">The same chain feeds the daily dashboards (season 2026/27, on AWS) and the research (season
2025/26, run locally).</p>
