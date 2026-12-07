<div align="center">

# Warehouse Robot Task Scheduler

### Intelligent Agents, Search, Scheduling and Decision-Making

**Computational Foundations for Artificial Intelligence**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Domain](https://img.shields.io/badge/Artificial_Intelligence-6366F1?style=for-the-badge)
![Application](https://img.shields.io/badge/Warehouse-Simulation-0891B2?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=python" alt="Python" />

**B.Tech CSIT | Trimester 3 | KLH University**

[Portfolio](../../README.md) •
[Subject](../README.md) •
[Source Modules](./modules/) •
[Getting Started](#getting-started) •
[Results](#experimental-results)

</div>

---

## Project Overview

The Warehouse Robot Task Scheduler is a Python-based simulation
developed to explore how intelligent agents operate within a
warehouse environment.

The project brings together classical search algorithms,
constraint satisfaction, utility-based decision-making and
probabilistic reasoning within a common computational problem.

Robots navigate a warehouse grid containing obstacles, pickup
locations and delivery points. Task allocation considers factors
such as battery availability, task priorities and estimated
travel requirements.

The objective is to understand how different artificial
intelligence techniques contribute to computational
problem-solving and intelligent decision-making.

## Problem Statement

Warehouse automation requires robots to make decisions while
operating under multiple constraints.

The simulation explores the following questions:

- How can a robot find a suitable path around obstacles?
- How can tasks be allocated according to robot capabilities?
- How can competing robots resolve resource conflicts?
- How can uncertain sensor observations influence decisions?
- How can multiple reasoning techniques be combined into
  a single computational pipeline?

## System Architecture

```mermaid
flowchart TD
    A["Interactive Console Interface"]
    B["Warehouse Environment and State"]
    C["Search Algorithms"]
    D["Constraint Satisfaction"]
    E["Utility and Multi-Agent Reasoning"]
    F["Probabilistic Reasoning"]
    G["Hybrid AI System"]
    H["Console Visualization and Results"]

    A --> B
    B --> C
    B --> D
    B --> E
    B --> F

    C --> G
    D --> G
    E --> G
    F --> G

    G --> H
    B --> H

    classDef interface fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef environment fill:#0f766e,color:#ffffff,stroke:#5eead4
    classDef algorithm fill:#4338ca,color:#ffffff,stroke:#a5b4fc
    classDef hybrid fill:#92400e,color:#ffffff,stroke:#fbbf24
    classDef output fill:#166534,color:#ffffff,stroke:#86efac

    class A interface
    class B environment
    class C,D,E,F algorithm
    class G hybrid
    class H output
```

The architecture represents the conceptual relationships
between the modules. Each course outcome can also be
explored independently through the interactive menu.

## Warehouse Environment

The default simulation uses a 5 x 6 warehouse grid.

```text
       C0   C1   C2   C3   C4   C5
      +----+----+----+----+----+----+
 R0   | R1 |    |    | ## |    | T1 |
      +----+----+----+----+----+----+
 R1   |    |    |    | ## |    |    |
      +----+----+----+----+----+----+
 R2   |    | ## |    |    | T2 |    |
      +----+----+----+----+----+----+
 R3   |    |    |    | ## |    |    |
      +----+----+----+----+----+----+
 R4   | R2 |    |    |    |    | D  |
      +----+----+----+----+----+----+
```

| Symbol | Description |
|---|---|
| R1 | Warehouse Robot 1 |
| R2 | Warehouse Robot 2 |
| T1 | Task 1 pickup location |
| T2 | Task 2 pickup location |
| D | Delivery location |
| ## | Obstacle |
| Empty cell | Traversable position |

### Initial Configuration

| Entity | Position | Additional Information |
|---|---|---|
| Robot 1 | (0, 0) | Battery: 85% |
| Robot 2 | (4, 0) | Battery: 60% |
| Task 1 | (0, 5) | Priority: 3 |
| Task 2 | (2, 4) | Priority: 2 |
| Delivery point | (4, 5) | Common destination |

The warehouse configuration can be customized through the
interactive console.

## Course Outcome Mapping

| CO | Focus Area | Implementation |
|:---:|---|---|
| CO1 | Intelligent Agents | PEAS, states and environment modelling |
| CO2 | Search Algorithms | BFS, DFS, UCS and A* |
| CO3 | Constraint Satisfaction | Backtracking, MRV, LCV and forward checking |
| CO4 | Utility and Multi-Agent Reasoning | Weighted utility and conflict resolution |
| CO5 | Probabilistic Reasoning | Bayesian sensor probability updates |
| CO6 | Hybrid AI Systems | Integration of scheduling, reasoning and search |

## Project Modules

| Module | Responsibility |
|---|---|
| [main.py](./main.py) | Interactive menu and application entry point |
| [co1_environment.py](./modules/co1_environment.py) | Warehouse states, agents, positions and environment representation |
| [co2_search.py](./modules/co2_search.py) | Search algorithms and performance comparison |
| [co3_csp.py](./modules/co3_csp.py) | Constraint-based task scheduling |
| [co4_utility.py](./modules/co4_utility.py) | Utility evaluation and multi-agent decisions |
| [co5_probabilistic.py](./modules/co5_probabilistic.py) | Bayesian reasoning and sensor uncertainty |
| [co6_hybrid.py](./modules/co6_hybrid.py) | Integrated reasoning and scheduling pipeline |
| [grid_display.py](./modules/grid_display.py) | Grid visualization and environment customization |
| [__init__.py](./modules/__init__.py) | Python package initialization |

[Explore the Modules Directory](./modules/)

---

## Algorithmic Approach

### CO1 - Intelligent Agents and Environment

The warehouse is represented as a grid-based environment
containing robots, tasks, obstacles and delivery locations.

The module introduces:

- PEAS: Performance, Environment, Actuators and Sensors.
- State and action representation.
- Valid position and movement checks.
- Graph-based environment representation.

### CO2 - Search Algorithms

Four classical search algorithms are implemented to explore
different approaches to warehouse navigation.

| Algorithm | Strategy | Optimality |
|---|---|---|
| BFS | Level-by-level exploration | Optimal for unit-cost movement |
| DFS | Depth-first exploration | Not guaranteed |
| UCS | Lowest accumulated path cost | Optimal for positive movement costs |
| A* | Path cost and heuristic estimate | Optimal under suitable heuristic conditions |

A* uses Manhattan distance as its heuristic:

```text
h(n) = |current_row - goal_row|
     + |current_col - goal_col|

f(n) = g(n) + h(n)
```

For the four-direction, unit-cost grid, Manhattan distance
provides an admissible estimate of the remaining path cost.

### CO3 - Constraint Satisfaction

Task scheduling is represented as a constraint satisfaction
problem involving robots and warehouse tasks.

The implementation explores:

- Backtracking search.
- Minimum Remaining Values (MRV).
- Least Constraining Value (LCV).
- Forward checking.
- Battery-based assignment feasibility.
- Exclusive robot-task assignment.

### CO4 - Utility and Multi-Agent Reasoning

Robot and task suitability is evaluated using a weighted
utility model.

| Utility Factor | Weight |
|---|---:|
| Battery availability | 30% |
| Proximity | 40% |
| Estimated cost | 10% |
| Task priority | 20% |

The module also demonstrates narrow-aisle conflict resolution
and simplified multi-agent decision scenarios.

### CO5 - Probabilistic Reasoning

Bayesian reasoning is used to update the estimated probability
of an obstacle based on sensor observations.

```text
P(Obstacle | Sensor) =
    P(Sensor | Obstacle) x P(Obstacle)
    --------------------------------
              P(Sensor)
```

The module explores sensor reliability, posterior probability
and decision thresholds under uncertainty.

### CO6 - Hybrid AI System

The hybrid module combines multiple computational techniques
within a common reasoning pipeline.

```mermaid
flowchart LR
    A["Warehouse State"]
    B["CSP Task Assignment"]
    C["Bayesian Sensor Evaluation"]
    D["A* Path Planning"]
    E["Utility and Conflict Evaluation"]
    F["Results and Reasoning Trace"]

    A --> B --> C --> D --> E --> F

    classDef stage fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef result fill:#166534,color:#ffffff,stroke:#86efac

    class A,B,C,D,E stage
    class F result
```

The pipeline demonstrates how scheduling, uncertainty
evaluation, navigation and decision-making can be integrated.

## Experimental Results

### Search Algorithm Comparison

The following results were obtained by executing the search
module on the default warehouse configuration.

**Test scenario**

- Starting position: Robot 1 at (0, 0).
- Goal position: Task 1 at (0, 5).
- Grid dimensions: 5 x 6.
- Movement cost: One unit per movement.

| Algorithm | Nodes Expanded | Path Cost | Observed Runtime |
|---|---:|---:|---:|
| BFS | 26 | 9 | 0.979 ms |
| DFS | 22 | 13 | 1.408 ms |
| UCS | 25 | 9 | 1.727 ms |
| A* | 15 | 9 | 1.040 ms |

### Node Expansion Comparison

```text
BFS  | ##########################  26
DFS  | ######################      22
UCS  | #########################   25
A*   | ###############             15
```

In this particular configuration, A* expanded 42.3% fewer
nodes than BFS while achieving the same optimal path cost.

BFS recorded the lowest execution time in this individual
run. Execution time may vary between runs and systems.

### Observed A* Path

```text
(0,0) -> (0,1) -> (0,2) -> (1,2) -> (2,2)
  -> (2,3) -> (2,4) -> (1,4) -> (0,4) -> (0,5)
```

The path contains ten positions and nine movement steps.

These observations describe a single tested configuration
rather than a comprehensive performance benchmark.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core simulation and algorithm implementation |
| Python Standard Library | Data structures, mathematical operations and timing |
| Data Classes | Structured representation of warehouse entities |
| Git and GitHub | Version control and documentation |

## Getting Started

### Prerequisites

- Python 3.8 or later.
- A terminal or command prompt.
- No external Python packages are required.

### Run the Simulation

From the Warehouse Robot Task Scheduler directory:

```bash
python main.py
```

To run without generating Python bytecode cache files:

```bash
python -B main.py
```

### Interactive Menu

| Option | Function |
|:---:|---|
| 1 | CO1 - Environment and State |
| 2 | CO2 - Search Algorithms |
| 3 | CO3 - CSP Task Scheduling |
| 4 | CO4 - Utility and Multi-Agent Decisions |
| 5 | CO5 - Probabilistic Reasoning |
| 6 | CO6 - Hybrid AI System |
| 7 | Customize Warehouse Grid |
| 8 | Show Grid |
| 9 | CO Mapping Summary |
| 0 | Exit |

Select an option to explore the corresponding module.

## Project Structure

```text
Warehouse-Robot-Task-Scheduler/
|
|-- main.py
|-- README.md
|
`-- modules/
    |-- __init__.py
    |-- co1_environment.py
    |-- co2_search.py
    |-- co3_csp.py
    |-- co4_utility.py
    |-- co5_probabilistic.py
    |-- co6_hybrid.py
    |-- grid_display.py
    `-- README.md
```

## Verification Status

| Area | Status |
|---|---|
| Application startup | Verified |
| BFS, DFS, UCS and A* execution | Verified |
| Warehouse grid display | Verified |
| Application exit | Verified |
| Remaining individual CO modules | Further runtime testing pending |
| Comprehensive automated testing | Not performed |

## Scope and Limitations

This project is an educational simulation rather than a
production warehouse management system.

- Battery feasibility is based on simplified estimates.
- Multi-agent conflict handling is demonstrated through
  simplified decision scenarios.
- The simulation does not provide continuous collision-free
  multi-robot trajectory planning.
- Some advanced reasoning techniques are introduced through
  educational explanations rather than complete implementations.
- The hybrid pipeline evaluates sensor uncertainty, but its
  rerouting decision is not fully integrated into path planning.
- The demonstrated hybrid navigation focuses on reaching
  task pickup locations rather than executing a complete
  physical delivery cycle.

## Future Enhancements

- Dynamic obstacle detection and path replanning.
- Complete pickup-to-delivery route execution.
- Collision-aware multi-robot coordination.
- Improved battery consumption and charging models.
- Graphical warehouse visualization.
- Automated algorithm correctness tests.
- Performance evaluation across multiple warehouse configurations.

## Learning Resources

- [Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/)
- [UC Berkeley CS188](https://inst.eecs.berkeley.edu/~cs188/)
- [Python Documentation](https://docs.python.org/3/)
- [Python Data Classes](https://docs.python.org/3/library/dataclasses.html)
- [Python Heap Queue Algorithms](https://docs.python.org/3/library/heapq.html)

---

<div align="center">

**Warehouse Robot Task Scheduler**

Computational Foundations for Artificial Intelligence

B.Tech CSIT | Trimester 3 | KLH University

[Back to Subject](../README.md) •
[Back to Portfolio](../../README.md) •
[Explore Modules](./modules/)

</div>
