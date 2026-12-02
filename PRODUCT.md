# Product

<!-- impeccable:product-schema 1 -->

> Written by `/impeccable init` on 2026-12-02 without a live interview. Facts come from `README.md` and `index.html` (cited). Lines marked *(inferred)* are readings of that evidence, not confirmed answers; open items are marked **[unverified — ask Marius]**.

## Platform

web

## Users

- Primary: Eva, the child the game was made for ("A pastel five-in-a-row game made for Eva", `README.md`). **[unverified — ask Marius]** age range and reading level.
- Secondary: a second player on the same phone (two-player mode), and family members on the family ladder (`README.md`).
- Situation *(inferred)*: mostly played on a phone; the README describes the two-tap placement designed for phones on the larger boards and home-screen install on iPhone.

## Product Purpose

A bilingual (Romanian and English) Gomoku, five in a row, played against Robi, the computer, or by two players on one phone, on three board sizes and with four computer levels (`README.md`). Success *(inferred)*: Eva can win at her level, then moves up a board or a level.

## Positioning

*(inferred)* A family game with a named computer opponent (Robi) whose levels go from forgiving (Easy misses some threats on purpose) to genuinely strong (Master searches for forced wins), inside the same Romanian-first world as Eva's Sudoku. **[unverified — ask Marius]**

## Operating Context

- Browser game served by GitHub Pages from the root of `main` (`README.md`); can be added to the iPhone home screen with its own icon (`manifest.webmanifest`, `icons/`).
- Players pick a name; unnamed play uses "Musafir" (guest) (`index.html`).
- The page tolerates running inside a Claude artifact viewer (`index.html` calls `window.claude?.hot` when present); unlike Eva's Sudoku it has no shared artifact ladder.

## Capabilities and Constraints

- Modes: against Robi, or two players on the same phone.
- Boards: *Primii pași* 9×9, *Exploratoare* 13×13, *Campioană* 15×15.
- Computer levels easy / medium / hard / master, worth 1 to 4 stars per win; a two-player win is worth 1 star.
- Freestyle rules: five or more in a row wins.
- Helpers switchable on the start screen: threat warnings (opponent's 4 in a row or open 3), hint, undo.
- On 13×13 and 15×15 a first tap shows a see-through stone and a second tap places it.
- **Known constraint:** Robi's search runs on the page's main thread, so the screen pauses while Master thinks (about 1.8 s per move) (`README.md`).
- **Storage and privacy:** players, stars and wins live only in `localStorage` per device; no accounts, no server, no tracking (`README.md`).
- **Single-file build:** `index.html` holds everything, no build step, no dependencies apart from two Google Fonts with system fallbacks (`README.md`).
- Merging to `main` publishes the live game.

## Brand Commitments

- Name: "Eva's Gomoku · Gomoku-ul Evei" (`README.md`); manifest name "Gomoku-ul Evei", short name "Gomoku" (`manifest.webmanifest`).
- Sister app of Eva's Sudoku (`README.md`, and the design note at the top of `index.html`: "sibling of Eva's Sudoku"); the two games share conventions, so changes to one should be considered for the other.
- Computer opponent is named "Robi" (`index.html`).
- Bilingual RO/EN; the page opens in Romanian (`index.html`: `lang="ro"`).
- Home-screen icon replaced in commit `d135378`.

## Evidence on Hand

- Game copy in Romanian and English inside `index.html`.
- Playtest result in `README.md`: in 14 games against Hard, Master won 12, lost 0, drew 2. This is the only performance figure; do not quote other numbers.
- No testimonials or usage data exist; do not invent any.

## Product Principles

*(inferred from the README; confirm with Marius)*
1. A child can win: easy levels and helpers make winning reachable, and helpers stay optional.
2. Robi plays honestly at each level; a stronger level is genuinely stronger.
3. Big enough to hit on a phone: placement must never misfire on small points.
4. Family data stays on the family's own devices.
5. Zero build, zero dependencies: one file.

## Accessibility & Inclusion

Observed in `index.html`, not a confirmed standard: ARIA labels and states (`aria-pressed`, `aria-live`, `aria-modal`), `prefers-reduced-motion` and `prefers-color-scheme` handling. **[unverified — ask Marius]** keyboard play is not documented in the README (unlike Eva's Sudoku); whether to commit to a target such as WCAG 2.2 AA.
