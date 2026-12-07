# Techfest Notebook — 3D Interactive Concept Site

An interactive 3D web experience styled as an engineer's lab notebook, built with **Three.js** (`r128`) and vanilla HTML/CSS/JavaScript for the **Techfest "Build in 3D" challenge** (IIT Bombay).

## Live Demo

**[View Live 3D Demo](https://sn7449932-dev.github.io/3D-Techfest-Web/)**

## Features

- **Lab Notebook Aesthetic**: Fixed graph-paper background with parallax scroll, punch holes, paper grain overlay, masking-tape ticker, taped note cards, and hand-drawn SVG doodles.
- **3D Scroll-Driven Camera Fly-Through**: Smooth `CatmullRomCurve3` camera interpolation across 6 zones:
  - **Cover** — Interactive Techfest Core (icosahedron, wireframe shell, orbiting spheres & rings)
  - **Experiment 01: Robotics** — Interlocking extruded 3D gears
  - **Experiment 02: AI & Code** — 3D network graph with instanced nodes and live data pulses
  - **Experiment 03: Aerospace** — Procedural canvas-textured cel-shaded planet with rings, moon, and satellite
  - **Experiment 04: Build & Exhibit** — Animated 7×7 grid of cel-shaded cubes
  - **Conclusion** — Polygonal portal tunnel leading to `techfest.org`
- **Cel-Shaded + Ink Outline Rendering**: Custom `MeshToonMaterial` with nearest-neighbor gradient map and inverted-hull ink outlines.
- **Interactive Raycasting**: Hover and click ("poke") 3D scenes to boost animations, spawn ripple waves, and display toast notes.
- **Accessibility & Responsive Design**: Side navigation rail, mobile-friendly layout, and `prefers-reduced-motion` support.

## Running Locally

Open `index.html` (or `Techfest Notebook.html`) in any modern browser with WebGL enabled, or serve the folder with any static HTTP server:

```bash
npx serve .
```
