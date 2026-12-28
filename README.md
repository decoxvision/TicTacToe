# Tic Tac Toe — Ultimate Edition

A **single-file**, zero-dependency, production-ready Tic Tac Toe game built with pure HTML5, CSS3, and Vanilla JavaScript (`index.html`). Works completely offline in any modern desktop or mobile browser.

## Features

- **Modern Glassmorphism UI**: Ambient glowing orbs, crisp SVG icons, responsive mobile-first layout (`100dvh`, safe-area insets), and full **Dark / Light Mode** toggle.
- **Smooth Animations**: Custom stroke-drawn SVG `X` and `O` marks, hover ghost previews, dynamic SVG winning strike line, and lightweight canvas confetti burst on victory.
- **Game Modes**:
  - **vs AI**: Easy, Medium, and **Unbeatable** (Minimax with Alpha-Beta pruning).
  - **2 Players**: Local pass-and-play with customizable player names.
- **Game Variants**:
  - **Classic 3×3**: Traditional Tic Tac Toe.
  - **Infinite (3-Piece Limit)**: Each player can have at most 3 marks on the board—the oldest mark pulses and disappears when the 4th is placed (no draws).
- **Gameplay Utilities**:
  - **Undo Move** (smartly undoes the AI pair in vs AI mode).
  - **Smart Hint** (highlights the optimal move using the Minimax engine).
  - **Starting Turn Selector**: X starts, O/AI starts, or Alternate each round.
  - **Procedural Web Audio SFX** (mute/unmute toggle) and subtle haptic feedback on supported mobile devices.
- **Persistent Stats & History** (`localStorage`):
  - Scoreboard (X wins, Draws, O wins), live win streak, best streak, win rate, and recent match history modal.
- **Keyboard Shortcuts**:
  - `1`–`9`: Play cell
  - `U` / `Ctrl+Z`: Undo
  - `H`: Hint
  - `R`: New round
  - `Esc`: Close modal

## How to Run

Open [`index.html`](index.html) directly in any web browser—no build step, server, or package installation required.

## Project Structure

```text
.
├── index.html   # Complete single-file application (HTML + CSS + JS)
├── README.md    # Documentation
└── .gitignore   # Ignore local workspace metadata
```
