# sandcastle

Feasibility spike for rebuilding the Steam game *Sandcastle* (Bubblebird Studio) in a browser
with a real physics simulation.

Open `prototype.html` directly in a browser. No build, no dependencies, no server.

## What it simulates

Sand at rest lives in a heightfield; sand in motion becomes real particles.

- **Heightfield** — two RGBA32F ping-pong targets hold `{sand height, water depth, moisture,
  suspended sediment}` per cell, plus a flux target. Four fullscreen passes per substep:
  brush/tide forcing, Mei et al. 2007 virtual-pipes flow, water advance with erosion and
  semi-Lagrangian sediment transport, then moisture-dependent angle-of-repose slumping.
- **Grains** — up to 65,536 particles under gravity, drag and wind. How far they scatter is a
  function of how dry they are: dry grains leave fast and wide, bounce on impact and blow
  downwind; damp grains barely hop and stick where they land. A grain withdraws its mass from
  the cell it left and deposits it where it lands, both through one additive ledger texture,
  so the beach neither gains nor loses sand.

## Controls

Drag to use the current tool. Right-drag orbits, wheel zooms, space pauses.

`Wall (drag)` and `Tower mould` do not add sand — they pack what is already there up to a
shape and raise its moisture, which is why moulded walls stand and loose piles do not.
A stroke keeps the ground height it started on, so re-stamping a spot cannot grow a tower
without limit.

## Query parameters

- `?n=256` — sim grid size (default 512). **Debug knob only.** Talus is a slope in cells, so
  the effective angle of repose shifts with the grid; 512 is the tuned resolution.
- `?test=1` — runs a mass-conservation self-check on the slump rule, result in `window.__test`.

## Scripting hooks

`window.__brush`, `__mould`, `__run`, `__sample`, `__totalSand`, `__cam`, `__grainsOn` drive the
sim without a mouse, which is how the physics was measured.

## Known limits

No overhangs, tunnels or arches — a heightfield is single-valued. The shipped game cannot do
these either. Wall *thickness* does not yet affect stability, which is the one advertised
mechanic a pure talus rule cannot express; it needs a compaction channel and a support term.
