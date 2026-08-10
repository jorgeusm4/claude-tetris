# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A classic Tetris implementation in vanilla JavaScript (ES6+) using HTML5 Canvas. No dependencies, no build step, no package.json — just three files: `index.html`, `style.css`, `game.js`.

## Running the game

There is no build/lint/test tooling in this repo. To run it:

```bash
open index.html              # macOS, works directly (file://)
# or, for a local server:
python3 -m http.server 8000  # then open http://localhost:8000
npx serve .
```

To verify a change works, open `index.html` in a browser (or via a local server) and play the game — there is no automated test suite.

## Architecture

Everything lives in `game.js` (~300 lines) as top-level state and functions — no classes, no modules. Key pieces:

- **Board model**: `board` is a `ROWS × COLS` (20×10) array of arrays. `0` = empty cell, `1`–`7` = a color index identifying which piece locked there (see `COLORS`/`PIECES`).
- **Pieces**: each of the 7 tetrominoes is a square matrix in `PIECES` (index 0 unused/null so piece type == color index). `rotateCW` rotates a shape by transposing + reversing rows; there's no separate rotation-state tracking (SRS-style), rotation always recomputes from the current shape.
- **Collision (`collide`)**: the single source of truth for whether a shape at a given offset is legal (out of bounds or overlapping locked cells). Movement, rotation, ghost-piece projection, and spawn-game-over detection all funnel through this one function.
- **Wall kicks (`tryRotate`)**: on rotation, tries offsets `[0, -1, 1, -2, 2]` against `collide` and takes the first that fits. This is a simplified approximation of SRS wall kicks, not the official kick tables.
- **Game loop (`loop`)**: driven by `requestAnimationFrame`; accumulates elapsed time in `dropAccum` and advances the piece one row (or locks it via `lockPiece`) once `dropAccum >= dropInterval`.
- **Locking a piece**: `lockPiece` → `merge` (writes the shape into `board`) → `clearLines` → `spawn` (promotes `next` to `current`, generates a new `next`, and calls `endGame` if the new piece immediately collides).
- **Scoring/leveling**: `LINE_SCORES = [0, 100, 300, 500, 800]` multiplied by `level`; hard drop awards 2 pts/row dropped, soft drop 1 pt/row. `level` increases every 10 lines, and `dropInterval = max(100, 1000 - (level-1)*90)` ms.
- **Rendering (`draw`)**: clears and redraws the grid, locked board cells, the ghost piece (projected via `ghostY`, drawn at low alpha), then the current piece — all onto the `#board` canvas. `drawNext` renders the `next` piece onto the separate `#next-canvas`.
- **Input**: a single `keydown` listener switches on `e.code` (arrows + `KeyX` for rotate, `Space` for hard drop, `KeyP` for pause) and is gated by `paused`/`gameOver`.

If you change `COLS`, `ROWS`, or `BLOCK` in `game.js`, also update the `width`/`height` attributes of `<canvas id="board">` in `index.html` to match (`COLS × BLOCK` by `ROWS × BLOCK`).

The README (`README.md`, in Spanish) contains a more detailed walkthrough of the game flow and a tunable-parameters table if deeper context is needed.
