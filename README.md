# Critical Path Analysis with Time-Series Data

**Ali Arman** · Undergraduate thesis · Computer Science and Technology · Weifang University of Science and Technology

[Thesis (Word)](./Thesis_Fianl_V3.0.docx) · [Presentation (PowerPoint)](./Final%20Presentation%20slides.pptx) · [Python source](./code/)

Which tasks can slip without delaying a project? This Python project models dependencies between tasks, calculates scheduling flexibility, and highlights critical tasks in red.

The thesis explores how changes in task durations over time affect a project schedule. The example below uses two sets of duration estimates to illustrate how the critical path can shift.

## Worked example

Suppose a team has to prepare a data collection plan, collect observations, write analysis code, and then analyze the results. Collection and coding can run in parallel.

```mermaid
flowchart LR
    A["A · Plan (2 days)"] --> B["B · Collect data (5 days)"]
    A --> C["C · Write code (3 days)"]
    B --> D["D · Analyze (1 day)"]
    C --> D
    classDef critical fill:#ffebeb,stroke:#c83838,color:#701818,stroke-width:2px
    class A,B,D critical
```

| Task | Depends on | Duration | Early start | Early finish | Late start | Late finish | Float |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A · Plan | — | 2 | 0 | 2 | 0 | 2 | 0 |
| B · Collect data | A | 5 | 2 | 7 | 2 | 7 | 0 |
| C · Write code | A | 3 | 2 | 5 | 4 | 7 | 2 |
| D · Analyze | B, C | 1 | 7 | 8 | 7 | 8 | 0 |

All times are in days, starting at day 0. The critical path is **A → B → D**. The project takes **8 days**, and coding can start up to 2 days later without delaying analysis.

If the coding estimate increases from 3 to 6 days, the critical path switches to **A → C → D**. The project now takes **9 days**. The first two extra days use the available float, and the third extends the schedule.

These are illustrative calculations using sample tasks.

## How the calculation works

1. Represent tasks as nodes and dependencies as directed edges in a NetworkX graph. The dependencies must be acyclic.
2. Visit tasks in topological order. Each task starts as soon as all its predecessors have finished.
3. Work backward from the project finish to find the latest time each task can finish without delaying the project.
4. Compute total float as **late finish − early finish**. Tasks with zero float are critical.
5. Visualize the schedule with NetworkX and Matplotlib, highlighting critical tasks in red.

## Try it locally

Clone the repository and install the libraries used for graph analysis and visualization with Python 3.

```bash
git clone https://github.com/aliarman78/time-series-critical-path-analysis.git
cd time-series-critical-path-analysis
python -m pip install networkx matplotlib
```

Open the [code folder](./code/) and run the interactive Python script from a terminal. Enter each task's name, duration, and predecessors when prompted. Use the same time unit for every task. To explore the example above, run it twice and change only the duration of task C.

## Scope

The calculation assumes that each task can start once its predecessors finish and that parallel tasks have the resources they need. If two tasks require the same person or equipment, the actual project can take longer.
