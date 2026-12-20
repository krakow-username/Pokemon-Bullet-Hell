# Pokémon Bullet Hell

A 2D bullet hell fan game written in Java with [Processing](https://processing.org/). You play as Deoxys, clear waves of Minior and Jirachi mini-bosses, and then survive a multi-phase boss fight against Rayquaza.

<!-- TODO: add a 10-15 second gameplay GIF at docs/gameplay.gif and show it here with ![Gameplay](docs/gameplay.gif) -->

## Features

- **Two stages:** a wave stage with Minior and Jirachi mini-bosses, then a Rayquaza boss stage with its own intro
- **Bullet hell boss fight:** varied attack patterns and difficulty that ramps up as the fight goes on
- **Player abilities:** movement, shooting, and a teleport on a key press
- **Game states:** intro, game, boss intro, boss fight, pause and game over screens
- **Sprite animations and particle effects** for the player, enemies and explosions
- **Progress bar** that tracks your score toward the boss stage

## How it's built

About 1,100 lines of Processing (Java) across 16 files, written by hand in the pre-generative AI era, organized with object-oriented design:

- `GameObject` is the base class. `Ship` (the player), `Bullet`, `Astroid` (Minior), `Jirachi`, `Rayquaza` and `Particle` all extend it, so the main loop can update and draw every object the same way.
- A simple state machine (`mode` with `INTRO`, `GAME`, `BOSSINTRO`, `BOSSFIGHT`, `PAUSE`, `GAMEOVER`) switches between screens.
- A small `Gif` helper class plays frame-by-frame sprite animations.

## How to run

1. Install [Processing 4](https://processing.org/download).
2. Download this repo and open `astroids/astroids.pde`.
3. Press **Run**. No extra libraries are needed.

## Controls

| Key | Action |
| --- | --- |
| W / Up | Move forward |
| A, D / Left, Right | Turn |
| Space | Shoot |
| T | Teleport |

## Objectives

- **Stage 1:** Destroy floating Minior and the Jirachi mini-bosses while keeping your health up.
- **Stage 2 (boss):** Dodge Rayquaza's bullet patterns and defeat it.

---

Fan project made for learning. Pokémon and its characters are trademarks of Nintendo, Game Freak and The Pokémon Company. This project is not affiliated with or endorsed by them.
