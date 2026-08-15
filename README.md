# Kiothi — Mancala of the Meru People 🇰🇪

An educational interactive tool for understanding game AI, built around **Kiothi**, a traditional Meru mancala board game from the slopes of Mount Kenya, featuring a unique pre-game setup phase, capture protection, and chain captures.

## What Is Kiothi?

Kiothi (pronounced *kee-OH-thee*) is a mancala game played by the **Meru people** of central Kenya. The name means "to place" in Kimeru. It belongs to the ancient mancala family of games, played across Africa for over 1,000 years. Kiothi is distinguished by its pre-game redistribution phase and the *nki* capture-protection system — making it strategically the deepest of the three Kenyan games in this progression.

### How to Play

- **Board**: Two rows of 10 pits (20 total), with 30 seeds per player
- **Setup phase**: Each player picks one pit and redistributes those seeds freely across the board. After setup, all seeded pits are marked *nki* (capture-protected)
- **Goal**: Capture more seeds than your opponent
- **Sowing**: Pick up all seeds from one of your pits and drop them one-by-one — **counterclockwise only** (no direction choice)
- **Relay sowing**: If your last seed lands in a non-empty pit, pick up those seeds and continue in the **same direction**
- **Capture**: When your last seed lands in an **empty pit on your row** and you sowed through the opponent's row, capture the opposite pit's seeds (only if the opposite pit is not *nki*)
- **Chain captures**: If you capture from your **leftmost pit**, also capture consecutive non-empty, non-nki pits beyond the opposite one
- **Nki removal**: Sowing from a pit removes its *nki* protection — a strategic tradeoff
- **Game end**: When a player can't move, the opponent takes all remaining seeds. Most seeds wins!

## What Makes This Different from Shisima/Giuthi?

This is the third game in a progression teaching game AI concepts:

| | Shisima | Giuthi | Kiothi |
|---|---|---|---|
| **Game type** | Alignment (3-in-a-row) | Mancala (sowing + capture) | Mancala + pre-game setup + chain captures |
| **Board size** | 9 positions | 2×6 pits (12 total) | 2×10 pits (20 total) |
| **Sowing direction** | N/A | Player chooses CW or CCW | CCW only (fixed) |
| **State tracking** | Board only | Board only | Board + *nki* flags per pit |
| **Capture rule** | N/A | Opposite pit if empty + crossed | Opposite pit + chain from leftmost, nki-protected |
| **Pre-game** | None | None | Setup redistribution phase |
| **AI search** | Full game tree | Partial + heuristic | Heuristic + *nki* weighting |
| **Key lesson** | Minimax basics | Heuristics + pruning | State tracking + opening theory |
| **Repo** | [shisima](https://github.com/drwjkirkpatrick-web/shisima-game-lesson) | [giuthi](https://github.com/drwjkirkpatrick-web/giuthi-ai-explorer) | This repo |

## What Students Learn

- **State beyond the board** — *nki* flags add a second data layer that must be tracked and reasoned about
- **Opening theory as a mini-game** — the pre-game setup phase teaches strategic planning before the main loop
- **Position-dependent rules** — chain captures only trigger from the leftmost pit, a spatial reasoning challenge
- **Heuristic evaluation with more factors** — capture, position, mobility, and *nki* protection weights
- **Larger search spaces** — 20 pits vs 12 means branching factor explodes; depth-3 already evaluates ~729 positions
- **Tradeoff reasoning** — sowing from a pit removes its capture protection; every move has a cost

## Repository Contents

| File | Description |
|------|-------------|
| `index.html` | Complete interactive Kiothi game with AI visualization (single file, no dependencies) |

## Features

### Interactive AI Visualization
- **AI Move Explorer** — every move the AI considers, shown with its minimax score
- **Heuristic weight sliders** — adjust capture, position, mobility, and *nki* protection weights in real-time
- **Search depth slider** — watch the estimated tree size grow from depth 1 to 5
- **Pre-game setup phase** — redistribute your seeds interactively, with an undo button
- **Nki markers on the board** — protected pits are visibly flagged, so students see the state layer
- **Animated relay sowing** — seeds hop pit-to-pit with cascades shown step-by-step
- **Chain capture display** — multi-pit captures are highlighted in the game log

### Educational Design
- Single HTML file — no installation, no dependencies, works in any browser
- Heavily commented code organized into 7 clearly-labeled sections
- Dark theme matching the other Kenyan game projects

## Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/drwjkirkpatrick-web/kiothi-mancala-lesson.git
   ```
2. Open `index.html` in any web browser
3. During setup: click one of your pits to pick it up, then click pits to redistribute
4. Click **Confirm Setup**, then play against the AI and experiment with the visualization panels

## The 7 Student TODOs

| TODO | Topic | What Students Write |
|------|-------|---------------------|
| #1 | Game state | `createGame()` — initialize the 2×10 board with setup + nki flags |
| #2 | Sowing order | `buildSowOrder()` — the fixed CCW circular path (20 slots) |
| #3 | Legal moves | `getValidMoves()` — find pits with at least 1 seed |
| #4 | Move execution | `executeMove()` — sowing + relay + nki removal + capture trigger |
| #5 | Captures | `checkCapture()` — normal + chain capture from leftmost pit |
| #6 | Evaluation | `evaluate()` — heuristic with capture, position, mobility, nki factors |
| #7 | Minimax | `minimax()` — alpha-beta pruning over a larger search space |

## Progression Path

| Game | Complexity | Key Concept | Status |
|------|-----------|-------------|--------|
| Shisima | ★☆☆☆☆ | Minimax basics | ✅ [Done](https://github.com/drwjkirkpatrick-web/shisima-game-lesson) |
| Giuthi | ★★☆☆☆ | Heuristics + pruning visualization | ✅ [Done](https://github.com/drwjkirkpatrick-web/giuthi-ai-explorer) |
| **Kiothi** | ★★★☆☆ | **State tracking + pre-game setup + chain captures** | **This repo** |
| Bao la Kiswahili | ★★★★★ | Complex captures, tournament AI | Future |

## Cultural Note

Kiothi is a mancala game of the **Meru people** (Ameru), who live on the fertile eastern slopes of **Mount Kenya**. It was first described by the anthropologist **Bernardo Bernardi** in 1959 during his fieldwork among the Meru. The game is traditionally played with **nickernut seeds** (*njodthie* in Kimeru) on a large wooden board with 2 rows of 10 pits called a *boma*.

The name Kiothi comes from the Kimeru verb meaning "to place" — reflecting the deliberate sowing action at the heart of the game. Kiothi is closely related to **Enkeshui**, the Maasai mancala game, and to **Giuthi** of the Kikuyu people; all three share the sowing-and-capture core, but Kiothi is distinguished by its pre-game redistribution phase and the *nki* capture-protection system. The **Kiothi Club** of Meru has historically organized play and preserved the game's rules.

This project aims to celebrate Kenyan cultural heritage while teaching computer science. The game is traditionally played with seeds in holes in the ground or carved wooden boards — no special equipment required, which is part of its enduring accessibility.

## License

Free for educational use.