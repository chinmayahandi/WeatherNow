# WeatherNow — Week 1 Quality Assurance and Testing Report

## 1. Project Information

- **Project Name:** WeatherNow – City Weather Dashboard
- **Developer:** Chinmaya Handi
- **Organization:** SkillMe
- **Internship Role:** Full Stack Engineer Intern
- **Milestone:** Week 1 (Phases 1–5)
- **Testing Date:** 2026-12-12

## 2. Testing Environment

- **Operating System:** Windows (`d:\Inter weather`)
- **Automated Static & Runtime Tools Executed:**
  - Node.js `v26.13.1` (`qa_audit.js`, `contrast.js`, `node --check script.js`)
  - PowerShell `[xml]` parser for `docs/wireframe.svg`
  - Git CLI (`git status`, `git log --oneline`)
- **Interactive Browsers (Chrome DevTools, Edge, Firefox, Safari, Lighthouse):**
  - Chrome DevTools MCP could not connect (`Could not find DevToolsActivePort` — `ENOENT` because Chrome remote debugging was not enabled).
  - Edge, Firefox, Safari, and Lighthouse were unavailable for interactive testing in this environment.
  - All interactive browser-only checks below are recorded honestly as `NOT TESTED`.

## 3. Official SkillMe Week 1 Requirement Verification

| Requirement | Status | Verification Evidence |
| :--- | :--- | :--- |
| Static weather dashboard using sample data | PASS | Verified in `index.html` (`Sample weather data`, Bengaluru/India static values) |
| City search form with text input | PASS | Verified `#city-search-form` and `input#city-input` in `index.html` |
| Visible label or accessible input label | PASS | Verified `<label for="city-input">Search city</label>` |
| Search button | PASS | Verified native `<button type="submit" id="search-button" disabled>Search</button>` |
| Current-weather card | PASS | Verified `article.current-weather-card` in `index.html` |
| City name, temperature, condition & icon | PASS | Verified `Bengaluru`, `India`, `26°C`, `Partly Cloudy`, `🌤️` |
| Humidity percentage & wind speed | PASS | Verified `65%` Humidity and `12 km/h` Wind Speed in `.weather-metric` |
| Exactly seven forecast cards | PASS | Automated count: `forecastCards: 7` (`Monday`–`Sunday`) |
| Day name, icon, max & min temperatures per card | PASS | Verified in all 7 `<article class="forecast-card">` elements |
| Consistent forecast card CSS class | PASS | All 7 cards use `.forecast-card` (`unusedCssClasses: []`) |
| Flexbox-based layout & CSS custom properties | PASS | Verified `22` `display: flex` containers, `49` custom properties, `171` `var(...)` usages |
| Calm colour palette & readable typography | PASS | Verified `#2563EB`, `#F1F5F9`, `#FFFFFF`, `#0F172A`, `#1E40AF`, system font stack |
| No inline CSS | PASS | Automated check: `inlineStyleCount: 0` |
| Minimum three genuine Git commits | PASS | Verified `5` commits in `git log --oneline` (`4d94bef` through `145ca7c`) |
| GitHub remote push / LinkedIn / SkillMe submission | NOT APPLICABLE | Reserved for Phase 6 / explicit authorization |

## 4. Visual Testing Results (Static Source Inspection vs. Live Browser)

| Component | Static Markup & CSS Audit | Live Browser Rendering |
| :--- | :--- | :--- |
| Header (`.site-header`, `.brand`) | PASS — `WeatherNow`, `City Weather Dashboard`, `⛅` icon, no nav clutter | NOT TESTED |
| Search section (`.search-section`) | PASS — Visible label, placeholder `Enter a city name`, disabled button, `#search-status` notice | NOT TESTED |
| Current-weather card (`.current-weather-card`) | PASS — All sample metrics present, `Sample weather data` pill, contrast verified | NOT TESTED |
| Seven-day forecast (`.forecast-list`) | PASS — 7 `.forecast-card` items, shared class, `Max:`/`Min:` labels | NOT TESTED |
| Footer (`.site-footer`) | PASS — `WeatherNow · Developed by Chinmaya Handi`, sample data note | NOT TESTED |

