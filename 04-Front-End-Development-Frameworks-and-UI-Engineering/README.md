<div align="center">

# Front End Development Frameworks and UI Engineering

### Web Development | Interactive Interfaces | Component-Based Architecture

**B.Tech CSIT | Trimester 3 | KLH University**

![Subject](https://img.shields.io/badge/Subject-FEDF-2563EB?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Frontend_Engineering-6366F1?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=html,css,js,ts,react,tailwind,vite" alt="Technology Stack" />

[Portfolio](../README.md) •
[Featured Project](./Flight-Search-and-Booking-Engine/) •
[Weekly Programs](./Weekly-Programs/) •
[Technology Stack](#technology-stack)

</div>

---

## Overview

Front End Development Frameworks and UI Engineering focuses
on building interactive, responsive and component-based
web applications.

My coursework in this subject progressed from fundamental
web technologies and JavaScript programming to developing
a structured application using React and TypeScript.

This directory brings together my weekly programming
exercises and project-based learning, demonstrating the
connection between foundational concepts and practical
frontend application development.

## Coursework Directory

| Section | Description | Explore |
|---|---|---|
| Flight Search and Booking Engine | React-based airline reservation prototype | [Project](./Flight-Search-and-Booking-Engine/) |
| Weekly Programs | Foundational web development and JavaScript exercises | [Programs](./Weekly-Programs/) |
| ES6 Exercises | Modern JavaScript programming concepts | [Exercises](./Weekly-Programs/ES6/) |
| Academic Documentation | Project abstract, presentation and technical report | [Documents](./Flight-Search-and-Booking-Engine/docs/) |

## Learning Progression

```mermaid
flowchart TD
    A["HTML and CSS"]
    B["JavaScript Fundamentals"]
    C["DOM and Event Handling"]
    D["Modern JavaScript - ES6"]
    E["React and TypeScript"]
    F["Component-Based UI Engineering"]
    G["SkyWings Airlines"]

    A --> B --> C --> D --> E --> F --> G

    classDef foundation fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef intermediate fill:#4338ca,color:#ffffff,stroke:#a5b4fc
    classDef framework fill:#0f766e,color:#ffffff,stroke:#5eead4
    classDef project fill:#166534,color:#ffffff,stroke:#86efac

    class A,B foundation
    class C,D intermediate
    class E,F framework
    class G project
```

The progression represents the relationship between the
concepts demonstrated in my weekly exercises and the
featured application.

---

## Featured Project

<div align="center">

# SkyWings Airlines

### Flight Search and Booking Engine

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

</div>

SkyWings Airlines is an interactive flight search and booking
prototype developed using React, TypeScript and modern
frontend development tools.

The application demonstrates a simulated airline reservation
experience, including flight discovery, passenger information,
seat selection, booking confirmation and administrative
management interfaces.

### Passenger Features

- Flight search by origin, destination and travel class.
- Flight filtering and sorting.
- Flight information and fare details.
- Passenger information forms.
- Interactive seat selection.
- Meal and baggage preferences.
- Simulated payment and booking confirmation.
- Electronic ticket generation.
- Booking history and cancellation.
- User registration and login interfaces.

### Administrative Features

- Administrative login interface.
- Administrative dashboard.
- Flight management.
- Seat availability management.
- Booking management.

### Application Architecture

```mermaid
flowchart TD
    A["SkyWings Airlines"]
    B["Passenger Interface"]
    C["Administrative Interface"]
    D["React Components and Routing"]
    E["Browser LocalStorage"]

    A --> B
    A --> C
    B --> D
    C --> D
    D <--> E

    classDef root fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    classDef interface fill:#4338ca,color:#ffffff,stroke:#a5b4fc
    classDef application fill:#0f766e,color:#ffffff,stroke:#5eead4
    classDef storage fill:#92400e,color:#ffffff,stroke:#fbbf24

    class A root
    class B,C interface
    class D application
    class E storage
```

The application is a client-side academic prototype.
Flight data, bookings and simulated user sessions are
managed through browser LocalStorage.

It does not connect to a live airline reservation system,
production authentication service or real payment gateway.

### Explore Project

| Resource | Link |
|---|---|
| Complete project documentation | [Project README](./Flight-Search-and-Booking-Engine/) |
| Application source code | [Source Directory](./Flight-Search-and-Booking-Engine/src/) |
| React components | [Components](./Flight-Search-and-Booking-Engine/src/components/) |
| Storage utilities | [Utilities](./Flight-Search-and-Booking-Engine/src/utils/) |
| Academic documentation | [Documents](./Flight-Search-and-Booking-Engine/docs/) |
| Project configuration | [package.json](./Flight-Search-and-Booking-Engine/package.json) |

---

## Weekly Programs

The weekly programming exercises focus on fundamental
frontend development concepts and modern JavaScript
programming techniques.

### Foundational Web Development

| Exercise | Concepts |
|---|---|
| [Calculator](./Weekly-Programs/Calculator.html) | Arithmetic operations and input handling |
| [Student Registration](./Weekly-Programs/StudentRegistration.html) | HTML forms and user input |
| [DOM Manipulation](./Weekly-Programs/DOM.html) | Dynamic HTML content updates |
| [VDOM Exercise](./Weekly-Programs/VDOM.html) | Introductory dynamic rendering demonstration |
| [Student Attendance](./Weekly-Programs/StudentAttendance.html) | DOM updates, state management and attendance operations |

### JavaScript Event Handling

| Exercise | Concepts |
|---|---|
| [Click Events](./Weekly-Programs/click.html) | Click-based interaction |
| [Focus and Blur](./Weekly-Programs/focusblur.html) | Input focus and visual feedback |
| [Mouse Events](./Weekly-Programs/MouseEvents.html) | Mouse-based interactions |
| [Page Load Events](./Weekly-Programs/onload.html) | Page initialization events |

### Modern JavaScript — ES6

| Exercise | Concepts |
|---|---|
| [Employee Payroll](./Weekly-Programs/ES6/ESAssignment.html) | Classes, rest parameters, destructuring and reduce |
| [Shopping Cart](./Weekly-Programs/ES6/ESAssignment2.html) | Spread syntax and array operations |
| [Library Books](./Weekly-Programs/ES6/LibraryBook.html) | Classes and rest parameters |
| [Student Results](./Weekly-Programs/ES6/StudentResult.html) | Spread syntax and average calculation |

[Explore All Weekly Programs](./Weekly-Programs/) •
[Explore ES6 Exercises](./Weekly-Programs/ES6/)

## Technology Stack

| Technology | Application |
|---|---|
| HTML5 | Web page structure and forms |
| CSS3 | Styling and visual presentation |
| JavaScript | Interactivity and application logic |
| ES6 | Modern JavaScript programming techniques |
| TypeScript | Typed application development |
| React | Component-based user interfaces |
| React Router | Client-side application navigation |
| Tailwind CSS | Utility-based styling |
| Vite | Development server and production build tooling |
| Motion | Interface animations |
| Lucide React | Interface icons |
| LocalStorage | Client-side data persistence |
| Node.js and npm | Development environment and package management |
| Git and GitHub | Version control and portfolio documentation |

## Connecting Fundamentals with Frameworks

| Foundational Concept | Application in SkyWings |
|---|---|
| HTML forms | Passenger details and authentication interfaces |
| CSS styling | Application layouts and visual components |
| JavaScript events | Interactive controls and user actions |
| Arrays and objects | Flight, passenger and booking records |
| ES6 modules | Organized application source code |
| State management | Search filters, forms and seat selection |
| Component-based development | Reusable React interface components |
| Client-side storage | Flight data, bookings and simulated sessions |
| Client-side routing | Navigation between application pages |

## Getting Started

### Run the Featured Project

Navigate to the [Flight Search and Booking Engine](./Flight-Search-and-Booking-Engine/)
directory.

Install the project dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

For detailed setup, architecture and verification results,
refer to the [Project README](./Flight-Search-and-Booking-Engine/README.md).

### Run Weekly Programs

Navigate to the [Weekly Programs](./Weekly-Programs/)
directory and open the required HTML file in a web browser.

The weekly exercises use standard browser technologies
and do not require the React project dependencies.

Keep the Student Attendance HTML, CSS and JavaScript
files together so their relative file references work.

## Verification Status

| Area | Status |
|---|---|
| Project dependency installation | Verified |
| TypeScript type checking | Passed |
| Production build | Passed |
| Browser smoke test | Successful during local review |
| Weekly program file integrity | Verified |
| Individual weekly program browser testing | Pending |
| Comprehensive automated testing | Not performed |

The featured application was successfully built and
previewed locally during repository consolidation.

## Directory Structure

```text
04-Front-End-Development-Frameworks-and-UI-Engineering/
|
|-- README.md
|
|-- Flight-Search-and-Booking-Engine/
|   |-- README.md
|   |-- package.json
|   |-- package-lock.json
|   |-- index.html
|   |-- metadata.json
|   |-- tsconfig.json
|   |-- vite.config.ts
|   |
|   |-- docs/
|   |
|   `-- src/
|       |-- App.tsx
|       |-- main.tsx
|       |-- index.css
|       |-- components/
|       `-- utils/
|
`-- Weekly-Programs/
    |-- README.md
    |-- HTML exercises
    |-- StudentAttendance.css
    |-- StudentAttendance.js
    `-- ES6/
```

## Skills Developed

- Semantic web page development.
- Interactive form design and event handling.
- DOM manipulation and dynamic content rendering.
- Modern JavaScript programming.
- Component-based React development.
- TypeScript application development.
- Client-side routing and data persistence.
- User interface design and application organization.
- Dependency management and production builds.
- Technical project documentation.

## Learning Resources

| Resource | Focus Area |
|---|---|
| [MDN Web Docs](https://developer.mozilla.org/) | HTML, CSS, JavaScript and browser APIs |
| [JavaScript.info](https://javascript.info/) | JavaScript fundamentals and advanced concepts |
| [React Documentation](https://react.dev/) | Component-based frontend development |
| [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) | Typed JavaScript development |
| [Tailwind CSS Documentation](https://tailwindcss.com/docs) | Utility-based styling |
| [React Router Documentation](https://reactrouter.com/) | Client-side routing |
| [Vite Documentation](https://vite.dev/guide/) | Frontend development and build tooling |
| [Motion Documentation](https://motion.dev/docs) | Interface animations |
| [Lucide Icons](https://lucide.dev/) | Interface icon library |

---

<div align="center">

**Front End Development Frameworks and UI Engineering**

B.Tech CSIT | Trimester 3 | KLH University

[Back to Portfolio](../README.md) •
[SkyWings Airlines](./Flight-Search-and-Booking-Engine/) •
[Weekly Programs](./Weekly-Programs/)

</div>
