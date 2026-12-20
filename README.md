# Critical Path Analysis for Software Projects

**Ali Arman** · BSc in Computer Science and Technology · Weifang University of Science and Technology

[Read the revised thesis (PDF)](./Ali-Arman-CPM-Thesis-Revised.pdf) · [View the Python code](./code/cpa.py) · [Download the original slides](./Final%20Presentation%20slides.pptx)

How much would a three-day delay in testing affect a software release? In the six-activity example from my thesis, **the project would finish on day 73 instead of day 70**. Testing has no spare time in the schedule, so the entire delay carries through to integration and deployment.

This Python program uses the Critical Path Method (CPM) to calculate when each activity can start and finish. It highlights the activities that determine the project completion date. The example uses a hypothetical project with fixed durations. Time-series forecasting is a proposed extension.

## The 70-day schedule

The arrows show which activities must finish before another can start. For example, Development needs both Requirements and Design. Requirements finishes on day 5, but Development must wait until Design finishes on day 15.

```mermaid
flowchart LR
    R["Requirements<br/>5 days"] --> D["Design<br/>10 days"]
    R --> V["Development<br/>20 days"]
    D --> V
    D --> T["Testing<br/>15 days"]
    V --> T
    V --> I["Integration<br/>8 days"]
    T --> I
    T --> P["Deployment<br/>12 days"]
    I --> P
```

The critical path runs through all six activities in the order shown below. Time starts at day 0. **Total float** is the number of days an activity can slip without delaying the project.

| Activity | Days | Predecessors | Earliest start | Earliest finish | Total float |
|---|---:|---|---:|---:|---:|
| Requirements | 5 | None | 0 | 5 | 0 |
| Design | 10 | Requirements | 5 | 15 | 0 |
| Development | 20 | Requirements,Design | 15 | 35 | 0 |
| Testing | 15 | Design,Development | 35 | 50 | 0 |
| Integration | 8 | Development,Testing | 50 | 58 | 0 |
| Deployment | 12 | Testing,Integration | 58 | 70 | 0 |

## Run the example

Use Python 3 in a local environment that can open a Matplotlib window. From a terminal, run the following commands.

```bash
git clone https://github.com/aliarman78/time-series-critical-path-analysis.git
cd time-series-critical-path-analysis
python -m pip install pandas networkx matplotlib
python code/cpa.py
```

1. Enter the activity name, duration in whole days and predecessors for each row in the table.
2. For Requirements, press **Enter** at the dependencies prompt. Leave the field empty instead of typing `None`.
3. Match the spelling and capitalisation of each task name. Separate multiple predecessors with commas **without spaces**, as in `Design,Development`.
4. After Deployment, press **Enter** at the next task-name prompt to draw the network.

<details>
<summary>Copy the complete input for the six activities</summary>

Paste the following lines into the running program. Preserve the blank line after the first duration. Press **Enter** again if the program is waiting for another task name.

```text
Requirements
5

Design
10
Requirements
Development
20
Requirements,Design
Testing
15
Design,Development
Integration
8
Development,Testing
Deployment
12
Testing,Integration

```

</details>

The program opens a circular network diagram. Red nodes are critical and light blue nodes have spare time. All six nodes should be red in this example. Each arrow label gives the **late finish (LF)** and duration of the activity it points to. Look for `LF: 70` on the arrows entering Deployment. The table above summarises the calculations for reference.

### Try a delay

Run the program again and change only the duration of Testing from 15 to 18 days. Compare the resulting schedule with the baseline.

| Milestone | Original schedule | Longer testing |
|---|---:|---:|
| Integration starts | Day 50 | Day 53 |
| Deployment starts | Day 58 | Day 61 |
| Deployment finishes | Day 70 | Day 73 |

## How the calculation works

- **Build the network.** pandas organises the task records. NetworkX represents activities as nodes and dependencies as directed edges. Dependencies must contain no cycles.
- **Forward pass.** Process tasks in topological order. Each task starts when its last predecessor finishes. Adding its duration gives its earliest finish.
- **Backward pass.** Work backwards from the final activity. Each predecessor must finish by the earliest late start among its successors.
- **Identify critical activities.** Subtract early finish from late finish to obtain total float. Matplotlib highlights activities with zero float.

## Assumptions and limits

The calculation assumes sufficient resources and no waiting period between dependent activities. The current script works best with **one final activity**, such as Deployment. It sets each terminal activity’s late finish to its own early finish. With multiple endpoints, this can incorrectly mark a shorter branch as critical.

The thesis discusses using historical task durations to update estimates over time. The current program uses durations supplied by the user. A future evaluation could compare forecast-based schedules with the fixed-duration baseline on completed projects.
