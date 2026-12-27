<p align="center"><img src="assets/banner.svg" alt="Flappy Bird — 8086 Assembly" width="100%"></p>

# Flappy Bird — 8086 Assembly

**A fully playable Flappy Bird built entirely in 8086 assembly — real-mode DOS, VGA Mode 13h, PC-speaker sound, no libraries.**

![8086 Assembly](https://img.shields.io/badge/8086_Assembly-informational?style=flat-square) ![DOS](https://img.shields.io/badge/DOS-informational?style=flat-square) ![VGA Mode 13h](https://img.shields.io/badge/VGA_Mode_13h-informational?style=flat-square) ![DOSBox](https://img.shields.io/badge/DOSBox-informational?style=flat-square)

## Overview

A complete game written in pure 8086 assembly language: graphics rendering, physics, input, sound and game logic implemented directly against DOS real mode and the VGA framebuffer — no sprites, no external libraries. A gameplay recording is included in the repository.

## Features

- **Gameplay** — gravity + flap physics, moving pipes with randomized gaps, collision detection.
- **Progression** — score and high-score tracking, dynamic difficulty scaling (pipe speed grows with score).
- **States** — pause/resume and game-over screens with custom text rendering.
- **Sound** — PC-speaker effects for flap, score and crash.
- **Rendering** — custom pixel/framebuffer drawing in VGA Mode 13h (320×200).

## Demo preview

![Demo preview](assets/demo.svg)

*Animated preview illustrating the project's visuals (not a screen capture). Replace with a real capture when available.*

## Tech stack

- 8086 Assembly
- DOS
- VGA Mode 13h
- DOSBox

## Build & run

Assemble `Flappy Bird in asm/Flappy.asm` with an 8086 assembler (e.g. NASM/TASM/MASM producing a `.COM`), then run it in DOSBox:

```bash
dosbox Flappy.com
```

## Project structure

```text
Flappy Bird in asm/Flappy.asm   the entire game
Flappy Bird in asm/*.mp4        gameplay recording
```

## Status

Complete. Animated demo preview is an illustrative preview in the game's visual style; the included MP4 is a real recording.

---

Built by [Usman Javed](https://github.com/UsmanJ-Graphics) · Graphics programmer & systems developer
