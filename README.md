# Hexfront

A two-player hex strategy game played on one screen. No luck, no hidden information.

**Play it:** https://shai-ah.github.io/hexfront/

## Features
- Board sizes 4×4, 6×6, 8×8 and 10×10
- 20, 30, 40 or automatic soldiers per player
- Optional turn timer (10, 20 or 30 seconds)
- Sound effects, animations and light/dark themes
- A single HTML file with no build step

## How to play
On your turn, do one of these: **move**, **rotate**, **build** a stronghold, or **pass**.

- A tile can only move or attack the way it faces.
- Attacking from the side or back destroys the enemy tile, whatever its size.
- A head-on attack needs more soldiers than the defender.
- You can jump over one of your own strongholds.

**Win** by removing all enemy strongholds, or by leaving your opponent with no free soldiers while you hold more strongholds.

Full details are in the [rules](rules.pdf). Bot test results are in the [simulation report](simulation-report.pdf).

## Run it locally
Download `index.html` and open it in a browser. The web font needs an internet connection; without it, a system font is used.

## Project status
This is prototype v3, described by rules document v7. It has been tested with bots, but has had no human playtests yet. Stalemates are a known problem on boards of 6×6 and larger.

## Feedback
Please open an issue with ideas or bug reports.
