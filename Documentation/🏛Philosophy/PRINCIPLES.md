# Principles — TIME.SmithChart

What the Smith Chart Clock keeps, each with the code that keeps it.

← [Wiki home](../README.md)

| Principle | Kept by |
|---|---|
| **The chart is real RF maths, read as a clock.** Hours, minutes and seconds are reflection coefficients; every readout (SWR, return loss, admittance) is computed from Γ, never drawn by eye. | `swrFromRho`, `rhoFromSwr`, `RADIAL_SCALES` (`js/rf-math.js:426`); `test/smith.test.mjs` |
| **The radially scaled parameter strip is one table.** Each ruler is a row with `rhoOf`/`valueOf`, so the strip and the probe read the same numbers. | `RADIAL_SCALES` (`js/rf-math.js:429`); the test checks every ruler inverts |
| **One implementation.** The page is the clock; the TypeScript port was retired rather than kept in step. | `smith_chart_clock.html`; README "Retired" |
| **The page says what it takes, gives and lets you control.** | `APKSoftapp.describe`, `js/frame.js:476` |
| **A missing capability is reported, not hidden.** Without Web Audio the Audio Tick button resets and shows a problem. | `js/canvas-view.js:139` |

## Where the code bends a rule

- **One page, one script in eight files.** The clock is one classic script cut into `js/` at its own sections (ROAD-3765), loaded in order, sharing one global scope; it is tested headless (`test/smith.test.mjs`).
