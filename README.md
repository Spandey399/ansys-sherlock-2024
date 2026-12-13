<h1 align="center">Ansys Sherlock 2024 - PCB Reliability Simulation Software for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat" alt="Release 2026"></p>

<p align="center"><i>Ansys Sherlock 2024 - PCB life prediction, thermal stress simulation, vibration fatigue, solder joint reliability</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Sherlock 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Open Install Guide</h2>

<p align="center">
  <a href="https://spandey399.github.io/ansys-sherlock-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Physics-based PCB life prediction tool that simulates thermal, mechanical, and vibration stress on electronic assemblies.
* Import a PCB layout, assign materials and load profiles, then run a life-cycle simulation.
* Get predicted time-to-failure maps, solder joint fatigue plots, and component risk rankings after the run completes.

## First 3 clicks

1. Click **File > New Project** and name your analysis project.
2. Click **File > Import > PCB Layout** and select your board file (ODB++, IPC-2581, or Gerber).
3. Click **Analysis > Run Life Cycle** to launch the default thermal and vibration simulation.
​
## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+N | New project |
| Ctrl+O | Open existing project |
| Ctrl+S | Save project |
| Ctrl+Shift+I | Import PCB layout |
| F5 | Run life cycle analysis |
| F6 | Stop analysis run |
| Ctrl+M | Open material library |
| Ctrl+L | Load profile manager |
| Ctrl+R | Open results viewer |
| F1 | Open help documentation |
​
## Next steps

* **Material library** - Add custom CTE, modulus, and fatigue parameters for your specific laminates and solders.
* **Load profiles** - Build a custom thermal cycle or vibration PSD matching your product's field environment.
* **Report export** - Configure the results summary to output predicted life charts for design reviews.

## FAQ

### Can Sherlock import my existing CAD board file directly?
Sherlock imports ODB++, IPC-2581, Gerber, and CSV part lists. Native CAD translation requires the Ansys ECAD translator add-on.

### Does the simulation need a thermal map from another tool?
Not required, but you can import thermal maps from Ansys Icepak or CFD results to improve accuracy for thermal cycling predictions.

### How long does a typical life cycle analysis take?
Small boards finish in minutes on a standard workstation. Large assemblies with many components may take 30 minutes or more depending on mesh density.
​
## Notes

Ansys and Sherlock are trademarks of Ansys, Inc. or its subsidiaries. This page is an independent quick-start reference and is not affiliated with or endorsed by Ansys, Inc.

<!-- m:fbbbebe4dd -->
