<div align="center">

# SkyWings Airlines

### Flight Search & Booking Engine

**A Modern Airline Reservation Interface**

![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Build](https://img.shields.io/badge/Build-Passed-16A34A?style=for-the-badge)

<img src="https://skillicons.dev/icons?i=react,ts,tailwind,vite,html,css" alt="Technology Stack" />

**B.Tech CSIT | Trimester 3 | KLH University**

[Portfolio](../../README.md) •
[Subject](../README.md) •
[Source Code](./src/) •
[Academic Documents](./docs/) •
[Getting Started](#getting-started)

</div>

---

## Overview

SkyWings Airlines is a frontend airline reservation prototype
that brings flight discovery, passenger registration, seat
selection and booking management into a unified interface.

Developed as part of Front End Development Frameworks and
UI Engineering, the project explores component-based
architecture, client-side routing, responsive interfaces,
form handling and browser-based data persistence.

The application uses simulated flight data and browser
LocalStorage rather than a live airline reservation service.

## Key Features

### Passenger Experience

- Flight search by origin, destination and travel class.
- Airline and price filters.
- Sorting by price and flight duration.
- Detailed flight information.
- Passenger information and validation.
- Interactive seat selection.
- Meal and baggage preferences.
- Simulated payment and booking confirmation.
- Electronic tickets and booking references.
- Booking history and cancellation.
- Registration, login and passenger dashboard.

### Administrative Experience

- Administrative login interface.
- Dashboard for managing airline operations.
- Flight creation and management.
- Seat availability and blocking.
- Booking management.

## System Architecture

```mermaid
flowchart TD
    A["SkyWings Airlines"]
    A --> B["Passenger Portal"]
    A --> C["Admin Portal"]

    B --> D["Search and Flight Details"]
    D --> E["Passenger Details and Seat Selection"]
    E --> F["Simulated Payment"]
    F --> G["Booking Confirmation and E-Ticket"]

    C --> H["Admin Dashboard"]
    H --> I["Flight Management"]
    H --> J["Seat Management"]
    H --> K["Booking Management"]

    G --> L["Browser LocalStorage"]
    I --> L
    J --> L
    K --> L

    classDef root fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef portal fill:#0f766e,color:#fff,stroke:#5eead4
    classDef process fill:#4338ca,color:#fff,stroke:#a5b4fc
    classDef storage fill:#92400e,color:#fff,stroke:#fbbf24

    class A root
    class B,C portal
    class D,E,F,G,H,I,J,K process
    class L storage
```

The application operates entirely within the browser.
React components handle the interface, React Router manages
navigation, and LocalStorage supports client-side persistence.

## Booking Workflow

```mermaid
flowchart LR
    A["Search"] --> B["Select Flight"]
    B --> C["Passenger Details"]
    C --> D["Select Seats"]
    D --> E["Mock Payment"]
    E --> F["Confirmation"]
    F --> G["E-Ticket"]
```

## Application Routes

| Route | Purpose |
|---|---|
| `/` | Homepage and flight search |
| `/flights` | Flight search results |
| `/flight-details/:flightId` | Flight details |
| `/book/:flightId` | Booking workflow |
| `/success/:bookingId` | Booking confirmation |
| `/bookings` | Booking history |
| `/dashboard` | Passenger dashboard |
| `/login` | Passenger login |
| `/signup` | User registration |
| `/admin/login` | Administrative login |
| `/admin/dashboard` | Administrative dashboard |
| `/admin/flights` | Flight management |
| `/admin/seats` | Seat management |
| `/admin/bookings` | Booking management |

## Technology Stack

| Technology | Responsibility |
|---|---|
| React 19 | Component-based user interface |
| TypeScript | Typed application logic |
| React Router | Client-side routing |
| Tailwind CSS 4 | Utility-based styling |
| Motion | Interface animations |
| Lucide React | Interface icons |
| Vite | Development and build tooling |
| LocalStorage | Browser-based persistence |
| Node.js and npm | Development environment |

## Source Organization

| Resource | Description |
|---|---|
| [src/](./src/) | Application source architecture |
| [App.tsx](./src/App.tsx) | Main application and routing |
| [main.tsx](./src/main.tsx) | React entry point |
| [index.css](./src/index.css) | Global styling |
| [components/](./src/components/) | Passenger and administrative components |
| [utils/](./src/utils/) | Flight and booking storage utilities |
| [package.json](./package.json) | Dependencies and scripts |
| [vite.config.ts](./vite.config.ts) | Build configuration |
| [docs/](./docs/) | Academic project documentation |

## Getting Started

### Prerequisites

- Node.js and npm.
- A modern web browser.
- Terminal or command prompt.

The application was successfully tested with Node.js 24.14.1
and npm 11.11.0.

### Installation

Open a terminal in the project directory.

```bash
npm ci
```

### Development Server

```bash
npm run dev
```

Open `http://localhost:3000` or the URL displayed in
the terminal.

### Type Checking

```bash
npm run lint
```

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

Open the local URL displayed in the terminal.

No external API key is required for the inspected
application implementation.

## Sample Flight Search

The application includes 12 initial simulated flights.

Example search:

| Field | Value |
|---|---|
| Origin | JFK |
| Destination | LHR |
| Travel class | Economy |

Select an available flight and explore the booking workflow
using fictional passenger information.

## Data Persistence

The application uses browser LocalStorage to manage
simulated flights, bookings, seat availability, registered
users and session information.

[Explore Storage Utilities](./src/utils/)

Data is local to the browser and is not synchronized
with an external database.

## Build and Verification Results

| Verification | Result |
|---|---|
| Dependency installation | Passed |
| TypeScript type checking | Passed |
| Vite production build | Passed |
| Local browser smoke test | Successful during local review |
| Package lockfile integrity | Unchanged |

### Observed Build Metrics

| Metric | Result |
|---|---:|
| Transformed modules | 2,104 |
| Build duration | 6.37 seconds |
| JavaScript bundle | 575.38 kB |
| JavaScript gzip size | 158.74 kB |
| CSS bundle | 72.46 kB |
| CSS gzip size | 11.50 kB |

These metrics describe one local build and may vary
between environments.

The build reported a JavaScript chunk-size warning.
Code splitting remains a potential optimization.

## Academic Documentation

| Document | Link |
|---|---|
| Project Abstract | [View Document](./docs/Project%20abstract%20Flight%20Search%20%26%20Booking%20Engine-FEDF.docx) |
| Project Presentation | [View Presentation](./docs/SkyWings%20Airlines.pptx) |
| Project Report | [View Report](./docs/SkyWings_Project_Documentation-4.docx) |

[Explore Academic Documentation](./docs/)

## Scope and Limitations

SkyWings is an academic frontend prototype.

- Flight information is simulated.
- Search dates are displayed but are not used to match
  flight availability in the current implementation.
- Authentication is client-side and is not production-secure.
- Passwords and passenger records may be stored locally
  without production-grade protection.
- Payment processing is simulated.
- No live airline API or dedicated backend is implemented.
- Booking and seat availability are not synchronized
  across users or devices.

Use fictional information only. Do not enter real passwords,
passport numbers or payment details.

## Future Enhancements

- Secure backend authentication.
- Database-backed flight and booking management.
- Real-time seat availability.
- Date-aware flight search.
- Secure payment gateway integration.
- Automated component and integration tests.
- Route-based code splitting.

## Learning Resources

- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [React Router](https://reactrouter.com/)
- [Vite](https://vite.dev/)
- [Motion](https://motion.dev/docs)
- [MDN Web Docs](https://developer.mozilla.org/)

---

<div align="center">

**SkyWings Airlines | Flight Search & Booking Engine**

B.Tech CSIT | KLH University

[Back to Subject](../README.md) •
[Back to Portfolio](../../README.md) •
[Source Code](./src/) •
[Documents](./docs/)

</div>
