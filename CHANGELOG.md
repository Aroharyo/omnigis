# What's new in OmniGIS

User-facing release notes, newest first. Each version's installer and user guide are on the
[Releases page](https://github.com/Aroharyo/omnigis/releases).

## [Unreleased]

## 1.7.0 — 2026-12-22

The geology release: sections, contacts and structural analysis, plus curves, better scans and GPS maps, and your project on a phone.

**Download:** `OmniGIS-Setup-1.7.0.exe` (per-user install, no admin rights), with a new user guide. Check it with `SHA256SUMS.txt`.

### New

- **Section studio:** geological cross-sections and terrain profiles along any line, with apparent dips, units at depth, faults,
  drill traces and samples. PDF and SVG as vectors, JPG.
- **Contacts from the terrain:** from strike and dip (rule of V), for volcanic deposits, and for intrusions in hills.
- **Structural analysis:** ten views in one window, among them grade continuity by direction with the trends beside the main one, Fry,
  fault slip and stress, slip and dilation tendency, and fracture networks.
- **Pen:** Bézier curves for lines and polygons; edit any shape as a curve.
- **Control points** for scanned maps, with the error of the fit. Pictures without a position ask how to place them.
- **Google GEM-15** elevation (15 m) in Download data.
- **Visync:** a light copy of the project for OmniField on a phone or tablet. OmniField needs a version that opens it.

### Changed

- One **Clip** tool replaces three: features, grids and pictures, by layer, map view, box, drawn area or typed limits.
- The **KMZ for handheld GPS units** follows the rules those units expect.
- The search finds more and lists the best match first.

### Fixed

- Interpolate, Hillshade, Shaded relief, Watershed analysis, Landforms and Lineaments run at once with their default settings.

Projects from earlier versions open unchanged. One new web address (`storage.googleapis.com`, only for GEM-15) is in the IT pack.

## 1.6.1 — 2026-12-19 (first public release)

The first public download. Same features as 1.6.0, prepared for release: the program is packaged with release hardening
and the installer carries a proper licence. Your projects, files and settings are unchanged.

**Download:** `OmniGIS-Setup-1.6.1.exe` (per-user install, no admin rights). Check it with `SHA256SUMS.txt`. For IT,
`OmniGIS-1.6.1-IT_Pack.zip` has the network inventory, policy examples and bill of materials. A 1.6 user guide will follow.

### Features (from 1.6.0)

- **Download data:** 27 satellite and environment products in six groups, each showing its cell size in metres and its
  time span: radar, imagery, elevation models, fire and vegetation, land cover, rainfall and land surface temperature.
- **Geophysics:** gravity and satellite-altimetry grids for your map area.
- **Workspaces:** save the map display (layers shown, order, symbology, labels, view, base map) under a name and switch with
  a double-click.
- **Rule-based symbology:** colour, size and symbol by field values; legends now show the values and rule filters.
- **Multidirectional hillshade** with six light directions; the older four-light method stays available.
- New web addresses (used only when you start these downloads, never in Offline mode) are listed in the IT pack.

## Earlier versions (not released publicly)

- **1.5.x (Nov–Dec 2026):** projects saved as a small file plus a data folder (fast saves on OneDrive), connections to web
  map services, SQLite and GeoPackage import, Save layer as, Secure mode with three network modes, a network log and an IT
  policy file, a memory report and much lower memory use.
- **1.0 (Nov 2026):** layer properties, symbol library, labels, layouts with grids and overviews, 3D view, drillhole
  sections, topology checker, hydrology, landforms, lineaments, satellite downloads.
- **0.1 (Nov 2026):** first test version.
