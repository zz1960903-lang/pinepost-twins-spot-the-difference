# Pinepost Twins — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zz1960903-lang/pinepost-twins-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/zz1960903-lang/pinepost-twins-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)


The Pinepost twins paint the same postcard twice — but never quite the same.
**Pinepost Twins** is a complete, original spot-the-difference game that runs
offline in a desktop browser from its own static files. Every scene is drawn
procedurally as SVG by the game's own code: no images, no libraries, no
network requests.

![Gameplay](screenshots/1-play-harbor.jpg)

## The postcards

| Scene | Differences | Mood |
| --- | --- | --- |
| 🏮 **Harbor at Dusk** | 9 | A striped lighthouse, sailboats, bunting, and a cat that may wander off |
| 🏔️ **Alpine Village Morning** | 8 | Chalets, a cable car, a church clock, and one suspicious sheep |
| ⛺ **Forest Camp Under the Stars** | 10 | A tent, a campfire, an owl, a fox, and a sky full of fireflies |

## How to play

- Two near-identical postcards sit side by side. **Click a difference on
  either picture** — found spots get a teal ring and a ✓ on both cards, and
  the big counter shows how many are left.
- **+100 points** per find, and consecutive finds build a streak bonus
  (+20 each step). A wrong click costs points and breaks the streak.
- **Hints** (limited per difficulty) ring one unfound difference in gold.
- Three difficulties: **Casual** (5 hints, generous click radius),
  **Classic** (3 hints), and **Expert** (2 hints, smaller radius, and a
  countdown clock — run out and the twins win).
- Finish a postcard for a star rating (time, mistakes and hints all count),
  a time bonus, and a saved best score per scene and difficulty.
- Keyboard play: arrow keys move a crosshair, **Enter** guesses, **H** hint,
  **P** pause, **R** restart, **1–3** switch scene, **M** mute. Sound
  effects are synthesized with WebAudio — no audio files.

## Run it

```sh
node serve.ts            # then open http://localhost:8080
```

…or just open `game/index.html` in Chrome — it plays from disk, fully offline.

To hand the entry in the way the bounty grader does (copies `game/` and
`screenshots/` to the output folder and writes `dossier.json` with the
vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later for `main.ts`/`serve.ts`; the game itself is
plain HTML/CSS/JS in a single file, `game/index.html`.

## Layout

- `game/index.html` — the whole game (procedural SVG scenes + game logic)
- `main.ts` — entrypoint: copies `game/` + `screenshots/` out, writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `screenshots/` — 4 real renders of the game (gameplay cover first)
- `serve.ts` — a tiny dependency-free static server for local play

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
