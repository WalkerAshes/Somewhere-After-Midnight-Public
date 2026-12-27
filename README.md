<div align="center">

<a href="https://walkerashes.github.io/Somewhere-After-Midnight-Public/"><img src="docs/media/thumbnail.jpg" width="100%" alt="Somewhere After Midnight: a silver sedan on a wet expressway at night, city towers ahead"></a>

# SOMEWHERE AFTER MIDNIGHT

**No destination, no timer, no score. Just a car, the radio and the road.**

A quiet night driving game that runs in your browser.<br>
A game by **Ahnaf Alvi**

### [▶ Play in Browser](https://walkerashes.github.io/Somewhere-After-Midnight-Public/play/) &nbsp;·&nbsp; [🎬 Watch the Film](https://walkerashes.github.io/Somewhere-After-Midnight-Public/#film)

![Release](https://img.shields.io/badge/release-v1.0.0-ffb066?style=flat-square)
![Platform](https://img.shields.io/badge/platform-desktop_browser-2a3850?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-0.176-2a3850?style=flat-square&logo=threedotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-2a3850?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.4-2a3850?style=flat-square&logo=vite&logoColor=white)
![Rapier](https://img.shields.io/badge/Rapier-0.19-2a3850?style=flat-square)

[The game](#the-game) · [Controls](#controls) · [How it is built](#how-it-is-built) · [System requirements](#system-requirements) · [Credits and copyright](#credits-and-copyright)

</div>

---

## The game

It is a little past two. The city is asleep, the tank is full, and there is nowhere you need to be.

Drive an old sedan through a sleeping city and out into the hills around it. Cross the harbor, take the expressway loop through the tunnel, follow the parkway in the dark, or stay downtown and wait at the red lights.

| | |
|:---:|:---:|
| ![The car on a wet street between brick buildings with lit shop signs](docs/media/harbor.webp) | ![Gloved hands on the wheel, wipers crossing the glass, a street of shops in the rain](docs/media/seat.webp) |
| Breakwater Street, North Harbor | From the driver's seat |
| ![The car in a long tiled tunnel lit by two rows of lamps](docs/media/tunnel.webp) | ![Snow on the roofs and lawns of a street of wooden houses](docs/media/heights.webp) |
| Kestrel Hill Tunnel | Nocturne Heights in winter |
| ![A dry country road at night leading to a gas station](docs/media/junction.webp) | ![The map of the whole region](docs/media/map.webp) |
| Halcyon Junction | The whole region, as the M key shows it |

<sub>Rendered by the released build, with the on-screen display hidden. The driver's seat and tunnel pictures are frames of the film.</sub>

### What is in it

- **About 60 km of road:** four city districts, three small towns, an expressway loop with numbered exits, a parkway through the hills, bridges and a tunnel.
- **Three kinds of midnight:** quiet, rainy and winter. You can change the weather while driving, and grip changes with it.
- **Two cameras:** behind the car, or the driver's seat with working instruments, wipers and hands on the wheel.
- **Traffic** that waits at lights and stop signs, merges and goes around you.
- **Three radio stations** with original music.
- **No missions, police, races or accounts.**

### The film

[A 24-second film](https://walkerashes.github.io/Somewhere-After-Midnight-Public/#film) of one drive. The game rendered every picture. The driving and the cameras were scripted.

## Controls

| Key | Action |
|---|---|
| <kbd>W</kbd> or <kbd>↑</kbd> | Accelerate |
| <kbd>S</kbd> or <kbd>↓</kbd> | Brake to a stop. Press again to back up |
| <kbd>A</kbd> <kbd>D</kbd> or <kbd>←</kbd> <kbd>→</kbd> | Steer. Tap to nudge, hold to turn |
| <kbd>Space</kbd> | Handbrake |
| <kbd>F</kbd> | Hold this speed. Any pedal lets go |
| <kbd>C</kbd> | Behind the car, or the driver's seat |
| <kbd>X</kbd>, held | Look behind |
| <kbd>M</kbd> | Whole map |
| <kbd>G</kbd> | Show or hide the way to the expressway |
| <kbd>H</kbd> / <kbd>V</kbd> | Headlights / wipers |
| <kbd>P</kbd> / <kbd>N</kbd> | Radio / next station |
| <kbd>R</kbd> | Back to the nearest lane |
| <kbd>U</kbd> | Hide or show the display |
| <kbd>Esc</kbd> | Pause, weather, sound, steering, picture quality |

If the car turns too gently or too quickly for you, change **Steering** in the pause menu: Gentle, Normal or Quick.

## System requirements

Developed and tested on **one computer**: a Windows 11 laptop with a Ryzen 7 8840HS and integrated Radeon 780M graphics.

| | |
|---|---|
| Browser | Chrome, up to date, with WebGL 2 and hardware acceleration. Edge uses the same engine but was not tested separately |
| Firefox, Safari, macOS, Linux | Not tested |
| Phones and tablets | Not playable: the game needs a keyboard |
| Medium picture quality on that laptop | About 60 frames per second in rain |
| High picture quality on that laptop | About 56 frames per second on the expressway in rain |
| Older computers | Choose Low |
| Download | About 40 MB on the first visit |

If the game says that it cannot draw the city, turn on *Use graphics acceleration when available* in the browser's settings and reload.

## How it is built

No game engine: a program written for this one place, in TypeScript on top of Three.js.

| Part | Made with |
|---|---|
| Picture | [Three.js](https://threejs.org) with WebGL 2 and lighting written for this game |
| Collision | [Rapier](https://rapier.rs) (WebAssembly) |
| Program | TypeScript and [Vite](https://vite.dev) |
| Models | [Blender](https://www.blender.org) scripts, Poly Haven kits and cars by Daniel Zhabotinsky |
| Sound | Web Audio, with recordings and sounds computed while you play |

A few decisions that shaped it:

- **One road network.** The same data builds the roads, the map, the signs, the traffic and the way back to the lane, so they cannot disagree.
- **A baked volume of light that follows the car** instead of hundreds of lamps, so a street full of lights costs no more than an empty one.
- **The city is built while you drive.** Streets are generated in a background thread, tile by tile, from a fixed plan.
- **Tires, not rails.** The car runs on a tire and suspension model at 120 steps a second.
- **Only files.** The game needs no server program, no account and no outside service.

This repository holds the finished game and its website, in [`docs`](docs). It was developed separately.

## Status

Finished in December 2026 as an independent learning project. It is not perfect, and no further development is planned. Things you may notice:

- The middle distance of the city is made of simple shapes, and some districts look alike.
- Cars do not dent.
- A car that leaves the road in winter has very little grip.
- It was tested on one computer and in one browser.

## Credits and copyright

**A game by Ahnaf Alvi.** Made with the help of Claude, my programming assistant.

Car models by [Daniel Zhabotinsky](https://sketchfab.com/DanielZhabotinsky) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified). Buildings, street props and ground from [Poly Haven](https://polyhaven.com) (CC0).

© 2026 Ahnaf Alvi. The game is free to play, but it is not open source: please ask before copying, changing or reusing it. The details are in **[LICENSE.md](LICENSE.md)**.

Parts made by others keep their own licences: **[CREDITS.md](CREDITS.md)**, [licence texts](THIRD-PARTY-LICENCES.txt).
