<p align="center"><img src="assets/icon.png" width="96" alt="OmniGIS icon"></p>
<h1 align="center">OmniGIS <sub><sup>Spatial</sup></sub></h1>
<p align="center"><b>Edit, analyse and print geology maps on an office laptop.</b></p>
<p align="center">
  <a href="https://github.com/Aroharyo/omnigis/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Aroharyo/omnigis?label=version&color=0AA9C0&style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-33434F?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-0AA9C0?style=flat-square">
  <img alt="Omni Platform stage" src="https://img.shields.io/badge/Omni%20Platform-DISCOVER%20%C2%B7%20MAP-33434F?style=flat-square">
</p>

The 2D map of the Omni Platform: geology maps, sections and field sheets, fast on an ordinary laptop. It opens OmniShed directly and sends maps back to the field for OmniField and GPS units.

## Download

Download `OmniGIS-Setup-<version>.exe` and the user guide (PDF) from the latest release below. This page describes version 1.7.

**→ [Latest release](https://github.com/Aroharyo/omnigis/releases/latest)** · [All releases](https://github.com/Aroharyo/omnigis/releases) · [What's new](CHANGELOG.md)

## What it does

- **Geological sections** along any line: ground from your DEM, map units at depth with apparent dips, faults, drill traces and
  samples; terrain profiles in the same window. Vector PDF and SVG.
- **Contacts from the terrain:** the trace of a plane from its strike and dip (rule of V), limits of volcanic deposits, outlines
  of intrusions in hills.
- **Structural analysis:** stereonet, rose, sets, direction and grade, Fry, fault slip and stress, slip tendency, fracture network.
- **More than 130 tools:** vector, raster, terrain, hydrology, interpolation, geochemistry, structure, drilling, remote sensing,
  network and cartography.
- **Opens your data:** shapefiles, GeoPackage, SpatiaLite, Excel/CSV points, GeoJSON, KML/KMZ, GPX, DXF, GeoTIFF and other
  grids, pictures and scans (placed with control points), OmniShed databases, and web map services (WMS/WMTS, REST map and feature services, WCS, XYZ tiles).
- **Downloads data** for your map area: 28 satellite and environment products (radar, imagery, elevation up to 15 m, fire,
  vegetation, land cover, rainfall, land temperature), plus gravity and satellite-altimetry grids.
- **1,316 map symbols** plus 205 geology patterns, with national map symbols; rule-based symbology by colour, size and symbol.
- **200+ coordinate systems,** including DGN95 and TM-3.
- **Terrain:** multidirectional hillshade, slope and landforms, watersheds and basin morphometry, lineament extraction.
- **Curves:** draw and edit lines and polygons with anchors and handles (Bézier), with tracing and snapping.
- **Workspaces:** save map displays under a name and switch between them.
- **To the field:** a light copy of the project for OmniField (Visync), KMZ maps for handheld GPS units, GeoPDF; plus PDF, SVG and
  GeoTIFF.
- **Fast:** half a million features in the speed test.

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB RAM (16 GB for projects with many large grids or images)
- About 350 MB of disk space for the program (the installer is about 105 MB)
- No admin rights needed (per-user install)
- Internet only if you want online base maps or data downloads

## Install and update

1. Download `OmniGIS-Setup-<version>.exe` from the [latest release](https://github.com/Aroharyo/omnigis/releases/latest).
2. Run it. It installs for your Windows user only, with no admin rights. If SmartScreen warns, choose **More info › Run anyway** (the installer is not code-signed yet).
3. Optional: check the download with `Get-FileHash .\<file>.exe` in PowerShell and compare it with the SHA-256 in the release notes.
4. To update, run the new setup over the old one. Your projects and settings stay.

For IT departments, each release also carries an IT pack: the list of every web address the program can use and what it
sends, policy-file examples that lock the network mode, the software bill of materials and checks you can run yourself.

## User guide

The user guide (PDF) is attached to each release, next to the installer.

## Your data

Offline until you choose otherwise: no account, no licence server, no telemetry and no automatic updates. Online features (base maps, look-ups) work only in the network mode you choose, every web request is written to a log you can read in the app, and an IT policy file can lock the mode.

## Part of the Omni Platform

Collect → Connect → Discover: data is captured once in the field, checked in one database, then mapped, modelled and analysed.

| | App | Stage | Role |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnifield.png" width="22" alt=""> | [OmniField](https://github.com/Aroharyo/omnifield) | Collect | field app (Android) |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnished.png" width="22" alt=""> | [OmniShed](https://github.com/Aroharyo/omnished) | Connect | geological database |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnigis.png" width="22" alt=""> | [OmniGIS](https://github.com/Aroharyo/omnigis) | Discover · Map | 2D maps | ← you are here
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omni3dx.png" width="22" alt=""> | [Omni3Dx](https://github.com/Aroharyo/omni3dx) | Discover · Model | 3D models |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnisyte.png" width="22" alt=""> | [OmniSyte](https://github.com/Aroharyo/omnisyte) | Discover · Analyse | analytics and reports |

More on the platform: **[github.com/Aroharyo](https://github.com/Aroharyo)**

## Support

Found a problem or have an idea? [Open an issue](https://github.com/Aroharyo/omnigis/issues/new) or write to **fajriasfaro@gmail.com**.
Please never attach real project data, coordinates or lab results to an issue.

<sub>© 2026 Aroharyo · fajriasfaro@gmail.com. All rights reserved. This repository holds releases and documentation; the source code is private.</sub>
