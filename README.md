# WeatherNow — City Weather Dashboard

## Project Overview

WeatherNow is a lightweight, browser-based city weather dashboard developed as part of the SkillMe Full Stack Engineer Internship. The application is designed to run directly in a web browser without a build step, external frameworks, or third-party UI libraries.

## Project Objective

Build a clean, accessible, and maintainable weather dashboard incrementally across a 4-week internship schedule:

- **Week 1:** Project initialization, UI/UX planning, semantic HTML5 structure, and CSS3/Flexbox styling using static sample weather data.
- **Week 2+:** Interactive city search, live weather API integration, and dynamic DOM rendering.

## Developer Information

- **Developer:** Chinmaya Handi
- **Organization:** SkillMe
- **Role:** Full Stack Engineer Intern
- **Duration:** 4 Weeks

## Technology Stack

- **HTML5** — Semantic document structure
- **CSS3** — Design tokens (custom properties) and responsive styling
- **Flexbox** — Layout management
- **Vanilla JavaScript** — Placeholder for Week 2 interactive functionality
- **Git & GitHub** — Version control and repository hosting
- **Markdown** — Project planning and documentation

## Features Status

### Completed (Week 1 — Phase 1)

- Project folder structure and repository initialization
- CSS design system tokens (colours, typography, spacing, radii, shadows, focus indicators)
- Basic CSS reset, accessible `:focus-visible` styles, and `.container` layout helper
- Minimal accessible HTML5 document skeleton (`index.html`)
- Deferred JavaScript placeholder (`script.js`)
- UI wireframe (`docs/wireframe.svg`) and Week 1 planning document (`docs/week-1-plan.md`)

### Planned (Upcoming Phases & Future Weeks)

- **Week 1 — Phase 2:** Complete semantic HTML dashboard structure (header, static search form, sample current-weather card, 7 reusable forecast cards, and footer)
- **Week 1 — Phase 3:** Full CSS3 & Flexbox responsive styling for all dashboard components
- **Week 2+:**
  - Interactive city search functionality
  - Geocoding and live weather data via Open-Meteo API
  - Dynamic current-weather and 7-day forecast rendering
  - Loading/error states and unit conversion (Celsius/Fahrenheit)

## Folder Structure

```text
WeatherNow/
├── index.html
├── style.css
├── script.js
├── README.md
├── .gitignore
├── docs/
│   ├── week-1-plan.md
│   └── wireframe.svg
└── screenshots/
    └── .gitkeep
```

## Local Execution Instructions

No build tools, package managers, or backend servers are required.

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari), **or** serve the project folder with a local static file server (such as VS Code Live Server or `python -m http.server`).

## Current Development Status

**Milestone:** Week 1 — Phase 1 (Project Initialization and UI Design Planning) — **Completed**  
**Next Phase:** Week 1 — Phase 2 (Complete Semantic HTML Dashboard Development)
