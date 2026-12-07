<div align="center">

# Warehouse Robot Task Scheduler — Core Modules

**Modular Python Implementation**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Modular-6366F1?style=for-the-badge)

[Project](../README.md) •
[Subject](../../README.md) •
[Portfolio](../../../README.md)

</div>

---

## Overview

This directory contains the core computational modules of
the Warehouse Robot Task Scheduler.

Each module focuses on a specific artificial intelligence
concept, allowing the simulation to be studied independently
or as an integrated system.

The warehouse environment provides a shared representation
of robots, tasks, positions and operational constraints.

## Module Directory

| File | Course Outcome | Responsibility |
|---|:---:|---|
| [co1_environment.py](./co1_environment.py) | CO1 | Environment and state representation |
| [co2_search.py](./co2_search.py) | CO2 | Search and path planning |
| [co3_csp.py](./co3_csp.py) | CO3 | Constraint-based task scheduling |
| [co4_utility.py](./co4_utility.py) | CO4 | Utility and multi-agent decisions |
| [co5_probabilistic.py](./co5_probabilistic.py) | CO5 | Bayesian reasoning and sensor uncertainty |
| [co6_hybrid.py](./co6_hybrid.py) | CO6 | Integrated reasoning pipeline |
| [grid_display.py](./grid_display.py) | Supporting | Console visualization and customization |
| [__init__.py](./__init__.py) | Supporting | Python package initialization |

## Module Architecture

```mermaid
flowchart TD
    MAIN["main.py"]
    ENV["CO1 - Environment"]
    SEARCH["CO2 - Search"]
    CSP["CO3 - Scheduling"]
    UTILITY["CO4 - Utility"]
    PROB["CO5 - Probability"]
    HYBRID["CO6 - Hybrid System"]
    GRID["Grid Display"]

    MAIN --> ENV
    MAIN --> SEARCH
    MAIN --> CSP
    MAIN --> UTILITY
    MAIN --> PROB
    MAIN --> HYBRID
    MAIN --> GRID

    ENV --> SEARCH
    ENV --> CSP
    ENV --> UTILITY
    ENV --> PROB
    ENV --> GRID

    SEARCH --> HYBRID
    CSP --> HYBRID
    UTILITY --> HYBRID
    PROB --> HYBRID

    classDef entry fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef base fill:#0f766e,color:#ffffff,stroke:#5eead4
    classDef module fill:#4338ca,color:#ffffff,stroke:#a5b4fc
    classDef hybrid fill:#92400e,color:#ffffff,stroke:#fbbf24

    class MAIN entry
    class ENV base
    class SEARCH,CSP,UTILITY,PROB,GRID module
    class HYBRID hybrid
```

The diagram illustrates conceptual module relationships
and the application's entry point.

## Module Descriptions

### CO1 — Environment and State Representation

**Source:** [co1_environment.py](./co1_environment.py)

Provides the foundational representation of the warehouse
and its intelligent agents.

Key concepts:

- PEAS framework.
- Robot, task and position modelling.
- Warehouse state representation.
- Valid movement and obstacle checks.
- Graph-based environment representation.
- Structured reasoning traces.

This module establishes the environment used by the
subsequent computational techniques.

### CO2 — Search Algorithms

**Source:** [co2_search.py](./co2_search.py)

Implements classical search algorithms for navigating
the warehouse grid.

| Algorithm | Search Strategy |
|---|---|
| BFS | Breadth-first exploration |
| DFS | Depth-first exploration |
| UCS | Lowest accumulated path cost |
| A* | Path cost combined with Manhattan distance |

The module compares path cost, expanded nodes,
execution time and approximate memory requirements.

### CO3 — Constraint Satisfaction

**Source:** [co3_csp.py](./co3_csp.py)

Represents robot-task allocation as a constraint
satisfaction problem.

Techniques explored:

- Backtracking search.
- Minimum Remaining Values (MRV).
- Least Constraining Value (LCV).
- Forward checking.
- Battery-based assignment feasibility.
- Exclusive robot-task assignment.

The scheduling model uses simplified operational
constraints suitable for an academic simulation.

### CO4 — Utility and Multi-Agent Decisions

**Source:** [co4_utility.py](./co4_utility.py)

Evaluates robot-task suitability through weighted
utility functions.

| Factor | Weight |
|---|---:|
| Battery availability | 30% |
| Proximity | 40% |
| Estimated cost | 10% |
| Task priority | 20% |

The module also demonstrates narrow-aisle conflict
resolution and simplified multi-agent decision scenarios.

### CO5 — Probabilistic Reasoning

**Source:** [co5_probabilistic.py](./co5_probabilistic.py)

Explores decision-making when sensor observations
are uncertain.

Key concepts:

- Bayes' theorem.
- Prior and posterior probabilities.
- Sensor reliability.
- Sequential probability updates.
- Decision thresholds.

The module demonstrates how observations can change
an agent's estimated probability of encountering an obstacle.

### CO6 — Hybrid AI System

**Source:** [co6_hybrid.py](./co6_hybrid.py)

Combines the preceding computational techniques into
an integrated simulation pipeline.

```mermaid
flowchart TD
    A["Warehouse State"]
    B["Constraint-Based Task Assignment"]
    C["Bayesian Sensor Evaluation"]
    D["A* Path Planning"]
    E["Utility and Conflict Evaluation"]
    F["Results and Reasoning Trace"]

    A --> B --> C --> D --> E --> F

    classDef stage fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef output fill:#166534,color:#ffffff,stroke:#86efac

    class A,B,C,D,E stage
    class F output
```

The pipeline demonstrates the integration of scheduling,
probabilistic evaluation, navigation and decision-making.

Sensor-based rerouting and complete delivery execution
remain areas for further development.

### Grid Visualization

**Source:** [grid_display.py](./grid_display.py)

Provides the console-based interface for visualizing
and customizing the warehouse environment.

Responsibilities include:

- Warehouse grid rendering.
- Robot and task position display.
- Obstacle and delivery-point visualization.
- Battery-level indicators.
- Interactive warehouse configuration.

### Package Initialization

**Source:** [__init__.py](./__init__.py)

Identifies the modules directory as a Python package,
supporting imports from the application entry point.

## Recommended Reading Order

For understanding the implementation, follow this sequence:

1. [Environment and State](./co1_environment.py)
2. [Search Algorithms](./co2_search.py)
3. [Constraint Satisfaction](./co3_csp.py)
4. [Utility and Multi-Agent Decisions](./co4_utility.py)
5. [Probabilistic Reasoning](./co5_probabilistic.py)
6. [Hybrid AI System](./co6_hybrid.py)
7. [Grid Visualization](./grid_display.py)
8. [Application Entry Point](../main.py)

## Running the Modules

The modules are accessed through the project's interactive
menu rather than being treated as separate applications.

From the current modules directory:

```bash
cd ..
python main.py
```

Select options 1 through 6 to explore the corresponding
course outcome.

Refer to the [Project README](../README.md) for complete
execution instructions and experimental results.

## Verification Status

| Area | Status |
|---|---|
| Package imports and application startup | Verified |
| CO2 search algorithms | Runtime verified |
| Grid visualization | Runtime verified |
| CO1 and CO3-CO6 | Further individual runtime testing pending |

The modules form an educational implementation.
Some advanced AI concepts are demonstrated through
simplified models or explanatory examples.

---

<div align="center">

**Warehouse Robot Task Scheduler — Core Modules**

[Back to Project](../README.md) •
[Back to Subject](../../README.md) •
[Back to Portfolio](../../../README.md)

</div>
