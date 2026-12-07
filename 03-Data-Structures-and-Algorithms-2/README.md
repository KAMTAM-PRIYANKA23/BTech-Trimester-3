<div align="center">

# Data Structures and Algorithms - 2

### Advanced Data Structures, Algorithm Design and Complexity Analysis

**B.Tech CSIT | Trimester 3 | KLH University**

![Subject](https://img.shields.io/badge/Subject-DSA--2-2563EB?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Case Studies](https://img.shields.io/badge/Case_Studies-6-6366F1?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=java" alt="Java" />

[Portfolio](../README.md) •
[Case Studies](./Case-Studies/) •
[Course Outcome Mapping](#course-outcome-mapping) •
[Verification](#verification-status)

</div>

---

## Overview

Data Structures and Algorithms - 2 builds upon fundamental
programming and data structure concepts through advanced
algorithmic techniques and computational problem-solving.

The coursework in this directory focuses on understanding
how the choice of a data structure or algorithm influences
computational efficiency, scalability and resource usage.

Through six Java-based case studies, I explored practical
problems involving balanced trees, database indexing,
network connectivity, shortest paths, stable sorting
and optimization using dynamic programming.

## Course Outcome Mapping

The following mapping reflects the six case studies
included in this repository.

| CO | Topic | Technique | Approach |
|:---:|---|---|---|
| CO1 | Binary Search Trees and AVL Trees | Balanced tree analysis | Analytical |
| CO2 | B+ Trees | Database indexing and disk I/O | Analytical |
| CO3 | Disjoint Set Union | Network connectivity analysis | Analytical |
| CO4 | Bellman-Ford Algorithm | Single-source shortest paths | Implementation |
| CO5 | Counting Sort | Stable integer-key sorting | Implementation |
| CO6 | 0/1 Knapsack | Dynamic programming | Implementation |

## Case Studies

Each case study includes a Java program and its corresponding
academic report.

| CO | Case Study | Java Program | Academic Report |
|:---:|---|---|---|
| CO1 | BST vs AVL Tree Performance | [Source](./Case-Studies/Set1CO1.java) | [Report](./Case-Studies/Set1CO1.docx) |
| CO2 | B+ Tree Indexing | [Source](./Case-Studies/Set1CO2.java) | [Report](./Case-Studies/Set1CO2.docx) |
| CO3 | Disjoint Set Union Analysis | [Source](./Case-Studies/Set1CO3.java) | [Report](./Case-Studies/Set1CO3.docx) |
| CO4 | Bellman-Ford Shortest Paths | [Source](./Case-Studies/Set1CO4.java) | [Report](./Case-Studies/Set1CO4.docx) |
| CO5 | Stable Counting Sort | [Source](./Case-Studies/Set1CO5.java) | [Report](./Case-Studies/Set1CO5.docx) |
| CO6 | 0/1 Knapsack Optimization | [Source](./Case-Studies/Set1CO6.java) | [Report](./Case-Studies/Set1CO6.docx) |

[Explore Detailed Case Study Documentation](./Case-Studies/)

---

## Connecting Theory with Practical Problems

```mermaid
flowchart TD
    A["Data Structures and Algorithms - 2"]

    A --> B["Data Structures"]
    A --> C["Algorithm Design"]

    B --> D["BST and AVL Trees"]
    B --> E["B+ Trees"]
    B --> F["Disjoint Set Union"]

    C --> G["Bellman-Ford"]
    C --> H["Counting Sort"]
    C --> I["0/1 Knapsack"]

    D --> J["Performance Analysis"]
    E --> J
    F --> J

    G --> K["Computational Problem-Solving"]
    H --> K
    I --> K

    classDef root fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef category fill:#0f766e,color:#ffffff,stroke:#5eead4
    classDef topic fill:#4338ca,color:#ffffff,stroke:#a5b4fc
    classDef result fill:#166534,color:#ffffff,stroke:#86efac

    class A root
    class B,C category
    class D,E,F,G,H,I topic
    class J,K result
```

## Algorithmic Concepts

| Concept | Complexity | Context |
|---|---|---|
| Unbalanced BST lookup | O(n) worst case | Skewed search trees |
| AVL tree lookup | O(log n) | Balanced search trees |
| B+ tree lookup | O(log n) | Multi-level indexing |
| Optimized DSU | O(alpha(V)) amortized per operation | Path compression and union by size |
| Bellman-Ford | O(VE) | Weighted directed graphs |
| Counting Sort | O(n + K) | Bounded integer keys |
| 0/1 Knapsack | O(nW) | Capacity-constrained optimization |

Here, V represents vertices, E represents edges, K represents
the counting-sort key range, and W represents knapsack capacity.

The first three case studies evaluate theoretical data
structure models. The remaining three implement their
respective algorithms in Java.

## Observed Results

| CO | Verified Program Output |
|:---:|---|
| CO1 | Estimated AVL lookup latency of 7 microseconds |
| CO2 | Estimated B+ tree lookup cost of 3 page reads |
| CO3 | Estimated 1,920,000 pointer hops |
| CO4 | Shortest distances: 0, 8, 5, 15, 12, 9, 9 |
| CO5 | Stable ordering: (1,1), (1,5), (2,4), (3,6) |
| CO6 | Selected items: 1, 3, 4, 5, 8 |

The results for CO1 through CO3 are calculated estimates
under the assumptions defined in the respective programs.
They are not measured hardware or database benchmarks.

## Getting Started

### Prerequisites

- Java Development Kit (JDK).
- A terminal or command prompt.
- No external Java libraries are required.

### Compile and Run

Navigate to the [Case-Studies](./Case-Studies/) directory.

For example, to execute the Bellman-Ford case study:

```bash
javac Set1CO4.java
java Set1CO4
```

The same approach can be used for the remaining programs
by replacing the class name with the corresponding case
study filename.

Refer to the [Case Studies README](./Case-Studies/README.md)
for detailed execution instructions and individual results.

## Verification Status

| Verification | Result |
|---|---|
| Java compilation | 6 of 6 programs successful |
| Program execution | 6 of 6 programs successful |
| Source file integrity | Verified during repository consolidation |
| External Java dependencies | None required |
| Comprehensive automated testing | Not performed |

All six programs were compiled and executed successfully
using the installed Java Development Kit.

## Directory Structure

```text
03-Data-Structures-and-Algorithms-2/
|
|-- README.md
|
`-- Case-Studies/
    |-- README.md
    |-- Set1CO1.java
    |-- Set1CO1.docx
    |-- Set1CO2.java
    |-- Set1CO2.docx
    |-- Set1CO3.java
    |-- Set1CO3.docx
    |-- Set1CO4.java
    |-- Set1CO4.docx
    |-- Set1CO5.java
    |-- Set1CO5.docx
    |-- Set1CO6.java
    `-- Set1CO6.docx
```

## Skills Developed

- Advanced data structure selection and analysis.
- Time and space complexity evaluation.
- Understanding balanced search trees and indexing.
- Graph-based computational problem-solving.
- Stable sorting algorithm implementation.
- Dynamic programming and optimization.
- Java programming and algorithm verification.
- Technical case study documentation.

## Learning Resources

| Resource | Focus Area |
|---|---|
| [Java Learning Resources](https://dev.java/learn/) | Java programming |
| [VisuAlgo](https://visualgo.net/en) | Data structure and algorithm visualization |
| [MIT OpenCourseWare - Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) | Algorithm design and analysis |
| [Princeton Algorithms](https://algs4.cs.princeton.edu/home/) | Data structures and algorithms |
| [CP-Algorithms](https://cp-algorithms.com/) | Graph algorithms and dynamic programming |

---

<div align="center">

**Data Structures and Algorithms - 2**

B.Tech CSIT | Trimester 3 | KLH University

[Back to Portfolio](../README.md) •
[Explore Case Studies](./Case-Studies/)

</div>
