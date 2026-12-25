# Character — Smith Chart Clock

← [Wiki home](../README.md)

## What it cares about

It wants a clock that an RF engineer can read as a chart. The chart is drawn with real gradations, and the numbers invert correctly.

## Voice

The comments explain a choice by what the reader sees.

- "The banner is gone: the chart wants the height." (`smith_chart_clock.html:11`)
- "Zoom magnifies the chart radius rather than applying a canvas transform, so line widths and type stay at their natural pixel size" (`js/canvas-view.js`, view section).
- "The dial is round and the canvas is not, so the three corners the probe overlay leaves free carry the time" (`js/lapse-corners.js`, `drawCornerPanels`).
- "`void pivot; // the pivot mark is drawn last, over the arms`" (`js/render-pivot.js`).
- When Web Audio is absent the button goes back and says so, "instead of a tick that never comes" (`js/canvas-view.js`, `toggleAudioTick`).

## Odd choices, and why

| Choice | Reason in the code |
|---|---|
| Arms start at a pivot, not at the centre | The pivot is the centroid of an hour, second and date triangle. Each arm still points at its own rim value (`js/frame.js`, step 5) |
| The Date DNA spiral is off | "decorative, not an RF reading, and it buries the day path" (`js/state-controls.js`, `config`) |
| Layer styles patch `ctx.stroke`, `ctx.fill` and `ctx.fillText` | One wrapper styles each layer, so no draw routine needs a style argument (`js/state-controls.js`, LAYER STYLES) |
| Dark fills keep their colour when a layer is recoloured | Label backing plates must stay dark for legibility |
| Any field can drive any wheel | "point the Day slider at the hour vector and the hour arm starts reading days" (`js/rf-math.js`, `fieldToWheel`) |
| Year radius is the two-digit year over 100 | 2026 sits at 0.26 (`js/rf-math.js`, `handVectors`) |

## Scars and origin

- `URGENT SMITH CHART.md` is the seed note: "This is an urget clock need to make a clcik into a smith chart". It keeps its spelling.
- A 25-file TypeScript port existed beside the page. Nothing imported it. The owner ruled the page canonical, and the port was removed on 2026-10-30.
- The single page script was cut into eight files at its own section headings (ROAD-3765).
