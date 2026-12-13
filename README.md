# Massive CarPlay

A modern, Titanium Glass styled in-vehicle CarPlay tablet for FiveM (QBCore) featuring real-time 3D driving visualization, Autopilot, multi-step driverless Auto-Park, vehicle telemetry, quick GPS shortcuts, and synchronized in-car radio.

## Features

- **Real-Time 3D Driving Display (Three.js)**
  - Live speed, gear indicator (`P R N D`), fuel/range status, in-game clock, and street name
  - Dynamic road width (1 / 2 / 4 lanes), real-time road curvature, uphill/downhill slope, and lane-to-lane offset tracking
  - Live nearby traffic & pedestrian detection with real vehicle colors, dimensions, headlights, and turn signals
  - Dual-layer LiDAR environment & terrain scanning
  - Light & Dark Titanium Glass themes
- **Autopilot**
  - Autonomous driving to your map waypoint with 3 selectable modes: `LUDICROUS`, `SPORT`, and `CHILL`
  - Automatically brakes and disengages upon arrival
- **Multi-Step Driverless Auto-Park**
  - Top-down overhead camera with interactive parking spot & multi-step route selection
  - Player exits the vehicle while the car drives through each step, parks realistically, shuts off the engine, and locks the doors
- **Vehicle Controls & Telemetry**
  - Live engine health, body health, fuel, temperature, and 4-tyre status
  - Engine, doors, neon toggles, and Cruise Control speed limiter (`60 / 90 / 120 / 180 km/h`)
- **Quick GPS & Synchronized Radio**
  - One-click waypoints to the nearest Mechanic, Hospital, Gun Shop, Dealership, Police Station, and Airport
  - Synchronized YouTube/MP3 vehicle radio with volume control and saved playlist support

## Dependencies

- [qb-core](https://github.com/qbcore-framework/qb-core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [xsound](https://github.com/Xogy/xsound) *(optional, required for vehicle radio)*
- [LegacyFuel](https://github.com/InZidiuZ/LegacyFuel) *(optional, falls back to native fuel)*

## Installation

1. Download and place the `massive-carplay` folder into your server's `resources` directory.
2. Add the following line to your `server.cfg`:
   ```cfg
   ensure massive-carplay
   ```
3. Restart your server or run `refresh` and `ensure massive-carplay`.

## Controls

| Key | Action |
| --- | --- |
| `F6` (or `/carplay`) | Open / Close CarPlay (while inside a vehicle) |
| `H` | Toggle mouse cursor focus on the tablet |
| `ESC` | Close CarPlay |

### Auto-Park Controls
| Key | Action |
| --- | --- |
| `WASD` | Move parking target |
| `Left Click` | Add parking step (up to 6 steps) |
| `Q / E` | Rotate parking angle (`Shift` for fine rotation) |
| `X` | Flip orientation 180° |
| `Enter` | Confirm & start driverless parking |
| `Right Click` | Undo last step / Cancel |

## License

MIT License
