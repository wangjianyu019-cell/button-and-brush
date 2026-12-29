# Button & Brush

An original top-down curling game for the browser. You play crimson against a rival
skip in gold over a four-end match: eight stones per team per end, hammer to the team
that did not score, free-guard zone, hog-line rule, real curl, sweeping, and
stone-on-stone physics. The rival plans every shot by simulating candidate draws,
guards, freezes and takeouts, then picking the line that leaves the best position.

One self-contained file — `game/index.html` — with no libraries, no network requests
and no external assets. All art is drawn on canvas; all sound is synthesised with
WebAudio (ice rumble, stone clack, brush swish, scoring chime).

## Play

- Open `game/index.html` in desktop Chrome, or serve it: `node serve.ts` then
  <http://localhost:8080> (Node 22.18+).
- **Aim** with the mouse — the dotted line previews the delivery, bending with the turn.
- **A / D** (or ← / →) sets the turn: which way the stone curls. ↑ / ↓ nudges the line.
- **Hold** mouse or Space to charge the weight meter (GUARD / DRAW / HIT ticks are
  marked), **release** to throw.
- **Sweep** while your stone slides: hold mouse or Space and scrub side to side.
  Sweeping cuts friction and straightens the curl — carry the stone that extra metre,
  and watch the glossy brush trail melt into the ice.
- **F** fast-forwards a sliding stone, **M** toggles sound, **R** restarts after a match.

## Rules implemented

- Alternate throws, 8 stones each; team without the hammer throws first.
- Closest stones to the button score, one point each, one team only; blank ends keep
  the hammer where it is, otherwise the hammer passes to the team that did not score.
- Hog-line rule: a stone that stops short of the far hog line without touching another
  stone is removed.
- Free guard zone: before the fifth stone of an end, an opponent guard between the hog
  line and the house cannot be removed from play — if it is, the position is restored
  and the delivered stone is removed.
- Stones finishing past the back line or outside the side lines leave play.
- Four ends; the end-by-end scoreboard, hammer and stones remaining are always on screen.

## Entry layout (make.fun)

- `main.ts` — Node 22 program that hands the entry in (copies `game/` and
  `screenshots/` to `/output`, writes `dossier.json` via the vendored library).
  Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- `vendor/makefun-game.ts` — copied from the competition kit unchanged.
- `game/index.html` — the whole game.
- `screenshots/` — 4 real renders of the game (see `shots.json` for the `?shot=`
  scenes that stage them deterministically).
- `serve.ts` — tiny static server from the kit, for local play.
- `DOSSIER.md` — design notes. `transcripts/` — session transcripts, attached at
  submission time.

## License

MIT — see `LICENSE`.
