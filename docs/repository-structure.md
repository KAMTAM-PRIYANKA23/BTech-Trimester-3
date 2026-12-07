# Repository Structure

**B.Tech CSIT | Trimester 3 — Academic Portfolio**

[Portfolio](../README.md) | [Documentation Index](./README.md)

---

## Organization

The repository follows a subject-first directory structure.
Each subject contains its relevant coursework, source code,
academic documents and supporting documentation.

## Directory Hierarchy

```text
BTech-Trimester-3/
|
|-- README.md
|-- .gitignore
|
|-- 01-Mathematics-for-Data-Science-and-Analytics/
|   `-- README.md
|
|-- 02-Computational-Foundations-for-AI/
|   |-- README.md
|   `-- Warehouse-Robot-Task-Scheduler/
|       |-- README.md
|       |-- main.py
|       `-- modules/
|           |-- README.md
|           |-- __init__.py
|           |-- co1_environment.py
|           |-- co2_search.py
|           |-- co3_csp.py
|           |-- co4_utility.py
|           |-- co5_probabilistic.py
|           |-- co6_hybrid.py
|           `-- grid_display.py
|
|-- 03-Data-Structures-and-Algorithms-2/
|   |-- README.md
|   `-- Case-Studies/
|       |-- README.md
|       |-- Set1CO1.java
|       |-- Set1CO1.docx
|       |-- Set1CO2.java
|       |-- Set1CO2.docx
|       |-- Set1CO3.java
|       |-- Set1CO3.docx
|       |-- Set1CO4.java
|       |-- Set1CO4.docx
|       |-- Set1CO5.java
|       |-- Set1CO5.docx
|       |-- Set1CO6.java
|       `-- Set1CO6.docx
|
|-- 04-Front-End-Development-Frameworks-and-UI-Engineering/
|   |-- README.md
|   |
|   |-- Flight-Search-and-Booking-Engine/
|   |   |-- README.md
|   |   |-- .gitignore
|   |   |-- index.html
|   |   |-- metadata.json
|   |   |-- package.json
|   |   |-- package-lock.json
|   |   |-- tsconfig.json
|   |   |-- vite.config.ts
|   |   |
|   |   |-- docs/
|   |   |   |-- README.md
|   |   |   |-- Project abstract Flight Search & Booking Engine-FEDF.docx
|   |   |   |-- SkyWings Airlines.pptx
|   |   |   |-- SkyWings_Project_Documentation-4.docx
|   |   |   `-- structure.txt
|   |   |
|   |   `-- src/
|   |       |-- README.md
|   |       |-- App.tsx
|   |       |-- main.tsx
|   |       |-- index.css
|   |       |
|   |       |-- components/
|   |       |   |-- README.md
|   |       |   |-- AdminDashboard.tsx
|   |       |   |-- AdminLogin.tsx
|   |       |   |-- BookingSummary.tsx
|   |       |   |-- Dashboard.tsx
|   |       |   |-- ETicket.tsx
|   |       |   |-- FlightDetails.tsx
|   |       |   |-- Footer.tsx
|   |       |   |-- Login.tsx
|   |       |   |-- ManageFlights.tsx
|   |       |   |-- ManageSeats.tsx
|   |       |   |-- Navbar.tsx
|   |       |   |-- Payment.tsx
|   |       |   |-- SearchFlights.tsx
|   |       |   |-- SeatMap.tsx
|   |       |   |-- SeatSelection.tsx
|   |       |   |-- Signup.tsx
|   |       |   `-- ViewBookings.tsx
|   |       |
|   |       `-- utils/
|   |           |-- README.md
|   |           `-- flightStorage.ts
|   |
|   `-- Weekly-Programs/
|       |-- README.md
|       |-- Calculator.html
|       |-- DOM.html
|       |-- MouseEvents.html
|       |-- StudentAttendance.css
|       |-- StudentAttendance.html
|       |-- StudentAttendance.js
|       |-- StudentRegistration.html
|       |-- VDOM.html
|       |-- click.html
|       |-- focusblur.html
|       |-- onload.html
|       `-- ES6/
|           |-- README.md
|           |-- ESAssignment.html
|           |-- ESAssignment2.html
|           |-- LibraryBook.html
|           `-- StudentResult.html
|
`-- docs/
    |-- README.md
    `-- repository-structure.md
```

## Navigation Guide

### Mathematics for Data Science and Analytics

- [Subject Overview](../01-Mathematics-for-Data-Science-and-Analytics/)

Academic materials are pending.

### Computational Foundations for Artificial Intelligence

- [Subject Overview](../02-Computational-Foundations-for-AI/)
- [Warehouse Robot Task Scheduler](../02-Computational-Foundations-for-AI/Warehouse-Robot-Task-Scheduler/)
- [Python Modules](../02-Computational-Foundations-for-AI/Warehouse-Robot-Task-Scheduler/modules/)

### Data Structures and Algorithms - 2

- [Subject Overview](../03-Data-Structures-and-Algorithms-2/)
- [Case Studies](../03-Data-Structures-and-Algorithms-2/Case-Studies/)

### Front End Development Frameworks and UI Engineering

- [Subject Overview](../04-Front-End-Development-Frameworks-and-UI-Engineering/)
- [SkyWings Airlines](../04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/)
- [Academic Documents](../04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/docs/)
- [Application Source](../04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/src/)
- [React Components](../04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/src/components/)
- [Storage Utilities](../04-Front-End-Development-Frameworks-and-UI-Engineering/Flight-Search-and-Booking-Engine/src/utils/)
- [Weekly Programs](../04-Front-End-Development-Frameworks-and-UI-Engineering/Weekly-Programs/)
- [ES6 Exercises](../04-Front-End-Development-Frameworks-and-UI-Engineering/Weekly-Programs/ES6/)

## Repository Conventions

| Convention | Purpose |
|---|---|
| Numbered subject directories | Consistent academic organization |
| Descriptive directory names | Clear navigation |
| Folder-level README files | Contextual documentation |
| Relative internal links | Portable repository navigation |
| Original source files | Preservation of academic work |
| Academic reports alongside projects | Supporting coursework documentation |
| Root .gitignore | Exclusion of generated and temporary files |

## Excluded Files

The repository is configured to exclude generated files
and local development artifacts, including:

- Python bytecode and cache directories.
- Compiled Java class files.
- Node.js dependencies.
- Production build output.
- Environment configuration files.
- Temporary documents and editor-specific files.

## Verification Overview

| Coursework | Verification |
|---|---|
| MFDS | Academic materials pending |
| CFAI | Application startup, search algorithms and grid display verified |
| DSA-2 | All six Java programs compiled and executed |
| FEDF Project | Dependency installation, type checking and production build passed |
| FEDF Weekly Programs | Original source file integrity verified |

These checks establish successful execution of the tested
examples and preservation of coursework files. They do not
represent exhaustive application testing.

---

[Back to Documentation](./README.md) |
[Back to Portfolio](../README.md)
