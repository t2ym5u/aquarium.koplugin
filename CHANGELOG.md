# Changelog

All notable changes to this project will be documented in this file.

## [1.4.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.4.0] - 2026-12-09

### Added
- "Zoom in on the board" in the menu when the grid's cells are under 7 mm,
  which happens with the largest grids in landscape (10×10: 6.3 mm): a part of
  the board drawn bigger (cells about 9 mm), moved by dragging (game-common's
  `board_zoom.lua`). Smaller grids, and the board with the zoom off, draw
  exactly as before. The column clues (top) and the row clues (left) stay in
  view, and Hint moves the view onto its cell.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) now reach the grid and the tank walls this board draws itself.
  Thin grid lines draw exactly as before.

### Fixed
- Taps, holds, Undo, Check and Reveal repainted the board widget alone
  instead of the screen (a board is not a window, so only the status line
  update made them show); `test_refresh_spec.lua` checks it.

## [1.3.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved, best time per size and level, and
  the streak of days with a puzzle solved. A puzzle solved with a hint or with
  the solution shown does not count. A Daily Challenge solved is reported to
  the Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.2.9] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.2.8] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.2.7] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.2.6] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.2.5] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.4] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.3] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.2] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.1] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.2.0] - 2026-11-04

### Changed
- Medium and Hard puzzles live up to their level more often: when hiding
  clues at random leaves a grid too easy, the generator digs it again,
  looking for the clues whose absence calls for reasoning on whole rows
  and columns. On 8×8 and 10×10 virtually every Medium and Hard puzzle
  now needs it (16% of 8×8 Medium puzzles did not); on 6×6, 45% of Medium puzzles
  (was 13%) and 69% of Hard ones (was 64%). Still never any trial and
  error.
- Faster generation: each attempt to hide one more clue starts from what
  the generator already worked out instead of solving the puzzle from
  scratch, and a tank layout is tried with several water levels. The
  search is now capped by a fixed amount of work, so a 6×6 puzzle takes
  at most about 0.04 s on a desktop (Hard was up to 0.06 s; roughly 1 s
  on a Kobo); 8×8 and 10×10 Hard from up to 0.04 s to 0.03 s and 0.02 s.
  Puzzles for a given seed (Daily Challenge) differ from 1.1.0.
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-04

### Changed
- Faster puzzle generation, same puzzles: the logic solver that proves each
  puzzle has exactly one solution now handles a tank's remaining levels all
  at once and remembers what it already worked out for a row, and the
  generator no longer rebuilds every row and column for each clue it tries
  to hide. Hard went from up to 0.15 s to 0.06 s on 8×8, 0.10 s to 0.04 s
  on 10×10 and 0.10 s to 0.06 s on 6×6 on a desktop (roughly 3.5 s → 1.5 s
  on a Kobo); Medium 10×10 from 0.09 s to 0.03 s.
- A progress bar shows while a puzzle is being generated, when it takes
  more than a moment (needs game-common 1.12.0).

## [1.0.4] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.0.3] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.2] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.1] - 2026-11-02

### Fixed
- Hard puzzles needed one-step trial ("assume this level, see if it breaks"),
  which on paper plays as guessing. No level needs it any more: Hard now
  draws smaller tanks and hides more clues (about 5 of 16 at 8×8), and is
  always solvable by line reasoning alone. Medium hides fewer clues (2–3)
  so it stays between Easy and Hard.

## [1.0.0] - 2026-10-30

### Added
- First release: Aquarium puzzles in 6×6, 8×8 and 10×10, Easy / Medium /
  Hard.
- Generator with a built-in logic solver: every puzzle is proven to have a
  single solution, and its difficulty is the hardest reasoning step the
  solver needed (Easy: line bounds with every clue shown; Medium: exact line
  counting, some clues hidden; Hard: one-step trial, more clues hidden).
- Gravity-aware taps: a dry cell fills its tank up to that row, a wet cell
  drains it below that row. Long-press marks a cell as staying dry.
- Live clue feedback, Check, Hint (two taps), Reveal, Undo, timer, auto-save.
