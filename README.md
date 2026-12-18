# Wandex — Walking Route Generator

[English](README.md) | [日本語](README.ja.md)

A PWA that generates loop-shaped walking routes around your current location — close to a specified distance, while avoiding retracing the same roads as much as possible.

[Live Demo](https://splendid-belekoy-0768b0.netlify.app/) · [Repository](https://github.com/LIAR0309/Wandex) · [![CI](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml/badge.svg)](https://github.com/LIAR0309/Wandex/actions/workflows/ci.yml)

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=111) ![PWA](https://img.shields.io/badge/PWA-Service%20Worker-5A0FC8?logo=pwa)

## Overview

Wandex turns OpenStreetMap road data into a local walking graph, searches multiple route candidates, and selects a loop that balances target distance, outbound/return separation, and overlap with recent routes.

It is not an app for choosing a walking destination; it is a tool that takes an input like "I want to walk 3 km today" and suggests a route that returns to the starting point.

## Problem

Walking routes tend to end up the same every time, and even on days when you want to change the distance, coming up with a new loop course is a hassle.

## Solution

It fetches walkable roads from your current location and target distance, and automatically generates multiple loop candidates. It evaluates the difference from the target distance, overlap between the outbound and return legs, and overlap with past routes, then displays the candidate that best matches the conditions on a map.

## Features

| Feature | Implementation |
| --- | --- |
| Distance target | Specify a range of 0.5–10 km with a slider |
| Road data | Fetch walkable OpenStreetMap ways/nodes from the Overpass API |
| Route search | Repeated A* searches with random costs on the road graph |
| Loop quality | Reduce overlap on the return leg by penalizing edges used on the outbound leg |
| Route history | Save up to 10 routes on the device and evaluate the overlap rate with past edges |
| Navigation handoff | Generate a Google Maps directions URL including waypoints |
| Installable UI | A PWA with a Web App Manifest and Service Worker |

## Architecture

```mermaid
flowchart LR
    A[Current location + target distance] --> B[Overpass API]
    B --> C[OSM nodes and ways]
    C --> D[Walkable road graph]
    D --> E[A* candidate searches]
    E --> F[Distance and overlap scoring]
    F --> G[Leaflet route display]
    G --> H[Google Maps handoff]
    F --> I[Local route history]
```

## Technical challenges

- Converting OSM node/way responses into a searchable adjacency graph
- Handling API endpoint failures and incomplete road networks
- Adding randomness to A* searches while limiting processing time
- Assigning heavy costs to outbound edges on the return leg to avoid simple out-and-back routes
- Trying multiple directions and distance scales to select a candidate close to the specified distance
- Comparing against edge sets from past routes to reduce re-suggesting the same course

## Tech stack

- HTML, CSS, Vanilla JavaScript
- [Leaflet](https://leafletjs.com/) with CARTO basemap tiles
- [OpenStreetMap](https://www.openstreetmap.org/) data via [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)
- Web App Manifest and Service Worker
- Browser Geolocation and localStorage

## Getting started

Because it uses location information and a Service Worker, serve it over localhost rather than opening the files directly.

```bash
git clone https://github.com/LIAR0309/Wandex.git
cd Wandex
npx --yes serve -p 3000
```

Open `http://localhost:3000` and allow location access when prompted.

## Usage

1. Choose a target distance from 0.5–10 km.
2. Press `ルートを生成` ("Generate route") and allow location access.
3. Check the distance and the overlap rate with past routes.
4. Regenerate if needed, and hand off to navigation via `Google Mapsで開く` ("Open in Google Maps").

## Design / engineering decisions

- **No routing backend:** Everything from fetching OSM data to searching is done in the browser, keeping operating costs down.
- **Multiple Overpass endpoints:** If a single endpoint fails, it tries another endpoint.
- **Penalties instead of hard bans:** Instead of completely banning outbound or history edges, it raises their cost, so candidates remain available even in areas with few roads.
- **Bounded attempts:** It searches while varying direction and distance scale, but sets limits on attempts and timeouts to avoid freezing the UI.
- **Offline shell, online route data:** UI assets are cached, but fetching new road data requires an internet connection.

## Limitations

- It cannot fully determine missing OSM data, private roads, construction, or traffic restrictions. Please prioritize on-site signs and traffic rules.
- Generation may fail due to Overpass API congestion or rate limits.
- Routes do not guarantee optimality or safety.
- Waypoints may be reinterpreted on the Google Maps side and may not exactly match the displayed route.
- Automated tests are not yet in place. Current verification is mainly static checks and manual browser operation.

## Future improvements

- Unit tests for graph construction, A*, overlap rate, and distance scoring
- Filtering/scoring based on road characteristics such as stairs, slopes, sidewalks, and road surfaces
- Sharing/exporting generated results and a history comparison UI
- Diagnostic display of endpoint status, fetch range, and failure reasons
- Verifying distance and route quality using actual walking logs

## License

Source code is available under the [MIT License](LICENSE). Map data is © OpenStreetMap contributors and is available under the ODbL.
