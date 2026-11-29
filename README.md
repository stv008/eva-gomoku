# Eva's Gomoku · Gomoku-ul Evei

A pastel five-in-a-row game made for Eva, in Romanian and English. Sister app of [Eva's Sudoku](https://github.com/stv008/eva-sudoku).

## What's in it

- **Two ways to play:** against Robi, the computer, or two players on the same phone.
- **Three boards:** *Primii pași* (9×9), *Exploratoare* (13×13) and *Campioană* (15×15, the standard Gomoku board).
- **Four computer levels:** easy, medium, hard and master, worth 1 to 4 stars per win. A two-player win is worth 1 star.
- **Freestyle rules:** the first to get five or more stones in a row (across, down or diagonally) wins.
- **Helpers, switchable on the start screen:** warnings that ring the points where the opponent threatens 4 in a row or an open 3, a hint button, and undo.
- On the 13×13 and 15×15 boards a first tap shows a see-through stone and a second tap places it, so small points are hard to miss on a phone.
- **Family ladder:** wins against the computer per level (with the fastest win in moves), two-player wins, and total stars.
- Works on phones, tablets and computers, in light and dark mode. Can be added to the iPhone home screen with its own icon.

## Where scores are kept

Players, stars and wins are saved **in the browser on each device** (`localStorage`). No accounts, no server, no tracking.

## Files

- `index.html` is the whole game: markup, styles and script in one file, with no build step and no dependencies. It uses two fonts from Google Fonts and falls back to system fonts without them.
- `manifest.webmanifest` and `icons/` give the home-screen icon.

## How the computer plays

Every line of five points is scored by how many stones of one colour it holds. From Medium up, Robi always takes a winning point and blocks a four. Easy does so about 9 times in 10, picks loosely among good moves and sometimes misses an open three. Medium plays one of the best-scoring moves (within 10% of the best) and creates double threats. Hard also stops the player's double threats and looks four moves ahead (alpha-beta search). Master thinks for about 1.8 seconds a move: it searches for a forced win by continuous fours (VCF), prefers moves after which the player has no such win within 8 fours (a check cut short by the clock counts as unknown, never as safe), and deepens an alpha-beta search with a transposition table until time runs out. In 14 test games against Hard it won 12, lost 0 and drew 2 (both draws on 9×9 with Hard moving first). The search runs on the page's main thread, so the screen pauses while Robi thinks.

## Publishing

GitHub Pages serves `index.html` from the `main` branch root (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
