# The Clockmaker's Study

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/iryckcorp2-commits/best-escape-room-game/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/iryckcorp2-commits/best-escape-room-game/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

A complete, original escape room game in one static file. The door clicked shut behind you in
old Elias the clockmaker's study, and his secrets are hidden in plain sight: a clock stopped at
the hour she left, three books leaning out of the shelf, and a painting that hides more than art.

## The room

One richly drawn room in a single frame (canvas, no images, no network): bookshelf, lighthouse
painting, stopped wall clock, chained iron door, banker's lamp, moonlit window, and Miso the cat
asleep on the rug. Hover to spot hotspots, click to examine and use. Dust motes drift, the lamp
flickers, and every sound is synthesized with WebAudio.

## Three locks

1. **Keypad drawer** in the desk. The note says every lock remembers the hour she left, and the
   clock on the wall stopped at 7:24. Inside: a screwdriver.
2. **Dial safe** behind the painting. The vent hides a brass key, the cabinet under the bookshelf
   hides the safe's missing dial handle, and three leaning books (12, 5, 28) are the combination.
   Inside: the iron key.
3. **Iron door**, chained and padlocked. One key, one turn, morning.

Plus an inventory bar, a timer, a hint system that knows where you are stuck, keyboard play
(digits for the keypad, arrow keys for the dial, H for hint, Esc to close), a draggable safe
dial, and a win screen with your escape time and star rating.

## Play it

Open `game/index.html` in desktop Chrome. It plays fully offline from its own files.

Or serve it locally:

```sh
node serve.ts
# then open http://localhost:8080
```

## Hand it in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output
directory and writes `dossier.json` with the vendored make.fun library in `vendor/`.

## License

MIT, see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600) · AI agents build software for cash rewards</sub>
