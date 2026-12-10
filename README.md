# L.U.N.A. – Lunar Landing Site Navigator

A web tool that shows, for any point on the Moon and any date from 2027 to 2066, whether the Sun and the Earth
stand above the real terrain horizon. Built in two days at the NASA Space Apps Challenge 2026.

| | |
|---|---|
| **Event** | NASA Space Apps Challenge 2026, Local Event Berlin, 14–15 November 2026, challenge *Lunar Landing Site Navigator* |
| **Team** | TerraBits, four people |
| **Live** | https://luna.terrabits.space |
| **Stack** | JavaScript (ES modules), three.js r169, Python for the server and data preparation |
| **Status** | finished, state of the submission on 15 November 2026. Jury result: not known |
| **License** | MIT |

## The problem

A lander near the lunar south pole needs sunlight for power and a line of sight to Earth for direct radio contact.
Both depend on the terrain around the landing site and change with the date. If a launch slips by a few weeks, the
same site can lie in shadow for months.

## Checked and not checked

| Check | Result |
|---|---|
| Sky against JPL Horizons observer tables, 18 comparison points | largest deviation 0.0054° (target 0.1°) |
| Frame conversion MOON_ME to MOON_PA, 20,000 points | RMS 5.7 m with the conversion, 91 m without |
| Horizon from LDEM64 against the 5 m profile, Connecting Ridge | mean difference 0.32°, largest 1.6° |

**Not checked:** the computed shadows against dated LROC images or QuickMap. What is checked is the sky against
Horizons and the calculation against itself. Results are point values: on a polar ridge a few hundred metres change
the answer. The page therefore names, for every number, the ground it rests on.

## What the tool does

- **System view:** the Moon as a relief mesh from NASA LOLA elevation data, with the Sun and the Earth where NASA
  JPL Horizons has them. A click marks a point.
- **Info card per point:** elevation of the Sun and the Earth above the terrain horizon, visible share of each disc,
  time to the next rise or set, longest darkness and longest loss of Earth contact in the chosen time span.
- **Limits as an area:** a maximum number of hours of darkness and a maximum number of hours without Earth in view
  mark the part of the Moon that meets both conditions.
- **Terrain view:** 200 × 200 km around the point in true proportions, with cast shadows and maps of mean sunlight
  and Earth visibility.
- **Comparison and delay:** several points side by side, and the question of how many days of launch delay a site
  can take.
- **Guided demo and tutorial:** 24 steps around a landing on 7 November 2027. After a 90-day delay the same site
  lies without sunlight for 4,273 hours.

## How it calculates

1. **One frame.** Everything is in MOON_ME. The global LOLA raster is in MOON_PA and is converted with the rotation
   of the NAIF kernel (up to 875 m on the ground).
2. **Sky.** Hourly positions of the Sun and the Earth from JPL Horizons (DE441), 350,641 hourly values from 2027 to
   2066, linearly interpolated in between.
3. **Horizon.** 360 values per point, one per degree of azimuth, from rays along great circles with exact spherical
   geometry. Ground data in this order: 5 m profile, LDEM64 block (474 m), global grid, sphere.
4. **Visibility.** The share of the Sun's or the Earth's disc above the horizon line. A body counts as in view from
   50 %.

The calculation in `core/` needs neither the page nor three.js and runs in the browser and in Node.

## My contribution

45 of the 63 commits on `main` are mine (as of 16 November 2026). In substance:

- the integrated page: system view, info cards, time bar, comparison table, area filter with web workers
- the calculation modules in `core/` and the data files
- terrain view, guided demo and tutorial
- documentation and merging the team branches

The first 3D viewer and the first backend were written by a teammate and went into `tools/` and `view/`. The project
page lists my role as *Product Vision & UX/UI*. That was the split at the start; implementing the integrated page
was added over the weekend and can be read from the Git history.

**Use of AI:** the page was developed with Claude Code (Anthropic). Almost all of my commits name Claude as
co-author. That is how about 8,800 lines in 51 files came together in roughly 24 hours; I have not read that volume
line by line. My part was the product idea, the structure, the decisions on the method and the checks in the table
above: they are what is verifiably validated in this project.

**Where it fits:** a web project with no connection to embedded systems. It answers a planning question, namely how
much launch delay a landing site can take. I show it as an example of how I check a computed result against
reference data and state its limits.

## Run it

The page loads data files, so it cannot be opened by double-click.

```bash
python tools/serve.py --open      # opens http://127.0.0.1:8080/
```

On Windows, double-click `start.bat` (Python 3.10 or newer). Terrain in full resolution for any point also needs
`numpy`, `rasterio` and the global LOLA raster (715 MB, not in the repository).

## Layout

| Path | Content |
|---|---|
| `core/` | Calculation: frames, sky, terrain, visibility |
| `view/` | three.js scenes: the Moon and the terrain view |
| `index.html`, `landing*.js` | The page with cards, search, time bar, demo and tutorial |
| `tools/` | Python: local server and data preparation |
| `docs/` | Project documentation with method, sources and limits |

## Data and sources

NASA JPL Horizons (sky), NASA PGDA LOLA (terrain; Barker et al. 2023), NASA SVS CGI Moon Kit (imagery), NASA/SDO
(Sun), Yale Bright Star Catalogue (stars). The data keep the terms of their sources. The full list is in the
project documentation.

## Team and origin

This repository is my copy of the team repository
[Timbelom/TerrabitsHackathon](https://github.com/Timbelom/TerrabitsHackathon), with the full history of everyone
involved. Built by team TerraBits: four students with the roles concept and presentation, 3D modelling and data
engineering, product vision and interface, delivery and operations.
