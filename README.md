<p align="center"><img src="logo.svg" alt="NOTUS logo" width="120"></p>

# NOTUS Airfoil Lab

A browser-based airfoil and small-aircraft design workbench. Everything is in one file, `index.html`: open it in any modern browser, with no install, server or build step.

## What it does

| Page | Contents |
|---|---|
| **GUIDE** | 21-step design walkthrough from mission to CFD. Each step has symbol explanations and textbook pointers. |
| **AIRFOIL** | Viscous panel solver (linear-vortex panels + integral boundary layer with eᴺ transition) giving polars: Cl, Cd, Cm, Cl max, transition points |
| **FLOW** | Live flow picture with separation, stall and turbulence (discrete-vortex wake), skin friction and pressure distributions. Set airspeed, chord and altitude (to 47 km) and compare what each one changes. Shock waves and wave drag up to Mach 1.2 (Euler solver coupled to the boundary layer) |
| **DATABASE** | 119 categorised airfoils with coefficient tables computed by the NOTUS solver (not wind-tunnel data), filters and pickers |
| **PLANE** | Vortex-lattice wing + tail, span loading, stall, stability, trim, performance; winglets, sharklets and raked tips; save/load your own aircraft |
| **EXPORT** | STL geometry for CAD (full aircraft, mm) or CFD (half model, m) with the size shown before download, section points for SolidWorks and Fusion, AVL input, and a CFD setup sheet (mesh y⁺, turbulence inlet values) |
| **FORMULAS** | 26 live hand-calculation cards, compared with the solver. Every symbol is explained, and a searchable *Symbols & units* glossary is included. |
| **VALIDATION** | Solver results against reference polars, and a shock-wave check against published codes and wind-tunnel data |

## Run it

- **Online:** see the GitHub Pages link in the repository's *About* section, if Pages is enabled.
- **Locally:** download `index.html` and open it. Some browsers limit very large local files, so if a page stays blank, serve the folder instead:
  ```
  python -m http.server 8000
  ```
  Then open http://localhost:8000.

Your aircraft and guide progress are saved in the browser's local storage only.

## References

The theory is cited inside the app by chapter, section and equation number. No text, figures or tables from these books are reproduced.

- J. D. Anderson Jr., *Fundamentals of Aerodynamics*, 5th ed., McGraw-Hill, 2011.
- J. Katz & A. Plotkin, *Low-Speed Aerodynamics*, 2nd ed., Cambridge University Press, 2001.

Each formula card also names its original method sources (Raymer, Drela/XFOIL, Thwaites, Hoerner, USAF DATCOM and others).

## Data credits

Airfoil coordinates come from the **UIUC Airfoil Coordinates Database** (M. Selig, University of Illinois at Urbana-Champaign), normalised to unit chord.

## Limitations

This tool is for preliminary design and teaching. Highly cambered high-lift sections (e.g. S1223) are over-predicted in lift. Forces beyond stall are rough estimates, and the moving wake is a 2D illustration that does not feed back into the numbers. Shock-wave results (FLOW page only) are steady and 2D: drag reads about 11% low against the RAE 2822 wind-tunnel cases, and lift past shock stall is an upper limit. Confirm final designs with CFD or wind-tunnel data.
