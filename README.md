# niri-shaders

Window open/close animations for [niri](https://github.com/niri-wm/niri).

## blinds01

Thin 45° stripes sweep across the window, odd ones first, then even. Close
plays the same idea in reverse. No fixed colours, so it follows your theme.

## Use

Needs niri 25.11 or later for `include`. Put `blinds01.kdl` next to your
`config.kdl` and add this at the top level, after any `animations` block:

```kdl
include "./blinds01.kdl"
```

## Tuning

Set the speed with `duration-ms` (500 by default). The timing constants are
relative weights, so they always fit it. Open and close have separate copies
of the constants, so edit both.

| Constant | What it does |
|---|---|
| `SEGMENTS` | Number of stripes |
| `GROW`, `GROW_H` | Time for a stripe to reach full width / length |
| `SWEEP` | Time from the first stripe to the last within a group |
| `EVEN_DELAY` | When the even stripes start |
| `FADE` | Alpha fade time per stripe (0 = instant) |
| `GROW_ORIGIN`, `GROW_H_ORIGIN` | Which edge / end a stripe grows from or shrinks to |
| `NEGATIVE_ALPHA` | Strength of a negative flash (0 = off) |
| `AA_PX` | Edge softening, in px |

## Licence

[MIT](LICENSE)
