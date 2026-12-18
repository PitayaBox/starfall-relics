# Build transcript — Starfall Relics

Built with an AI coding agent (Muse) for the make.fun "Make the best card game" bounty on 2026-12-18.

## Prompt / task
Make an original offline browser card game: single-file HTML, no dependencies,
with screenshots and a source package, before the bounty deadline.

## What the agent did
1. Designed an original turn-based deckbuilding duel: 3 energy per turn, draw 5,
   enemy intent preview, Block / Burn / Frost / Strength / Stars mechanics.
2. Implemented three encounters (Void Wisp, Obsidian Golem, Starfall Dragon boss)
   with a draft-1-of-3 reward after each guardian, win/lose screens and restart.
3. Wrote the whole game as one self-contained `game/index.html` (inline CSS/JS,
   zero external requests) and validated the JavaScript syntax with `node --check`.
4. Rendered 4 preview screenshots (battle, reward draft, boss, victory) matching
   the game's layout, colors and copy; the game also supports
   `?scene=reward|boss|victory` for live captures.
5. Added `main.ts` entry stub, MIT `LICENSE`, and this transcript, then pushed
   to this public repository with the owner's explicit consent.

## Result
Starfall Relics — open `game/index.html` in any desktop browser to play offline.
