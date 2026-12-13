<picture>
  <source media="(max-width: 600px)" srcset="assets/banner-compact.svg">
  <img src="assets/banner.svg" width="100%" alt="Samiksha MS — Computer Science and Engineering — Networking, Cybersecurity, Software Engineering. A network graph with a highlighted shortest path in the background.">
</picture>

## About

I am a Computer Science and Engineering student at BMS Institute of Technology and Management (BMSIT&M),
Bengaluru. I like building practical systems where algorithms meet real constraints: networks that fail,
data that arrives late, and decisions that have to be explained. My current focus is on networking
fundamentals, cybersecurity, graph algorithms and the software engineering needed to make such systems
reliable and testable.

## Featured project

<a href="https://github.com/SAMIKSHAMS/VARUNA">
  <img src="assets/varuna/route-planning.jpg" width="100%" alt="VARUNA planning a Chennai to Singapore voyage with live data: four labelled route candidates on a map, voyage settings, distance, ETA, fuel, safety score and indicative CII">
</a>

### VARUNA — ship routing and voyage-safety decision support

[Repository](https://github.com/SAMIKSHAMS/VARUNA) ·
[Architecture](https://github.com/SAMIKSHAMS/VARUNA/blob/main/docs/ARCHITECTURE.md) ·
[Validation report](https://github.com/SAMIKSHAMS/VARUNA/blob/main/docs/VALIDATION_REPORT.md) ·
[![CI](https://github.com/SAMIKSHAMS/VARUNA/actions/workflows/ci.yml/badge.svg)](https://github.com/SAMIKSHAMS/VARUNA/actions/workflows/ci.yml)

A **team project**: weather-, cyclone- and depth-aware route planning between 26 Indian Ocean ports for
seven vessel classes. Research prototype — not a navigation system.

**Problem.** A ship's best route depends on conditions *when it gets there*: forecast sea state along the
way, tropical cyclones that move during the voyage, and enough water under the keel. Shortest-distance routes
ignore these factors, and a tool that silently fills in missing data can present an unsafe route as safe.

**Implemented and tested**

- Four weighted, time-dependent A\* searches over a land-checked maritime graph; each candidate is evaluated
  by one voyage model (wave added resistance, currents, speed over ground, ETA, fuel)
- Live Open-Meteo forecasts read at each waypoint's arrival time, GDACS cyclone tracks and wind radii,
  GEBCO 2020 depth and under-keel-clearance checks, indicative IMO carbon intensity (CII)
- Voyage simulator with en-route monitoring that reroutes, slows down or diverts to a port of refuge when a
  hazard appears
- Explicit data provenance (live, cached, stale, demo, unavailable); unknown depth is never reported as safe

**Stack** — Python, FastAPI, Pydantic, NumPy, SciPy, Shapely · JavaScript, Leaflet, Tailwind CSS ·
GitHub Actions

**Verification** — nine automated test suites and CI on Ubuntu and Windows. A 13-experiment validation
study: A\* matched an independent Dijkstra optimum in 112 of 112 cases; route lengths showed a 6.0 % mean
absolute percentage error against an independent maritime network; the forecast wind VARUNA relies on had a
day-0 mean absolute error of 2.68 kt against airport observations. Nine experiments pass; the four that fail
are documented with their root causes and proposed fixes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/varuna/architecture-dark.svg">
  <img src="assets/varuna/architecture-light.svg" width="100%" alt="VARUNA architecture: a browser single-page app calls a FastAPI backend; the routing pipeline generates candidates with A* search, evaluates them with the voyage model and safety, depth and CII analysis, and selects labelled routes; a voyage monitor re-plans from the vessel position; data come from Open-Meteo, GDACS, GEBCO 2020 and Natural Earth">
</picture>

<details>
<summary><b>More screenshots</b></summary>
<br>
<img src="assets/varuna/dynamic-rerouting.jpg" width="100%" alt="VARUNA rerouting a voyage after a severe controlled test cyclone appears ahead of the vessel: diversion to Port Blair with new turn-by-turn directions">
<br><br>
<img src="assets/varuna/cii-rating.jpg" width="100%" alt="VARUNA indicative voyage carbon intensity panel: attained and required CII, band, total CO2 and vessel capacity">
</details>

## Technical skills

<sub>Technologies and techniques used in my project work. Areas I am still learning are listed separately below.</sub>

**Programming languages**<br>
<img src="assets/skills/languages/python.svg" height="28" alt="Python">
<img src="assets/skills/languages/javascript.svg" height="28" alt="JavaScript">
<img src="assets/skills/languages/html-css.svg" height="28" alt="HTML and CSS">

**Networking and security**<br>
<img src="assets/skills/networking-security/http-rest-apis.svg" height="28" alt="HTTP and REST APIs">
<img src="assets/skills/networking-security/timeouts-retries-circuit-breakers.svg" height="28" alt="Timeouts, retries and circuit breakers">
<img src="assets/skills/networking-security/token-auth-cors-input-validation.svg" height="28" alt="Token authentication, CORS and input validation">

**Algorithms and problem solving**<br>
<img src="assets/skills/algorithms/a-star-search.svg" height="28" alt="A* search">
<img src="assets/skills/algorithms/dijkstras-algorithm.svg" height="28" alt="Dijkstra's algorithm">
<img src="assets/skills/algorithms/graph-modelling.svg" height="28" alt="Graph modelling">
<img src="assets/skills/algorithms/heuristic-design.svg" height="28" alt="Heuristic design">

**Software development**<br>
<img src="assets/skills/software/fastapi.svg" height="28" alt="FastAPI">
<img src="assets/skills/software/pydantic.svg" height="28" alt="Pydantic">
<img src="assets/skills/software/numpy-scipy.svg" height="28" alt="NumPy and SciPy">
<img src="assets/skills/software/shapely.svg" height="28" alt="Shapely">
<img src="assets/skills/software/leaflet.svg" height="28" alt="Leaflet">
<img src="assets/skills/software/automated-testing.svg" height="28" alt="Automated testing">

**Developer tools**<br>
<img src="assets/skills/tools/git.svg" height="28" alt="Git">
<img src="assets/skills/tools/github-actions.svg" height="28" alt="GitHub Actions">
<img src="assets/skills/tools/pip-venv.svg" height="28" alt="pip and venv">
<img src="assets/skills/tools/headless-browser-testing.svg" height="28" alt="Headless browser testing">

## Currently learning

- Computer networking — protocols, addressing and how packets move through a network
- Socket programming
- Network routing algorithms — link-state and distance-vector routing
- Cybersecurity fundamentals
- Systems programming
- Data structures and algorithms
- Open-source development practices

## Contact

[samikshams23@gmail.com](mailto:samikshams23@gmail.com)