## 5. Responsive Testing Results

| Viewport / Condition | CSS Breakpoint Coverage (`style.css`) | Live Browser Viewport Check |
| :--- | :--- | :--- |
| `320px` (Small mobile) | Covered by `@media (max-width: 360px)` & `(max-width: 359px)` (1-col forecast) | NOT TESTED |
| `360px` (Android mobile) | Covered by `@media (max-width: 480px)` & `(max-width: 360px)` (2-col forecast) | NOT TESTED |
| `375px` (Standard mobile) | Covered by `@media (max-width: 480px)` (2-col forecast, stacked search) | NOT TESTED |
| `390px` (Modern mobile) | Covered by `@media (max-width: 480px)` | NOT TESTED |
| `414px` (Large mobile) | Covered by `@media (max-width: 480px)` | NOT TESTED |
| `768px` (Tablet) | Covered by `@media (min-width: 640px)` & `(max-width: 768px)` (4-col wrap) | NOT TESTED |
| `1024px` (Small laptop) | Covered by `@media (min-width: 1024px)` (7-card horizontal row) | NOT TESTED |
| `1280px` (Laptop) | Covered by `@media (min-width: 1024px)` | NOT TESTED |
| `1440px` (Desktop) | Covered by `@media (min-width: 1024px)` (`70rem` container) | NOT TESTED |
| `1920px` (Large desktop) | Covered by `@media (min-width: 1024px)` (centered `70rem` container) | NOT TESTED |
| Mobile landscape orientation | Covered by base & `@media (min-width: 560px)` / `(min-width: 640px)` | NOT TESTED |
| `200%` browser zoom | Covered via `rem`/`clamp()` typography & `overflow-wrap: break-word` | NOT TESTED |

## 6. HTML and CSS Validation Results

### HTML (`index.html`) — PASS (Automated Node.js Audit)

- `hasDoctype`: `true`
- `hasLangEn`: `true`
- `hasCharset`: `true` (`UTF-8`)
- `hasViewport`: `true`
- `hasTitle`: `true`
- `hasDesc`: `true`
- `hasCssLink`: `true` (`style.css`)
- `hasJsDefer`: `true` (`script.js` with `defer`)
- `idCount`: `8`, `dupIds`: `[]`
- `h1Count`: `1`, `headingSkip`: `false`
- `tagMismatches`: `[]`, `unclosedTags`: `[]`
- `inlineStyleCount`: `0`, `inlineJsHandlers`: `0`, `externalUrls`: `[]`

### CSS (`style.css`) — PASS (Automated Node.js Audit)

- `braceBalance`: `true` (`104` open / `104` close)
- `definedVarCount`: `49`, `usedVarCount`: `171`, `undefinedVars`: `[]`
- `unusedVars`: `["--color-primary-dark", "--space-12"]` (retained design system tokens from Phases 1/3)
- `importantCount`: `0`
- `overflowHiddenCount`: `0`
- `unusedCssClasses`: `[]`

### JavaScript Placeholder (`script.js`) — PASS

- `node --check script.js` exited with `0`
- `jsPlaceholderOnly`: `true` (comment-only Week 2 placeholder)

## 7. Accessibility Testing Results

