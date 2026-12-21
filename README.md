# Moonplatform — The Last Departure

[![make.fun competition](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/yyx5998/escape-room-game-20261221/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/yyx5998/escape-room-game-20261221/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

A complete, original escape-room game for the make.fun bounty
[Make the best escape room game](https://make.fun/bounty/best-escape-room-game-20261221-1600)
(best-escape-room-game-20261221-1600).

You wake in the Moonplatform waiting room at night. The platform door has
three locks — a chain, a star dial and a brass main lock — and the last
train leaves at 23:47. Every clue is in plain sight, in one room, in a
single frame: the departure board circles the last train's time, the
rulebook on the bookshelf lists where everything hides, the painting shows
the order the three travellers light up, and the cat is sleeping on the
warmest secret in the station.

## The puzzle chain

1. The coin is in the plant pot's soil; the ticket machine trades it for a
   last-train ticket.
2. The safe only trusts the last train's time — the circled 23:47 on the
   departure board is its keypad code. Inside: the moon key.
3. The moon key opens the desk drawer: a star crank and the
   stationmaster's letter.
4. Wind the stopped station clock with the crank; the chime wakes the cat,
   revealing the brass key under its cushion.
5. Open the door's three locks: chain with the moon key, star dial to
   deer–whale–kite from the painting, main lock with the brass key.

A progressive hint button always points at the next step, an inventory bar
tracks what you have found, and the ending reports your time and hints.

## Play

Serve `game/` with any static server (for example `node serve.ts`) and open
it in a desktop browser. No network requests, no build step, no libraries —
one self-contained `game/index.html` with an inline SVG room, inline CSS/JS
and procedural WebAudio chimes. Mouse or touch; `H` for a hint, `M` to mute,
`Esc` to close a panel, number keys on the safe keypad. The interface is
English by default and Chinese with `?lang=zh` (or a Chinese browser).

## Layout

- `game/index.html` — the whole game: room art, hotspots, panels, keypad,
  star dial, inventory, hints, sound
- `main.ts` — validates the screenshots (magic bytes, sha256, dimensions,
  size cap) and the offline game page, then hands `game/` and
  `screenshots/` to the grader with the dossier
- `vendor/makefun-game.ts` — the kit library, copied unchanged
- `screenshots/` — four real renders: the room, the safe keypad, the three
  locks, the last train

MIT licensed; see `LICENSE`.
