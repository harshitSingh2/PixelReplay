# PixelReplay: Script Wars 2026

A 16×16 DOM-grid pixel art studio built with pure Vanilla HTML, CSS, and JavaScript, featuring delegated pointer events, branching Undo/Redo, and animated time-lapse replay.

## Features
- **16×16 Event-Delegated Grid:** 256 cells handled via parent `pointerdown`/`pointermove` listeners with global `pointerup`/`pointercancel` cleanup.
- **Tools & Export:** Color palette, `<input type="color">`, Brush, Eraser, BFS Flood Fill Bucket, gridline toggle, and PNG export.
- **Undo / Redo:** Groups drag strokes into a single action with `Ctrl+Z` / `Ctrl+Y` (`Cmd+Z` / `Cmd+Shift+Z`) shortcuts; new edits clear `redoStack`.
- **Time-Lapse Replay & Persistence:** Replays recorded strokes at `1x`, `2x`, or `4x` while locking edits, and persists board state/history in `localStorage`.

## Run Locally
Open `pixel_replay.html` in any modern browser.

## README Questions

### 1. Undo stack data & duplicate cell drags
Each committed stroke pushes `{ type, changes: [{ index, before, after }] }` onto `undoStack`. During a drag, `strokeChanges` (`Map<index, { before, after }>`) records `before` only on first touch (`if (!strokeChanges.has(index))`) and updates `after`, so revisiting a cell never overwrites its original color.

### 2. Replay source, speed changes & Clear Board
`startReplay()` reads directly from `undoStack` in chronological order. Changing speed (`1x`/`2x`/`4x`) updates `replaySpeed`, and the next `setTimeout` uses the new delay. Clicking **Clear Board** calls `stopReplay()` (canceling `replayTimerId` and setting `isReplaying = false`) before clearing the grid and stacks.

## Demo & Media
- Live URL: _Add deployed link_
- Screenshot / recording: _Add asset path_
