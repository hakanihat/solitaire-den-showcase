# Solitaire Den

<p align="center"><img src="media/cover.png" alt="Solitaire Den cover" width="820"></p>

**Ten solitaire games in one app: eight classics and two originals.** Every deal is guaranteed winnable, every game has three difficulty levels, and an interactive tutorial plus a solver-backed hint system help new players.

### ▶ [Play on Y8](https://www.y8.com/games/solitaire_den)

Desktop and mobile, mouse and touch. Solo project: game design, code, visual design and release.

> The source code is private. This repository is a showcase of the game.

## The games

| Game | Easy | Medium | Hard |
|---|---|---|---|
| Klondike | Draw 1 | Draw 3 | Draw 3, three passes |
| Spider | 1 suit | 2 suits | 2 suits, hardest verified deals |
| FreeCell | 4 cells, gentle deals | 4 cells | 3 cells |
| Pyramid | Unlimited passes | 3 passes | 2 passes |
| TriPeaks | Open, K↔A wraps | Hidden, K↔A wraps | Hidden, no wrap |
| Golf | K↔A wraps | No wrap | No wrap, nothing on a King |
| Yukon | Gentle deals | Classic | Russian (same suit) |
| Scorpion | Open, any card to gap | Classic | Classic, harder deals |
| **Meridian** | 3 free cells | 2 free cells | 1 free cell |
| **Gemini** | Open, K↔A wraps | Hidden, K↔A wraps | Hidden, no wrap |

### Two original games

- **Meridian**: every suit builds from both ends at once, up from the Ace and down from the King, and finishes where the two meet. Each suit becomes a small routing puzzle.
- **Gemini**: two pyramids above two waste piles, the Sun and the Moon. Any uncovered card can go on either twin, which turns TriPeaks-style luck into planning.

## Screenshots

| | |
|---|---|
| <img src="media/menu.png" alt="Menu"> | <img src="media/klondike.png" alt="Klondike"> |
| <img src="media/spider.png" alt="Spider"> | <img src="media/freecell.png" alt="FreeCell"> |
| <img src="media/pyramid.png" alt="Pyramid"> | <img src="media/tripeaks.png" alt="TriPeaks"> |

## Under the hood

- **Phaser 3 and TypeScript**, with a pure TypeScript game model (no engine code) shared by the UI, the tests and the build scripts
- **One rules class per game**: dealing, legal moves, layout, difficulty, tutorial and theme each live in one file per variant
- **A generic solver**: depth-first and best-first search with a transposition table. It verifies that every shipped deal is winnable, and the unit tests replay every deal.
- **Hint AI**: a cache of winning lines, a live search and dead-end detection, so hints never lead into a loss
- **Undo** grouped with automatic moves, tap-to-move with smart destination choice, and cards that can't be played greyed out
- **Portal integration**: web portal SDKs (CrazyGames, Playgama, Y8), plus privacy-conscious gameplay telemetry (no player IDs or deal seeds) used to find where players got stuck
- **Performance**: per-frame work cut for smooth play in fullscreen on phones

## Contact

Made by **Hakan Mehmed**. Questions or job offers: reach out through my [GitHub profile](https://github.com/hakanihat).
