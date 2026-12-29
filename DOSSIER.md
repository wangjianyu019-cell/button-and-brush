# Button & Brush — design dossier

**What it is.** A complete curling match in one self-contained `game/index.html`
(~47 KB, canvas, no libraries, no network, no external assets). You (crimson) play
four ends against a rival skip (gold). The sheet is seen from above: pebbled ice
painted once onto an offscreen canvas (9,000 frozen droplets, scuffs, wooden side
boards), the house with its blue/white/red rings and button, centre/tee/back lines,
red hog lines and the hack. The scoreboard is always on screen: end number,
end-by-end scores, both teams' totals, a hammer icon on the team throwing last, and
pips for stones remaining.

**The throw.** Mouse aims the line; a dotted preview simulates the delivery with
friction and curl so you can bend a stone around a guard, and marks the first stone
it would touch. A/D chooses the turn. Holding charges a weight meter ticked at
GUARD / DRAW / HIT weights; releasing delivers. Physics runs at fixed substeps:
ice friction, curl that bites harder as the stone slows (the way real stones behave),
equal-mass near-elastic collisions with ice-spray particles and a synthesised clack.
Stone handles rotate with the turn; granite bodies are speckled with a polished
running band and arena-light shadows.

**Sweeping.** While your stone slides, hold and scrub the mouse (or hold Space):
sweeping melts a film of water — friction drops up to 42% and the curl straightens,
the real sweeper's trade-off. The brush is drawn ahead of the stone, swaying with
your scrubbing, laying a glossy trail that slowly refreezes and fades, with swish
sounds and kicked-up ice spray. The rival's sweepers work their own stone when it is
dying short.

**Rules, faithfully.** Eight stones per team per end, alternate throws, hammer to
the non-scoring team (blank ends keep it), closest-stones scoring with the counting
stones highlighted at the end, hog-line rule, free-guard zone with position restore,
back/side lines removing stones. Title screen, end summaries, final result, restart.

**The rival skip.** Not scripted: for every shot it enumerates candidate draws
(button, behind cover, wings), centre/corner guards, freezes and takeouts on your
best stones, simulates each on a cloned sheet with the same physics, scores the
resulting position (shot stone, counters, guard cover, opponent stones in the house),
and plays the best line with a little execution noise. It will guard a lead, freeze
to your counter, and take out your shot stone when the percentages say so.

**Sound.** All synthesised with WebAudio, no audio files: low granite rumble whose
level tracks stone speed, stone-on-stone clacks pitched by impact, brush swishes,
and a two-note chime when an end is scored. M mutes.

**Screenshots.** `shots.json` lists four `?shot=` scenes (house, sweep, aim, score)
that stage real positions through the game's own rules and freeze them, so every
screenshot is an honest render of play: the crowded house late in an end, a stone
being swept past a guard with its brush trail, the bending aim preview, and the
end-of-end scoring panel with counting stones ringed.