| Check | Status | Details |
| :--- | :--- | :--- |
| Semantic landmarks (`header`, `main`, `section`, `article`, `footer`) | PASS | Verified in `index.html` |
| Heading hierarchy (`h1` -> `h2` -> `h3`) | PASS | `h1Count: 1`, `headingSkip: false` |
| Form label & native controls | PASS | `<label for="city-input">` paired with `#city-input`; disabled `#search-button` with `aria-describedby="search-status"` |
| Decorative emoji & text condition treatment | PASS | `aria-hidden="true"` on weather emojis; explicit text for conditions and `Max:`/`Min:` |
| `:focus-visible` & `prefers-reduced-motion` | PASS | Verified in `style.css` (`3px solid #2563EB`, `0.01ms` reduced-motion) |
| WCAG 2.1 colour contrast calculation | PASS | All 15 tested foreground/background pairs computed at `4.76:1` to `17.85:1` via `contrast.js` |
| Live keyboard Tab walkthrough & screen-reader check | NOT TESTED | Interactive browser/screen-reader session unavailable |

## 8. Browser Compatibility Results

| Browser | Status | Notes |
| :--- | :--- | :--- |
| Google Chrome | NOT TESTED | Chrome DevTools remote debugging unavailable (`DevToolsActivePort` `ENOENT`) |
| Microsoft Edge | NOT TESTED | Interactive session not executed |
| Mozilla Firefox | NOT TESTED | Not installed/executed in environment |
| Apple Safari | NOT TESTED | Not available on Windows environment |

## 9. Performance Observations

- **Measured Asset Sizes:**
  - `index.html`: `6,995` bytes
  - `style.css`: `16,566` bytes
  - `script.js`: `173` bytes
  - Total core bundle size: `23,734` bytes (~`23.2 KB`), zero build step.
- **Network Dependencies:** `0` external URLs, `0` external fonts, `0` external libraries, `0` image files (`externalUrls: []`).
- **Lighthouse Audit (Performance / Accessibility / Best Practices / SEO):** `NOT TESTED` (requires live Chrome session).

## 10. Identified Bugs and Applied Fixes

- **Phase 5 Defects Found:** `0` new defects found during Phase 5 static, structural, and contrast audits.
- **Previously Resolved Issues (Commits `63eab97` and `145ca7c`):**
  - Removed `overflow-x: hidden` from `body` and added `min-width: 0` + `overflow-wrap: break-word` across flex items.
  - Fixed tablet/mobile `.forecast-card` flex-basis calculations to keep card widths uniform and prevent narrow-screen crowding.
  - Raised `.weather-metric` background contrast (`rgba(15, 23, 42, 0.18)`) from `4.31:1` to `6.69:1`–`10.10:1` and removed `opacity: 0.9` from `.search-button:disabled` (`4.76:1`).

## 11. Regression Testing Results

- Automated post-audit verification confirmed all Phase 1–4 artifacts remain intact (`index.html`, `style.css`, `script.js`, `docs/wireframe.svg`, `docs/week-1-plan.md`, `README.md`, `.gitignore`, `screenshots/.gitkeep`).
- No Week 2+ features exist (`jsPlaceholderOnly: true`, `externalUrls: []`).

## 12. Remaining Known Limitations

### Intentional Week 1 Limitations (Planned for Week 2+)

- Static sample weather data (Bengaluru, India and fixed 7-day sample forecast)
- City search does not retrieve live weather (`#search-button` disabled with preview notice)
- No temperature unit conversion (`°C`/`°F` toggle)
- No live API integration (Open-Meteo / Geocoding / Geolocation)
- No saved or favourite cities (`localStorage`)

### Environment / Testing Limitations

- Interactive Chrome DevTools checks (Console, Network, 10 viewport widths, 200% zoom, keyboard Tab walkthrough, and Lighthouse scores) and cross-browser tests (Edge, Firefox, Safari) are `NOT TESTED` in this environment and should be verified in a local browser before final submission.

## 13. Final Quality Assurance Status

- **Static Code, Requirement, Structure, Contrast & Git QA:** **PASS** (0 critical/high defects; 5 genuine commits on `master`).
- **Interactive Browser & Multi-Device Rendering QA:** **PENDING / NOT TESTED** (requires manual browser verification or Chrome remote debugging enabled).
