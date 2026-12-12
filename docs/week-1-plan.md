# WeatherNow — Week 1 Development Plan

## 1. Week 1 Objective

Initialize a lightweight, maintainable, and accessible static weather dashboard foundation using only HTML5, CSS3, Flexbox, and a Vanilla JavaScript placeholder. All Week 1 UI components use clearly identified static sample weather data with zero external dependencies, build steps, or API calls.

## 2. Functional and Design Requirements

### 2.1 Dashboard Modules

1. **Dashboard Header**
   - Displays the `WeatherNow` application name with minimal weather-related branding.
   - Clean, uncluttered visual presentation.
2. **City Search Section (Static in Week 1)**
   - Visible `<label>` associated with the search input.
   - City name text `<input>` with descriptive placeholder text.
   - Accessible Search `<button>` inside a semantic `<form>` structure.
3. **Current-Weather Section (Sample Data)**
   - Prominent card displaying:
     - City name and country name
     - Current temperature
     - Weather condition text and weather icon
     - Humidity percentage and wind speed
   - All metrics must be clearly labelled as sample weather data.
4. **Seven-Day Forecast Section (Sample Data)**
   - Seven consistent forecast cards, each using the same reusable CSS class.
   - Each card displays day name, weather icon, maximum temperature, and minimum temperature.
5. **Footer**
   - Minimal footer displaying `WeatherNow` branding and developer name (`Chinmaya Handi`).
   - No internal development phases, internship instructions, or technical documentation displayed in the public UI.

### 2.2 Visual Design & Design System

- **Theme:** Clean, light-themed interface with calm blue and neutral tones.
- **Colour Tokens:**
  - Primary: `#2563EB`
  - Primary Dark: `#1D4ED8`
  - Background: `#F1F5F9`
  - Surface: `#FFFFFF`
  - Primary Text: `#0F172A`
  - Secondary Text: `#64748B`
  - Border: `#E2E8F0`
  - Current Weather Card: `#1E40AF`
- **Layout & Typography:**
  - System font stack (zero external font requests).
  - Flexbox-based layout with consistent spacing, rounded cards, subtle shadows, and responsive container sizing.
  - Avoid excessive animations, unnecessary gradients, and heavy assets.

### 2.3 Accessibility & Performance Requirements

- Semantic HTML5 landmarks and heading hierarchy.
- Visible form labels and sufficient colour contrast.
- Clear `:focus-visible` keyboard focus rings.
- No inline CSS, internal `<style>` tags, external JS libraries, or network requests.

## 3. Required Deliverables

- `index.html` — Semantic HTML5 dashboard document
- `style.css` — CSS custom properties design system and component layout
- `script.js` — Comment-only JavaScript placeholder for Week 2
- `README.md` — Project overview, stack, structure, status, and run instructions
- `.gitignore` — OS, editor, temporary, and log exclusions
- `docs/week-1-plan.md` — Week 1 requirements and phase plan
- `docs/wireframe.svg` — Labelled UI layout wireframe (planning artifact only)
- `screenshots/.gitkeep` — Tracked directory for future UI verification screenshots

## 4. Planned Week 1 Development Phases

- **Phase 1 — Project Initialization and UI Design Planning (Completed):**
  - Initialize folder structure and Git repository.
  - Create UI wireframe (`docs/wireframe.svg`) and Week 1 plan (`docs/week-1-plan.md`).
  - Define CSS design tokens, reset, typography, focus styles, and `.container` in `style.css`.
  - Create minimal accessible skeleton in `index.html` and Week 2 placeholder in `script.js`.
- **Phase 2 — Complete Semantic HTML Dashboard Development (Completed):**
  - Implement semantic HTML markup for header, static search form, sample current-weather card, 7-day forecast cards, and footer in `index.html`.
  - Add minimal structural CSS in `style.css` while reserving full visual styling for Phase 3.
- **Phase 3 — CSS3 & Flexbox Layout Styling and Design Polish (Completed):**
  - Styled all dashboard sections in `style.css` using the expanded design tokens and Flexbox across 14 organized CSS sections.
  - Added interaction states, disabled button treatment, basic responsive breakpoints, and `prefers-reduced-motion` support.
- **Phase 4 — Responsive Design and Accessibility (Completed):**
  - Audited and refined responsive breakpoints (`1024px`, `768px`, `480px`, `360px` / `359px`), flex wrapping, and `overflow-wrap: break-word` for 200% zoom and mobile landscape support without altering the desktop layout.
  - Improved WCAG AA contrast on `.weather-metric` (`rgba(15, 23, 42, 0.18)`) and `.search-button:disabled` (`#64748B` without opacity reduction).
- **Phase 5 — Complete Testing, Quality Assurance and Bug Fixing (Completed):**
  - Executed automated HTML, CSS, JS placeholder, asset size, and WCAG 2.1 contrast QA checks with zero new defects found; documented full QA results and pending live-browser checks in `docs/week-1-qa-report.md`.
- **Phase 6 — GitHub Repository, Professional Documentation and Submission Preparation (Next):**
  - Finalize documentation, capture live-browser screenshots, and prepare the Week 1 submission package.

## 5. Acceptance Criteria

- Project runs directly by opening `index.html` in a browser with zero console or network errors.
- All required files exist in the exact specified folder structure.
- CSS design tokens are defined via custom properties and applied consistently.
- HTML is semantic, accessible, and free of inline styles or internal scripts.
- All weather values in Week 1 are static sample data; no Week 2+ features are present.
- Git history is clean with meaningful commits.

## 6. Future-Week Feature Restrictions

The following features are **strictly excluded** from Week 1 and reserved for future weeks or out of scope:

- Dynamic JavaScript weather rendering or DOM manipulation
- Functional city search or form submission handling
- Celsius / Fahrenheit unit conversion
- Open-Meteo API integration or live weather data
- Geocoding API or browser Geolocation
- API loading indicators
- Saved / favourite cities or `localStorage` persistence
- User authentication, admin dashboard, database integration, backend services, or production deployment
