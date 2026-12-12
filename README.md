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

### Completed (Week 1 — Phase 1 to Phase 5)

- **Phase 1:**
  - Project folder structure and repository initialization
  - CSS design system tokens (colours, typography, spacing, radii, shadows, focus indicators)
  - Basic CSS reset, accessible `:focus-visible` styles, and `.container` layout helper
  - Deferred JavaScript placeholder (`script.js`)
  - UI wireframe (`docs/wireframe.svg`) and Week 1 planning document (`docs/week-1-plan.md`)
- **Phase 2:**
  - Complete semantic HTML5 dashboard layout in `index.html`
  - Minimal application header (`WeatherNow` branding and `City Weather Dashboard` subtitle)
  - Accessible static city search form (`city-search-form`, `city-input`, `search-button`) with clear preview notice
  - Current-weather card with static sample data for Bengaluru, India (26°C, Partly Cloudy, Humidity 65%, Wind Speed 12 km/h)
  - Seven reusable forecast cards (`forecast-card`) covering Monday–Sunday sample forecasts
  - Minimal footer crediting Chinmaya Handi and indicating sample data display
- **Phase 3:**
  - Complete 14-section CSS3 & Flexbox styling in `style.css`
  - Prominent deep-blue current-weather card (`#1E40AF` to `#1D4ED8`), balanced weather metric tiles, and 7-card Flexbox forecast row
  - Accessible input/button interaction states, disabled search button clarity, and `prefers-reduced-motion` support
  - Basic responsive breakpoints for mobile, tablet, laptop, and desktop
- **Phase 4:**
  - Refined mobile and tablet responsive breakpoints (`1024px`, `768px`, `480px`, `360px` / `359px`) without modifying the desktop UI
  - Eliminated `overflow-x: hidden` in favor of proper flex shrinking (`min-width: 0`) and word-wrapping (`overflow-wrap: break-word`)
  - Verified and improved WCAG AA colour contrast across all text, disabled controls, and metric tiles
- **Phase 5:**
  - Completed automated HTML, CSS, JS placeholder, asset size, and WCAG contrast QA checks
  - Documented all test results, intentional Week 1 limitations, and pending live-browser checks in `docs/week-1-qa-report.md`

### Planned (Upcoming Phases & Future Weeks)

- **Week 1 — Phase 6:** GitHub repository polish, final documentation, screenshots, and internship submission preparation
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

**Milestone:** Week 1 — Phase 5 (Complete Testing, Quality Assurance and Bug Fixing) — **Completed (Static & Automated QA; live browser checks pending)**  
**Next Phase:** Week 1 — Phase 6 (GitHub Repository, Professional Documentation and Submission Preparation)
