# Energy-Efficient CPU Scheduling

A C++ Operating Systems project that simulates four CPU scheduling
algorithms and reports process scheduling metrics alongside an estimated
energy-consumption value.

## Project Overview

The program accepts process details such as arrival time, burst time,
and energy-consumption rate. It then runs the scheduling algorithm
selected by the user and displays:

-   A Gantt chart showing the execution order
-   Completion Time (CT)
-   Turnaround Time (TAT)
-   Waiting Time (WT)
-   Response Time (RT)
-   Energy used by each process
-   Average waiting, turnaround, and response times
-   Total estimated energy consumption

## Scheduling Algorithms

Choose one of the following options when the program runs:

1.  **First Come, First Served (FCFS):** Processes are executed in
    arrival-time order.
2.  **Shortest Job First (SJF):** Non-preemptive scheduling; among the
    arrived processes, the process with the smallest burst time is
    selected.
3.  **Priority Scheduling:** Non-preemptive scheduling; among the
    arrived processes, the process with the smallest numerical priority
    value is selected.
4.  **Round Robin (RR):** Each process receives CPU time up to the
    entered time quantum. A process that is not finished is placed back
    in the ready queue.

## Metrics and Formulas

  Metric                  Formula
  ----------------------- ----------------------------------------
  Completion Time (CT)    Time at which the process finishes
  Turnaround Time (TAT)   `CT - Arrival Time`
  Waiting Time (WT)       `TAT - Burst Time`
  Response Time (RT)      `First CPU Start Time - Arrival Time`
  Estimated Energy Used   `Burst Time × Energy Consumption Rate`

The program adds the estimated energy used by all processes to calculate
total energy consumption.

**Note:** Energy is estimated using the rate entered for each process.
The current implementation does not dynamically change CPU frequency,
voltage, or power states, and it does not automatically optimize the
energy rate. Therefore, this is an energy-consumption
simulation/estimation, not a hardware power measurement.

## Requirements

-   A C++ compiler such as GCC or MinGW
-   C++11 or later
-   A terminal or command prompt

## How to Compile and Run

Save the source code in a file named `main.cpp`.

### Linux / macOS

``` bash
g++ -std=c++11 main.cpp -o cpu_scheduling
./cpu_scheduling
```

### Windows (MinGW)

``` bash
g++ -std=c++11 main.cpp -o cpu_scheduling.exe
cpu_scheduling.exe
```

You can also compile and run the program using an IDE such as Visual
Studio Code, Code::Blocks, or Dev-C++ with a configured C++ compiler.

## How to Use

1.  Run the compiled program.
2.  Select an algorithm by entering `1`, `2`, `3`, or `4`.
3.  Enter the number of processes.
4.  For each process, enter its arrival time and burst time.
5.  For Priority Scheduling, also enter its priority value. A smaller
    number represents a higher priority.
6.  Enter the energy-consumption rate for each process.
7.  For Round Robin, enter the time quantum when prompted.
8.  Review the Gantt chart and final metrics table.

## Input Fields

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  Process ID (PID)                    Assigned automatically by the
                                      program

  Arrival Time (AT)                   Time at which the process enters
                                      the ready queue

  Burst Time (BT)                     CPU time required by the process

  Priority                            Scheduling priority; requested only
                                      for Priority Scheduling

  Energy Consumption Rate             User-provided rate used in the
                                      energy estimate

  Time Quantum                        Maximum CPU time per turn in Round
                                      Robin
  -----------------------------------------------------------------------

## Output

The program displays a Gantt chart followed by a table containing each
process's AT, BT, CT, TAT, WT, RT, and estimated energy use. It then
prints the average waiting time, average turnaround time, average
response time, and total estimated energy used.

## Repository Structure

``` text
Energy-Efficient-CPU-Scheduling/
├── main.cpp
└── README.md
```

If your source file has a different name or is stored in a folder,
update the compile command accordingly.

## Current Implementation Notes

-   FCFS, SJF, and Priority Scheduling are implemented as non-preemptive
    algorithms.
-   Round Robin is implemented using a ready queue and a user-entered
    time quantum.
-   SJF and Priority Scheduling select only from processes that have
    arrived and are not yet completed.
-   The Gantt chart records process execution segments and their
    completion boundaries.
-   The energy calculation is based on the process burst time and the
    user-entered energy rate.

## Possible Future Improvements

-   Add input validation for the number of processes, burst times,
    energy rates, and time quantum.
-   Handle CPU idle periods explicitly in the Gantt chart.
-   Improve Round Robin handling when the first process arrives after
    time zero.
-   Add preemptive SJF and preemptive Priority Scheduling.
-   Compare estimated energy consumption across algorithms using the
    same process workload.
-   Add dynamic power states or frequency scaling to model energy-saving
    decisions more realistically.
-   Export results and comparison charts to CSV or graphical reports.

## Project Purpose

This project demonstrates how CPU scheduling policies affect process
execution order and performance metrics, while also introducing a simple
energy-consumption estimate. It is intended for learning and simulation
in an Operating Systems course.
energy-consumption estimate. It is intended for learning and simulation
in an Operating Systems course.
