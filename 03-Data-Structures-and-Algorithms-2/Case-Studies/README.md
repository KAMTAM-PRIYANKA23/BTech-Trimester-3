<div align="center">

# Data Structures & Algorithms — Case Studies

### From Computational Analysis to Algorithm Implementation

**B.Tech CSIT | Trimester 3 | KLH University**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Case Studies](https://img.shields.io/badge/Case_Studies-6-2563EB?style=for-the-badge)
![Execution](https://img.shields.io/badge/Execution-6%2F6_Passed-16A34A?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=java" alt="Java" />

[Portfolio](../../README.md) •
[Subject](../README.md) •
[Case Study Index](#case-study-index) •
[Getting Started](#getting-started) •
[Results](#verification-summary)

</div>

---

## Overview

This collection contains six Java-based case studies developed
as part of Data Structures and Algorithms - 2.

Each case study connects an algorithmic concept with a
computational problem, focusing on efficiency, scalability,
correctness or optimization.

The first three programs explore analytical models of data
structures, while the remaining three implement algorithms
for graph traversal, sorting and dynamic programming.

Each case study is accompanied by its original academic report.

## Case Study Index

| CO | Topic | Source Code | Academic Report |
|:---:|---|---|---|
| [CO1](#co1--binary-search-tree-vs-avl-tree) | BST vs AVL Tree | [Java](./Set1CO1.java) | [Report](./Set1CO1.docx) |
| [CO2](#co2--b-tree-indexing) | B+ Tree Indexing | [Java](./Set1CO2.java) | [Report](./Set1CO2.docx) |
| [CO3](#co3--disjoint-set-union) | Disjoint Set Union | [Java](./Set1CO3.java) | [Report](./Set1CO3.docx) |
| [CO4](#co4--bellman-ford-algorithm) | Bellman-Ford | [Java](./Set1CO4.java) | [Report](./Set1CO4.docx) |
| [CO5](#co5--stable-counting-sort) | Counting Sort | [Java](./Set1CO5.java) | [Report](./Set1CO5.docx) |
| [CO6](#co6--01-knapsack) | 0/1 Knapsack | [Java](./Set1CO6.java) | [Report](./Set1CO6.docx) |

---

## CO1 — Binary Search Tree vs AVL Tree

![Approach](https://img.shields.io/badge/Approach-Analytical-2563EB?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

A high-volume messaging system requires efficient search
operations while processing a continuous stream of records.

The case study compares an unbalanced binary search tree
with a height-balanced AVL tree.

### Input Parameters

| Parameter | Value |
|---|---:|
| Messages per second | 5,000 |
| Duration | 3,600 seconds |
| Total messages | 18,000,000 |
| Assumed latency per node | 200 nanoseconds |
| Service-level latency target | 500 microseconds |

### Computational Approach

- Model the worst-case height of a right-skewed BST.
- Estimate the height of an AVL tree.
- Calculate lookup latency using the assumed per-node cost.
- Compare both estimates against the latency target.

### Structural Comparison

```mermaid
flowchart LR
    subgraph BST["Right-Skewed BST"]
        A["10"] --> B["20"]
        B --> C["30"]
        C --> D["40"]
    end

    subgraph AVL["Balanced AVL Tree"]
        E["20"] --> F["10"]
        E --> G["30"]
        G --> H["40"]
    end

    classDef node fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    class A,B,C,D,E,F,G,H node
```

The diagram is an illustrative example of the difference
between skewed and balanced tree structures.

### Observed Results

| Metric | Plain BST | AVL Tree |
|---|---:|---:|
| Estimated height | 18,000,000 | 35 |
| Estimated lookup latency | 3.6 seconds | 7 microseconds |
| Meets latency target | No | Yes |
| Worst-case lookup complexity | O(n) | O(log n) |

The analytical model illustrates the importance of tree
balancing in large-scale search operations.

The program calculates theoretical estimates rather than
constructing and benchmarking millions of tree nodes.

[View Java Program](./Set1CO1.java) •
[View Academic Report](./Set1CO1.docx)

---

## CO2 — B+ Tree Indexing

![Approach](https://img.shields.io/badge/Approach-Analytical-2563EB?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

Large database indexes must minimize disk page accesses
while supporting efficient record retrieval.

This case study estimates the structure and lookup cost
of a B+ tree index.

### Input Parameters

| Parameter | Value |
|---|---:|
| Number of records | 500,000,000 |
| Page size | 4,096 bytes |
| Key size | 64 bytes |
| Payload size | 100 bytes |
| Pointer size | 8 bytes |
| Assumed cached levels | 3 |

### Computational Approach

- Estimate the number of records stored in each leaf page.
- Calculate the internal-node fanout.
- Estimate the height of the index.
- Calculate the remaining page reads after accounting
  for cached levels.

### Conceptual B+ Tree Structure

```mermaid
flowchart TD
    A["Root Index"]
    A --> B["Internal Index"]
    A --> C["Internal Index"]

    B --> D["Leaf Page 1"]
    B --> E["Leaf Page 2"]
    C --> F["Leaf Page 3"]
    C --> G["Leaf Page 4"]

    D -.-> E
    E -.-> F
    F -.-> G

    classDef index fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef leaf fill:#0f766e,color:#ffffff,stroke:#5eead4

    class A,B,C index
    class D,E,F,G leaf
```

### Observed Results

| Metric | Calculated Value |
|---|---:|
| Leaf fanout | 24 |
| Internal fanout | 56 |
| Estimated tree height | 6 |
| Estimated point lookup cost | 3 page reads |

The result demonstrates how high fanout and cached index
levels can reduce the number of disk accesses.

These values are based on a simplified storage model.
The program does not implement a complete B+ tree or
measure actual database performance.

[View Java Program](./Set1CO2.java) •
[View Academic Report](./Set1CO2.docx)

---

## CO3 — Disjoint Set Union

![Approach](https://img.shields.io/badge/Approach-Analytical-2563EB?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

A network of connected channels requires efficient
connectivity analysis and identification of its largest
connected component.

The case study explores the computational efficiency of
Disjoint Set Union (DSU), also known as Union-Find.

### Input Parameters

| Parameter | Value |
|---|---:|
| Channels | 12,000 |
| Connections | 240,000 |
| Assumed find operations per edge | 2 |
| Assumed inverse Ackermann factor | 4 |

### Concepts Explored

- Union and Find operations.
- Path compression.
- Union by size.
- Connected component tracking.
- Amortized computational complexity.

### Observed Results

| Metric | Calculated Value |
|---|---:|
| Find operations | 480,000 |
| Approximate pointer hops | 1,920,000 |
| Edge-processing complexity | O(E * alpha(V)) |

The program also describes maintaining a size array,
updating component sizes during union operations and
tracking the largest component.

This case study estimates computational work rather
than implementing a complete Union-Find data structure.

[View Java Program](./Set1CO3.java) •
[View Academic Report](./Set1CO3.docx)

---

## CO4 — Bellman-Ford Algorithm

![Approach](https://img.shields.io/badge/Approach-Implementation-6366F1?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

Determine the shortest distances from a source vertex
in a weighted directed graph that may contain negative
edge weights.

### Implementation

The Java program implements Bellman-Ford using repeated
edge relaxation and includes detection of reachable
negative-weight cycles.

```mermaid
flowchart TD
    A["Initialize Source Distance"]
    B["Relax All Edges"]
    C{"Completed V - 1 Passes?"}
    D{"Further Relaxation Possible?"}
    E["Report Negative Cycle"]
    F["Display Shortest Distances"]

    A --> B --> C
    C -->|No| B
    C -->|Yes| D
    D -->|Yes| E
    D -->|No| F

    classDef process fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef decision fill:#92400e,color:#ffffff,stroke:#fbbf24
    classDef result fill:#166534,color:#ffffff,stroke:#86efac

    class A,B process
    class C,D decision
    class E,F result
```

### Test Configuration

| Parameter | Value |
|---|---:|
| Vertices | 7 |
| Directed edges | 11 |
| Source vertex | 0 |

### Observed Output

```text
Shortest Distances:
0 8 5 15 12 9 9
```

| Vertex | Shortest Distance |
|:---:|---:|
| 0 | 0 |
| 1 | 8 |
| 2 | 5 |
| 3 | 15 |
| 4 | 12 |
| 5 | 9 |
| 6 | 9 |

**Time complexity:** O(VE)

**Auxiliary space complexity:** O(V), excluding graph storage.

The tested graph produced shortest-distance results.
The negative-cycle detection branch was not separately tested.

[View Java Program](./Set1CO4.java) •
[View Academic Report](./Set1CO4.docx)

---

## CO5 — Stable Counting Sort

![Approach](https://img.shields.io/badge/Approach-Implementation-6366F1?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

Organize cricket delivery records according to their over
numbers while preserving the original relative order of
records belonging to the same over.

### Input Records

```text
(2,4)
(1,1)
(3,6)
(1,5)
```

Each pair represents an over number and a ball number.

### Computational Approach

- Count occurrences of each over number.
- Calculate cumulative positions.
- Traverse the original records in reverse order.
- Place each record into its corresponding output position.

### Observed Output

```text
(1,1)
(1,5)
(2,4)
(3,6)
```

The records are sorted by over number. Records with equal
over numbers retain their original relative ordering.

The algorithm does not independently sort by ball number.

**Time complexity:** O(n + K)

**Auxiliary space complexity:** O(n + K)

Here, n is the number of records and K represents the
bounded range of sorting keys.

[View Java Program](./Set1CO5.java) •
[View Academic Report](./Set1CO5.docx)

---

## CO6 — 0/1 Knapsack

![Approach](https://img.shields.io/badge/Approach-Dynamic_Programming-6366F1?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-Passed-16A34A?style=flat-square)

**Problem context**

Select a subset of available items to maximize total value
without exceeding a specified capacity.

Each item can be selected at most once.

### Input Data

| Item | Weight | Value |
|:---:|---:|---:|
| 1 | 5 | 40 |
| 2 | 8 | 50 |
| 3 | 3 | 20 |
| 4 | 10 | 70 |
| 5 | 4 | 30 |
| 6 | 6 | 35 |
| 7 | 7 | 45 |
| 8 | 2 | 15 |

**Maximum capacity:** 24 units.

### Dynamic Programming Approach

The program uses a two-dimensional dynamic programming
table to evaluate the include-or-exclude decision for
each item and available capacity.

```text
If weight[i] > capacity:

    dp[i][capacity] = dp[i-1][capacity]

Otherwise:

    dp[i][capacity] = max(
        dp[i-1][capacity],
        value[i] + dp[i-1][capacity - weight[i]]
    )
```

The selected items are reconstructed from the completed
dynamic programming table.

### Observed Output

```text
[1, 3, 4, 5, 8]
```

### Selected Items

| Item | Weight | Value |
|:---:|---:|---:|
| 1 | 5 | 40 |
| 3 | 3 | 20 |
| 4 | 10 | 70 |
| 5 | 4 | 30 |
| 8 | 2 | 15 |
| **Total** | **24** | **175** |

The selected items satisfy the capacity constraint.

The total weight and value shown above are calculated
from the returned item indices and the original input data.

**Time complexity:** O(nW)

**Auxiliary space complexity:** O(nW)

Here, n is the number of items and W is the maximum capacity.

[View Java Program](./Set1CO6.java) •
[View Academic Report](./Set1CO6.docx)

---

## Complexity Summary

| CO | Algorithm or Data Structure | Time Complexity |
|:---:|---|---|
| CO1 | Unbalanced BST lookup | O(n) worst case |
| CO1 | AVL tree lookup | O(log n) |
| CO2 | B+ tree lookup | O(log n) |
| CO3 | Optimized DSU edge processing | O(E * alpha(V)) |
| CO4 | Bellman-Ford | O(VE) |
| CO5 | Counting Sort | O(n + K) |
| CO6 | 0/1 Knapsack | O(nW) |

The complexity descriptions for CO1-CO3 refer to the
underlying theoretical data structures, not the runtime
complexity of the analytical Java programs themselves.

## Getting Started

### Prerequisites

- Java Development Kit (JDK).
- Terminal or command prompt.
- No external Java libraries are required.

### Compile an Individual Case Study

Open a terminal in this directory.

```bash
javac Set1CO1.java
java Set1CO1
```

Replace the filename and class name to execute another
case study.

### Compile All Case Studies

```bash
javac Set1CO1.java Set1CO2.java Set1CO3.java Set1CO4.java Set1CO5.java Set1CO6.java
```

### Execute All Programs

```bash
java Set1CO1
java Set1CO2
java Set1CO3
java Set1CO4
java Set1CO5
java Set1CO6
```

Generated Java class files are excluded from version
control through the repository's root .gitignore.

## Verification Summary

| Case Study | Compilation | Execution |
|---|:---:|:---:|
| CO1 - BST vs AVL | Passed | Passed |
| CO2 - B+ Tree | Passed | Passed |
| CO3 - Disjoint Set Union | Passed | Passed |
| CO4 - Bellman-Ford | Passed | Passed |
| CO5 - Counting Sort | Passed | Passed |
| CO6 - 0/1 Knapsack | Passed | Passed |

All six programs were compiled and executed successfully.

The verification confirms successful execution of the
provided examples. It does not represent exhaustive
correctness testing across all possible inputs.

## Learning Resources

- [Java Learning Resources](https://dev.java/learn/)
- [VisuAlgo](https://visualgo.net/en)
- [Princeton Algorithms](https://algs4.cs.princeton.edu/home/)
- [Disjoint Set Union](https://cp-algorithms.com/data_structures/disjoint_set_union.html)
- [Bellman-Ford Algorithm](https://cp-algorithms.com/graph/bellman_ford.html)
- [Knapsack Problem](https://cp-algorithms.com/dynamic_programming/knapsack.html)

## Scope

These case studies are academic implementations and
analytical exercises designed to strengthen understanding
of data structures, algorithmic efficiency and computational
problem-solving.

The original Java programs and supporting academic reports
have been preserved without modification.

---

<div align="center">

**Data Structures and Algorithms - 2 | Case Studies**

B.Tech CSIT | Trimester 3 | KLH University

[Back to Subject](../README.md) •
[Back to Portfolio](../../README.md) •
[Case Study Index](#case-study-index)

</div>
