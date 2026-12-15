[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/mist260314/spot-the-difference-game/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/mist260314/spot-the-difference-game/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

# SECOND LOOK

**Two pictures. One of them is lying.**

A spot-the-difference game where every difference is a clue: find what
changed, and a gold capsule word lights up in the story sentence at the
bottom of the screen (unfound words wait as dashed slots). Clear the scene and the whole sentence reads true.

![SECOND LOOK](screenshots/2-play.jpg)

## How to play

- The right picture has quietly changed. **Click each difference in either
  picture** — a gold ring with a check stamps both, sparks fly, and the
  counter at the top counts down how many remain.
- Wrong click: −50 points, −3 seconds, combo lost. Re-clicking a found
  ring is free, clicking *just* outside a difference is an "ALMOST!"
  near-miss with no penalty, and a flurry of wrong clicks costs once.
- Find differences in quick succession to build a **combo up to x5**
  (it decays after 6 seconds).
- **Magnifier lens** — press `Z` to toggle (or hold the right mouse
  button, or tap LENS): the lens shows the same spot in *both* pictures,
  zoomed 1.6x, side by side inside one frame, so a change jumps out as
  your eye crosses the gold divider. You can click a difference right
  inside the lens without closing it.
- **Hint firefly** — press `H`: a firefly flies out and circles one
  difference still hiding. Costs a lantern and your combo, never score.
  Clearing a scene earns a lantern back.
- Keyboard: arrow keys move the reticle, `Enter` clicks, `Tab` switches
  picture, `M` mutes, `?` shows help.

## Five scenes, 39 differences

| Scene | Differences | What changes |
|---|---|---|
| Lantern Harbor at dusk | 5 | sail colour, lighthouse lamp, a vanished gull… |
| Alpine Observatory | 7 | crescent moon fills, telescope swings, aurora doubles… |
| Desert Caravan | 7 | the sun grows, tent gains stripes, a pot appears… |
| Kyoto Alley in autumn | 9 | shop renumbers itself, cat flicks its tail, wheel grows… |
| Sunken Temple | 11 | statue opens its eye, fish thin out, a pearl waits… |

Difference types rotate — missing, added, colour swap, moved, resized,
light on/off, pattern, letter/number, flipped, count — and early scenes
change big things while late scenes change small ones. Hit circles stay
generous (≥30px) so the game tests looking, not pixel-hunting. Found is
always ring + check, wrong is always an X: never colour alone.

Each clear awards 1–3 stars (finish / accuracy / no hints) plus a time
bonus of 10 points per second left. Time running out keeps your score
and offers a retry — no lives-out frustration.

## How it's built

Everything is procedural: no images, no fonts, no network requests. Each
scene is drawn twice from the same code (`game/src/scenes.js`); the right
panel applies the level's mutation set, and mutations are data
(`game/src/levels.js`) — position, hit radius, kind, story word — so
what you see, what you can click, and what the tests enumerate cannot
drift apart. The rules live in a pure engine (`game/src/engine.js`) with
no DOM, which is what lets `tests.mjs` play whole levels headlessly.

Sound is WebAudio-synthesised: a soft ambient pad per scene, a chime
that rises with your combo, a thud for a wrong click, a paper whoosh
between scenes. The title screen is an attract mode — the harbor demo
finds its own differences behind the title until you click.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
node tests.mjs         # headless engine tests
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build the dossier
```

Screenshot poses for the hand-in: `?shot=start|play|hint|hard&seed=1` —
each is a real game state with markers on found differences, several
still unfound, and the remaining counter in frame.
