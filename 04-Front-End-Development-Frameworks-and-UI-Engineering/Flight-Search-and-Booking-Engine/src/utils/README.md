# SkyWings Airlines — Storage Utilities

[Source](../README.md) •
[Project](../../README.md) •
[Subject](../../../README.md) •
[Portfolio](../../../../README.md)

---

## Overview

This directory contains the utility layer supporting
browser-based flight and booking data persistence.

## Source File

| File | Responsibility |
|---|---|
| [flightStorage.ts](./flightStorage.ts) | Flight data, booking records and seat availability storage |

## Application Storage

The application uses the following LocalStorage keys.

| Key | Purpose |
|---|---|
| `skywings_flights` | Flight records |
| `skywings_bookings` | Booking records |
| `skywings_blocked_seats_${flightId}` | Blocked seats for a specific flight |
| `skywings_users` | Simulated registered users |
| `skywings_logged_in_user` | Passenger session information |
| `skywings_admin_session` | Administrative session information |

Some session and user storage operations are handled
directly by application components.

## Data Flow

```mermaid
flowchart LR
    A["React Interface"] --> B["Storage Operations"]
    B <--> C["Browser LocalStorage"]
    B --> D["Updated Application State"]
```

## Limitations

- Storage is local to the browser.
- Data is not synchronized across devices.
- Client-side data can be modified through browser tools.
- Authentication and storage are not production-secure.
- Real personal information should not be entered.

A secure backend and database would be necessary for
a production reservation platform.

---

[Back to Source](../README.md) •
[Back to Project](../../README.md) •
[Back to Portfolio](../../../../README.md)
