# Browser-Based Wildfire Simulator

This repository contains two self-contained wildfire simulator demos built with HTML, CSS, and JavaScript.

## Files

- `index.html` — primary simulator version with a responsive UI, live metrics dashboard, and a stacked progression chart.
  - Includes the full modern interface, live percentages, and a fire progression chart.
  - Supports wind speed, rainfall toggle, and water/river terrain.
  - Supports play/pause/reset controls and click-to-plant interactions.
  - Note: it does not currently implement advanced scenario creation entities such as fixed-wing, rotary-wing, land vehicles, or ships, nor drag-and-drop placement or large-scale random entity generation as described in the scenario framework.
- `wildfire.html` — alternate standalone simulator build with the same wildfire spread model and terrain features.
  - Provides the same underlying CA logic with a simpler UI layout.

## Features

- Cellular automaton wildfire model
- Cell states:
  - `0` = Empty / Dirt
  - `1` = Tree / Vegetation
  - `2` = Burning
  - `3` = Burnt / Ash
  - `4` = Water / River
- `Rainfall` toggle that slows fire spread across the grid without stopping it completely
- `Water / River` terrain that never burns and acts as a firebreak
- Wind speed control that biases fire spread in a preferred direction
- Live UI metrics showing healthy, burning, burnt, and water cells
- Dynamic progression chart for fire behavior over time

## How to Run

Open either HTML file directly in your browser, or use a local development server such as VS Code Live Server.

## Controls

- `Start` / `Pause` — run or pause the simulation
- `Reset` — regenerate the terrain and restart the simulation
- `Rainfall` — toggle reduced spread probability
- `Wind Speed` slider — adjust directional spread strength
- Click on the grid to plant a small cluster of trees

## Notes

- `Water / River` is generated during grid initialization and is visually distinct from dirt.
- Rainfall reduces fire spread probability, but does not extinguish the fire instantly.
- Both HTML files are fully self-contained and do not require external dependencies.

