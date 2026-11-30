# Velocity Rush 3D

**An endless, scenic 3D driving simulator** built with C++, OpenGL and FreeGLUT.
Made for the *CSE 4022 – Computer Graphics & Image Processing Lab*.

<p align="center">
  <a href="https://github.com/JakuarOvi/VelocityRush_3D/raw/refs/heads/main/velocityRush3D.exe">
    <img src="https://img.shields.io/badge/▶-PLAY%20NOW-brightgreen?style=for-the-badge&logo=windows" alt="Play Velocity Rush 3D">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/JakuarOvi/VelocityRush_3D/raw/refs/heads/main/freeglut.dll">
    <img src="https://img.shields.io/badge/⬇-DOWNLOAD%20FREEGLUT-blue?style=for-the-badge" alt="Download FreeGLUT">
  </a>
</p>

> **Windows:** Download `velocityRush3D.exe` and `freeglut.dll`, keep both files in the same folder, then run the executable.

The road, hills, mountains and trees are generated from the distance you have driven, so the drive never ends and nothing is stored in memory.

## Screenshots

### Main Menu

![Main menu](VelocityRush_3D/img/menu.jpg)

### Day Drive

![Day drive](VelocityRush_3D/img/day.jpg)

### Sunset

![Sunset](VelocityRush_3D/img/sunset.jpg)

### Rainy Weather

![Rain](VelocityRush_3D/img/rain.jpg)

### Night with Headlights

![Night](VelocityRush_3D/img/night.jpg)

### HUD and Boost

![HUD and boost](VelocityRush_3D/img/hud.jpg)

## Features

- **Endless procedural world:** road curve, hills, mountains, trees and reflector posts, all made from noise and sine waves
- **3 cars:** Aurora GT (sedan), Falcon RS (sports), Bison X (SUV), with spinning wheels, steering and body roll
- **Realistic driving:** automatic 5-speed gearbox, engine torque curve, drag, engine braking, slope effect, speed-sensitive steering, body pitch
- **Autodrive:** the car drives itself and slows down for bends
- **3 cameras:** third person, first person, free orbit (mouse drag and wheel)
- **3 weather types:** sunny, foggy, rainy (fog, rain particles, wet-road shine, grey sky)
- **Day-night cycle:** sun, moon, stars, sunset glow, clouds, automatic headlights with light beams
- **HUD:** speedometer, rev counter with gear, distance, mini-map with turn warnings, boost bar
- **Extras:** coins that charge a boost, best-distance record, menu and pause screen, live synthesized engine sound

## Controls

| Key | Action |
|---|---|
| `ENTER` | Start from menu |
| `W` / `S` or Up / Down | Throttle / brake |
| `A` / `D` or Left / Right | Steer |
| `SPACE` | Boost (charged by coins) |
| `T` | Autodrive on / off |
| `C` | Camera: 3rd person / 1st person / free |
| `F` | Weather: sunny / foggy / rainy |
| `N`, `,` `.` | Freeze day-night cycle, change time of day |
| `H` | Force headlights |
| `1` `2` `3` | Pick car (or Left / Right in menu) |
| `P` / `R` / `M` / `ESC` | Pause / restart run / menu / pause then quit |

## Build

**Windows – Code::Blocks (MinGW)**

1. Install FreeGLUT for MinGW.
2. Create a Console Project and add **all** `.cpp` files from `src/` and the `.h` files from `include/`.
3. Add the include path `include/`.
4. Linker settings, in this order: `freeglut`, `glu32`, `opengl32`, `winmm`, `gdi32`.
5. Build and run. Keep `freeglut.dll` next to the `.exe`.

**Windows – Visual Studio**

1. Install FreeGLUT with vcpkg: `vcpkg install freeglut:x64-windows`.
2. Add all `.cpp` files to an empty C++ project. Link `freeglut.lib`, `glu32.lib`, `opengl32.lib`, `winmm.lib`.

**Linux / macOS** (no engine sound, audio is Windows only)

```bash
# Ubuntu: sudo apt install freeglut3-dev libglu1-mesa-dev
make
./velocity_rush
```

> If your graphics driver refuses 4x MSAA, remove `GLUT_MULTISAMPLE` from `glutInitDisplayMode` and the `glutSetOption` line in `main.cpp`.

## Project structure

One file pair per feature:

| Feature | Files |
|---|---|
| Entry point, GLUT setup | `main.cpp` |
| Shared data and helpers | `game_state.h`, `common.h`, `mathutil.h` |
| Noise | `noise` |
| Road curve and terrain height | `road` |
| Physics, gearbox, autodrive, coins | `simulation` |
| Cameras | `camera` |
| Frame render order | `renderer` |
| Keyboard and mouse | `input` |
| Sun, moon, sky colours, weather | `environment`, `sky`, `lighting` |
| Cars and headlights | `car`, `headlights` |
| Terrain, road surface, trees | `terrain`, `road_render`, `trees` |
| Coins and rain | `coins`, `rain` |
| HUD, speedometer, mini-map, menu | `hud`, `hud_util`, `speedometer`, `minimap`, `menu` |
| Engine sound | `engine` |
| Textures and display lists | `resources` |
| Best-distance save | `persistence` |

```text
VelocityRush_3D/
├── src/                  # .cpp files
├── include/              # .h files
├── img/                  # images used in this README
├── Makefile
└── README.md
```

## Notes

- Uses only the OpenGL fixed pipeline and FreeGLUT. GLEW, GLM and stb_image are not needed. The road and terrain texture is generated at startup.
- Out of scope: dynamic shadows, reflections, volumetric clouds, traffic and multiplayer (the car has a simple blob shadow).

## Author

**JakuarOvi**, CSE student, Bangladesh.
