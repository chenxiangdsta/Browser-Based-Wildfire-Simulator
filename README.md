# Browser-Based Simulation Tools

This repository contains two browser-based HTML simulation tools:

1. `index.html` — Wildfire Spread Simulator
2. `scenario_tool.html` — Scenario Creation and Execution Tool

Both tools are written using plain HTML, CSS, and JavaScript. No external libraries are required.

---

## 1. Wildfire Spread Simulator

The wildfire simulator demonstrates a simple cellular automaton model of fire spread across a forest grid.

### Features

- Forest grid with different cell types:
  - Tree / Vegetation
  - Empty / Dirt
  - Burning
  - Burnt / Ash
  - Water / River
- Wind speed slider affecting fire spread direction and probability
- Rainfall toggle that reduces fire spread probability
- Water river terrain acting as a firebreak
- Start / Pause and Reset controls
- Fire progression chart
- Click-to-add tree clusters

### Purpose

This simulator demonstrates how environmental factors such as wind, rainfall, and terrain heterogeneity can affect wildfire spread.

---

## 2. Scenario Creation and Execution Tool

The scenario tool allows users to create and run simple movement scenarios involving multiple entity types.

### Supported Entities

- Fixed Wing
- Rotary Wing
- Land Vehicle
- Ship

### Features

- Drag and drop entities onto the map
- Edit entity properties:
  - Name
  - Type
  - Velocity
  - Acceleration
  - Turn radius
  - Turning rate
  - Heading
- Random entity generation
- Play, Pause, Stop, and Reset simulation controls
- Random movement based on configured values
- Radius-based colliders
- Collision highlighting
- Collision counter
- Entity selection and deletion

### Random Generation Limit

The random generation count is intentionally capped at a lower value, such as 100, to prevent the browser from freezing during rendering and collision detection.

---

## Running the Project

Start a local web server from the repository folder:

```bash
python3 -m http.server 8000