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
  (it decays after 6 seconds). Each find pays 100 × combo.
- **Endgame escalation** — once only the last 3 differences remain (the
  counter turns mint and reads `LAST 3 — FINDS REFUND +5s`), every find
  claws **+5 seconds** back: the smallest clues pay for their own hunt.
- **Perfect bonus** — clear a scene with zero wrong clicks for **+250**
  on top of the time bonus (10/second left), so careful looking beats
  frantic clicking. **Stars** rate every clear 1–3: finish / ≥80%
  accuracy / no hint spent with a fifth of the clock still in hand —
  time, errors and hints each move the needle.
- **Retention** — best stars and best score per scene persist in
  `localStorage` between visits. The title screen's scene buttons carry
  their earned stars and best score (★ 11 / 18 in the start screenshot,
  carnival still untouched), the clear card stamps its stars in one by
  one with a NEW BEST badge when you beat yourself, and finishing all
  six scenes reports your total out of 18 stars. There is always a
  concrete star left to chase.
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

## Six scenes, 52 differences

| Scene | Differences | Clock | What changes |
|---|---|---|---|
| Lantern Harbor at dusk | 5 | 90s | striped sail, lighthouse lamp, a vanished gull… |
| Alpine Observatory | 7 | 105s | crescent moon fills, telescope swings, aurora doubles… |
| Desert Caravan | 7 | 110s | the sun grows, tent gains stripes, a pot appears… |
| Kyoto Alley in autumn | 9 | 130s | shop renumbers itself, cat flicks its tail, wheel grows… |
| Sunken Temple | 11 | 150s | statue opens its eye, fish thin out, a pearl waits… |
| Midnight Carnival | 13 | 170s | fireworks never come, wheel star dies, popcorn appears… |

All 52 differences by kind: colour 11 · missing 7 · added 6 · pattern 6 ·
count 5 · light 5 · flipped 4 · resized 3 · letter 2 · shape 2 ·
moved 1. The carnival finale mixes nine kinds in one scene — crescent
moon fills, balloons and fireworks vanish, the ticket booth respells
itself TICKETZ, a popcorn cart materialises on a chalked pitch. Early scenes change big things, late scenes change small ones;
the clock grows with the count so pressure comes from looking, not from
an unfair timer — and the endgame refund (above) rewards finishing.

**Colour-blind friendly by construction.** No difference is colour
alone: every colour swap also changes pattern or shape on the changed
side — the sail and scarf gain stripes, blanket dots become diamonds,
the cactus flower grows two extra petals, maple canopy gains pale
speckles, soda cans gain a diagonal stripe, gems sparkle, coral tips
turn pale, the gondola gains stripes, the carousel horse gains spots,
the cotton candy gains a white swirl. Found is always ring + check, wrong is always an X, the
hint is a circling firefly (motion, not hue). Hit circles stay generous
(≥30px, plus a 16px "ALMOST!" near-miss buffer) so the game tests
looking, not pixel-hunting. Full keyboard play: arrows + Enter, Tab
switches picture, Z lens, H hint, M mute, ? help.

Each clear awards 1–3 stars (finish / ≥80% accuracy / unaided with a
fifth of the clock left) plus a time bonus of 10 points per second
left; best stars and score per scene are saved in `localStorage` and
shown on the title buttons, 18 stars in all. Time running out keeps
your score and offers a retry — no lives-out frustration.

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

**Every scene breathes, identically.** A synchronised ambient layer
animates all six dioramas: a gull flock crosses the harbor dusk over
twinkling water glints, alpine stars sparkle and a shooting star arcs
every few seconds, desert birds circle a thermal while sand streaks
skim the crests, maple leaves drift the whole Kyoto alley, a fish
school ribbons through the temple blue, and the carnival string-light
halos breathe while bunting flutters. The ambient pass is a pure
function of scene, time and seed with no access to the mutation set,
so both panels receive pixel-identical animation by construction — it
can never fake a difference or hide one (a recording-context test in
`tests.mjs` proves identical draw calls on both panels, and different
ones a second later). Screenshot poses freeze time, so the hand-in
shots are perfectly reproducible.

## Run it

```sh
node serve.ts          # then open http://localhost:8080
node tests.mjs         # headless engine tests
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build the dossier
```

Screenshot poses for the hand-in: `?shot=start|play|hint|hard&seed=1` —
each is a real game state with markers on found differences, several
still unfound, and the remaining counter in frame. The four shots each
show a different selling point: 1-start the title/attract harbor with
the story strip half-lit and saved stars + best scores on the scene
buttons (★ 11 / 18), 2-play Kyoto mid-hunt with the dual magnifier
lens open and combo x4, 3-hint the Alpine hint firefly circling a
hiding difference, 4-hard the Midnight Carnival finale endgame — 10
found, last-3 refund counter lit, combo x5, 22 seconds on the clock.
