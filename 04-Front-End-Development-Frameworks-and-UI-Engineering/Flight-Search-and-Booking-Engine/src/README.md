<div align="center">

# SkyWings Airlines — Source Architecture

<img src="https://skillicons.dev/icons?i=react,ts,css" alt="Source Technologies" />

[Project](../README.md) •
[Subject](../../README.md) •
[Portfolio](../../../README.md)

</div>

---

## Overview

This directory contains the React and TypeScript source
code of the SkyWings Airlines application.

The implementation separates application routing,
interface components, global styling and browser-based
storage operations.

## Source Directory

| Resource | Responsibility |
|---|---|
| [main.tsx](./main.tsx) | React application entry point |
| [App.tsx](./App.tsx) | Application layout, routing and homepage |
| [index.css](./index.css) | Global styling |
| [components/](./components/) | Passenger and administrative interfaces |
| [utils/](./utils/) | Flight and booking persistence utilities |

## Architecture

```mermaid
flowchart TD
    A["main.tsx"] --> B["App.tsx"]
    B --> C["Passenger Components"]
    B --> D["Administrative Components"]
    C --> E["Storage Utilities"]
    D --> E
    E --> F["Browser LocalStorage"]
    G["index.css"] -.-> B
```

## Application Layers

| Layer | Implementation |
|---|---|
| Entry point | React application initialization |
| Navigation | React Router |
| Presentation | React components and Tailwind CSS |
| Application logic | TypeScript and React state |
| Persistence | Browser LocalStorage |

## Explore the Implementation

- [React Components](./components/)
- [Storage Utilities](./utils/)
- [Application Routes and Setup](../README.md)

The source represents a client-side application rather
than a production full-stack reservation platform.

---

[Back to Project](../README.md) •
[Back to Portfolio](../../../README.md)
