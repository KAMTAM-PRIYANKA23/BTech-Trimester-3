<div align="center">

# B.Tech | Trimester 3 — Academic Portfolio

### Computer Science and Information Technology
**KLH University**

![Academic Portfolio](https://img.shields.io/badge/Academic-Portfolio-2563EB?style=for-the-badge)
![Trimester](https://img.shields.io/badge/Trimester-03-6366F1?style=for-the-badge)
![Discipline](https://img.shields.io/badge/Discipline-CSIT-0891B2?style=for-the-badge)

<p>
  <img src="https://skillicons.dev/icons?i=python,java,html,css,js,ts,react,tailwind,vite,git&perline=10" alt="Technology stack" />
</p>

**Artificial Intelligence · Data Structures · Frontend Engineering · Mathematics**

[Coursework](#coursework) •
[Featured Projects](#featured-projects) •
[Repository Structure](#repository-structure) •
[Learning Outcomes](#learning-outcomes)

</div>

---

## About This Repository

This repository brings together my academic coursework, programming
assignments, case studies and project-based learning from the third
trimester of my B.Tech in Computer Science and Information Technology.

During this trimester, I explored computational approaches to artificial
intelligence, advanced data structures, algorithm design and modern
frontend application development.

The repository reflects both the theoretical concepts studied in class
and their practical application through programs, simulations and
interactive applications.

## Coursework

| No. | Subject | Focus Area | Status |
|:---:|---|---|---|
| 01 | [Mathematics for Data Science and Analytics](./01-Mathematics-for-Data-Science-and-Analytics/) | Mathematical foundations | Materials pending |
| 02 | [Computational Foundations for AI](./02-Computational-Foundations-for-AI/) | Intelligent agents, search and reasoning | Project available |
| 03 | [Data Structures and Algorithms - 2](./03-Data-Structures-and-Algorithms-2/) | Advanced algorithms and case studies | Six case studies |
| 04 | [Front End Development Frameworks and UI Engineering](./04-Front-End-Development-Frameworks-and-UI-Engineering/) | Interactive interfaces and frontend applications | Project and exercises |

---

## Featured Projects

### 01. Warehouse Robot Task Scheduler

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Artificial Intelligence](https://img.shields.io/badge/Artificial_Intelligence-6366F1?style=flat-square)
![Algorithms](https://img.shields.io/badge/Search_Algorithms-0891B2?style=flat-square)

A Python-based warehouse simulation that explores how intelligent
agents navigate environments, allocate tasks and make decisions
under operational constraints and uncertainty.

**Core concepts**

- Agent modelling, PEAS and environment representation.
- BFS, DFS, Uniform Cost Search and A*.
- Constraint Satisfaction Problems and task allocation.
- Utility-based and multi-agent decision-making.
- Bayesian reasoning and sensor uncertainty.
- Integration of multiple AI techniques into a hybrid pipeline.

**Observed search performance**

| Algorithm | Nodes Expanded | Path Cost |
|---|---:|---:|
| BFS | 26 | 9 |
| DFS | 22 | 13 |
| UCS | 25 | 9 |
| A* | 15 | 9 |

In the tested warehouse configuration, A* expanded 42.3% fewer
nodes than BFS while achieving the same optimal path cost.

[Explore Project →](./02-Computational-Foundations-for-AI/Warehouse-Robot-Task-Scheduler/)

---

### 02. SkyWings Airlines — Flight Search & Booking Engine

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

An interactive airline booking application that simulates the
passenger journey from flight discovery to ticket generation,
alongside an administrative interface for managing flight records.

**Key features**

- Flight search, filtering and sorting.
- Passenger details and interactive seat selection.
- Booking summaries and simulated payment.
- Electronic tickets and booking history.
- User and administrator interfaces.
- Flight, seat and booking management.
- Browser-based persistence using LocalStorage.

The application is a frontend academic prototype using simulated
flight data and client-side authentication.

**Verification:** TypeScript validation, production build and
browser smoke testing completed successfully.

[Explore Project →](./04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/)

---

### 03. Data Structures & Algorithms — Case Studies

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Data Structures](https://img.shields.io/badge/Data_Structures-2563EB?style=flat-square)
![Algorithms](https://img.shields.io/badge/Algorithms-059669?style=flat-square)

A collection of six Java-based case studies connecting advanced
data structures and algorithmic techniques with practical
computational problems.

| CO | Topic | Approach |
|:---:|---|---|
| CO1 | BST and AVL Trees | Height and latency analysis |
| CO2 | B+ Trees | Indexing and disk I/O estimation |
| CO3 | Disjoint Set Union | Connectivity complexity analysis |
| CO4 | Bellman-Ford | Shortest-path implementation |
| CO5 | Counting Sort | Stable sorting implementation |
| CO6 | 0/1 Knapsack | Dynamic programming |

Each case study includes a Java program and its corresponding
academic report.

**Verification:** All six Java programs compiled and executed successfully.

[Explore Case Studies →](./03-Data-Structures-and-Algorithms-2/Case-Studies/)

---

### 04. Frontend Development — Weekly Programs

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

A collection of practical frontend exercises developed while
learning browser programming and interactive interface design.

The exercises cover HTML forms, JavaScript events, DOM manipulation,
ES6 features, array operations and dynamic content rendering.

The Student Attendance System demonstrates record management
and a simplified comparison of direct DOM updates with
virtual DOM-style diffing.

[Explore Weekly Programs →](./04-Front-End-Development-Frameworks-and-UI-Engineering/Weekly-Programs/)

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Languages | Python, Java, JavaScript, TypeScript |
| Frontend Development | HTML5, CSS3, React |
| UI and Styling | Tailwind CSS, Motion, Lucide React |
| Routing | React Router |
| Build Tool | Vite |
| Browser Storage | LocalStorage |
| Version Control | Git, GitHub |

## Repository Structure

```text
BTech-Trimester-3/
|
|-- 01-Mathematics-for-Data-Science-and-Analytics/
|
|-- 02-Computational-Foundations-for-AI/
|   `-- Warehouse-Robot-Task-Scheduler/
|       |-- main.py
|       `-- modules/
|
|-- 03-Data-Structures-and-Algorithms-2/
|   `-- Case-Studies/
|       `-- Java programs and academic reports
|
|-- 04-Front-End-Development-Frameworks-and-UI-Engineering/
|   |-- Flight-Search-and-Booking-Engine/
|   |   |-- src/
|   |   `-- docs/
|   `-- Weekly-Programs/
|       `-- ES6/
|
|-- docs/
|-- .gitignore
`-- README.md
```

Each subject directory contains its own documentation, with
project-specific instructions and supporting academic materials.

## Learning Outcomes

Through the coursework and projects in this trimester, I developed
practical experience in:

- Representing computational problems through states, constraints
  and search spaces.
- Comparing algorithms using path cost, node expansion and
  computational complexity.
- Applying probabilistic and utility-based reasoning to
  intelligent-agent simulations.
- Solving algorithmic problems using graph algorithms, sorting
  techniques and dynamic programming.
- Building component-based frontend applications with React
  and TypeScript.
- Designing interactive interfaces, managing application state
  and working with browser storage.
- Organizing source code and technical documentation into
  maintainable project structures.

## Learning Resources

| Resource | Area |
|---|---|
| [Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/) | Artificial intelligence |
| [Python Documentation](https://docs.python.org/3/) | Python programming |
| [Java Documentation](https://dev.java/learn/) | Java programming |
| [VisuAlgo](https://visualgo.net/en) | Data structures and algorithms |
| [MDN Web Docs](https://developer.mozilla.org/) | Web development |
| [React Documentation](https://react.dev/) | React development |
| [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) | TypeScript |
| [Tailwind CSS Documentation](https://tailwindcss.com/docs) | UI styling |
| [Vite Documentation](https://vite.dev/guide/) | Frontend tooling |

## Purpose

I maintain this repository as a record of my academic progress,
practical implementations and growing understanding of computer
science and software engineering.

It also serves as a reference for revisiting concepts and building
upon the skills developed throughout my B.Tech journey.

---

<div align="center">

**B.Tech — Computer Science and Information Technology**

KLH University | Trimester 3

[GitHub Profile](https://github.com/KAMTAM-PRIYANKA23)

*Learning through concepts, implementation and continuous improvement.*

</div>
