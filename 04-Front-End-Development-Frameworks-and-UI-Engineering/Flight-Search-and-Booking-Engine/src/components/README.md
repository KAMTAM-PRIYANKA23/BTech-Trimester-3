<div align="center">

# SkyWings Airlines — React Components

![React](https://img.shields.io/badge/Components-17-2563EB?style=for-the-badge&logo=react)

[Source](../README.md) •
[Project](../../README.md) •
[Subject](../../../README.md) •
[Portfolio](../../../../README.md)

</div>

---

## Overview

This directory contains the React components responsible
for passenger-facing interfaces, booking workflows,
administrative operations and shared navigation.

## Passenger and Booking Components

| Component | Responsibility |
|---|---|
| [SearchFlights.tsx](./SearchFlights.tsx) | Flight results, filtering and sorting |
| [FlightDetails.tsx](./FlightDetails.tsx) | Flight information and fare details |
| [SeatSelection.tsx](./SeatSelection.tsx) | Passenger booking and seat selection workflow |
| [SeatMap.tsx](./SeatMap.tsx) | Interactive seat layout |
| [Payment.tsx](./Payment.tsx) | Simulated payment interface |
| [BookingSummary.tsx](./BookingSummary.tsx) | Booking summary information |
| [ETicket.tsx](./ETicket.tsx) | Electronic ticket and confirmation |
| [Dashboard.tsx](./Dashboard.tsx) | Passenger dashboard |
| [Login.tsx](./Login.tsx) | Passenger login |
| [Signup.tsx](./Signup.tsx) | User registration |

## Administrative Components

| Component | Responsibility |
|---|---|
| [AdminLogin.tsx](./AdminLogin.tsx) | Administrative login |
| [AdminDashboard.tsx](./AdminDashboard.tsx) | Administrative dashboard |
| [ManageFlights.tsx](./ManageFlights.tsx) | Flight management |
| [ManageSeats.tsx](./ManageSeats.tsx) | Seat availability management |
| [ViewBookings.tsx](./ViewBookings.tsx) | Administrative booking management |

## Shared Components

| Component | Responsibility |
|---|---|
| [Navbar.tsx](./Navbar.tsx) | Application navigation |
| [Footer.tsx](./Footer.tsx) | Shared footer |

## Component Organization

```mermaid
flowchart TD
    A["React Components"]
    A --> B["Passenger Interfaces"]
    A --> C["Booking Workflow"]
    A --> D["Admin Interfaces"]
    A --> E["Shared Layout"]

    B --> F["Search, Details, Login, Dashboard"]
    C --> G["Seats, Payment, Summary, Ticket"]
    D --> H["Flights, Seats, Bookings"]
    E --> I["Navbar and Footer"]
```

## Related Source

- [Application Routing](../App.tsx)
- [Storage Utilities](../utils/)
- [Global Styles](../index.css)

The components demonstrate frontend interaction and
simulated workflows. Authentication and payment interfaces
are not production-secure services.

---

[Back to Source](../README.md) •
[Back to Project](../../README.md) •
[Back to Portfolio](../../../../README.md)
