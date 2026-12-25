# Contracts — Smith Chart Clock

← [Wiki home](../README.md)

The page has no network interface of its own: no MQTT topic, no HTTP route and no stored setting in its eight scripts. These are the contracts it does keep.

## Host contract: `display.json`

The APK.audio OS reads [`display.json`](../../display.json).

| Key | Value |
|---|---|
| `id` | `TIME-SMITHCHART` |
| `entry` | `smith_chart_clock.html` |
| `kind` / `class` | `web` / `artifact` |
| `group` / `subGroup` | `Big Picture` / `Clock Faces` |
| `topic` | `APK.audio/Gui/Display/SmithChartClock` |
| `autostart` | `false` |

The Clock window frames the page by path: `OS.SMITH_CLOCK_PAGE` in `PODS/POD.THIN/OS/Clock/mount-clock/mount-clock.js:26`.

## App description (inputs, outputs, controls)

`window.APKSoftapp.describe({...})`, `js/frame.js:476`.

| Kind | Name | From / to |
|---|---|---|
| Input | The time | Browser clock while LIVE; else sliders, preset or time lapse |
| Input | Wheel assignment | The angle and length pickers beside each slider |
| Output | The chart | Canvas, parameter strip and day-history readouts |
| Output | Snapshot PNG | `smith-chart-clock-<ms>.png` download |
| Output | Audio Tick | A short tone each second |
| Control | LIVE / CUSTOM, time lapse, presets, zoom and pan, plot pair, trail, layers, colour engine | |

Declared problem codes: `unsupported_browser`, `script_error`. `unsupported_browser` is raised when Web Audio is absent (`js/canvas-view.js:152`).

## Vendored shared contracts

| File | Loaded at |
|---|---|
| `vendor/apk-contracts/apk-contracts.global.js` | `smith_chart_clock.html:408` |
| `vendor/apk-softapp/apk-softapp.js` | `smith_chart_clock.html:409` |

Both are generated copies from the monorepo. Do not edit them here.

## Script load order

`smith_chart_clock.html:410`–`417` loads `rf-math`, `state-controls`, `canvas-view`, `render-chart`, `render-loci`, `render-pivot`, `lapse-corners`, `frame`. They are classic scripts that share one global scope, so the order is part of the contract.

## Data tables in the code

| Table | What it fixes | Kept at |
|---|---|---|
| `PALETTE` | Every recolourable colour, with its label | `js/rf-math.js:10` |
| `HAND_MAGS` | Default radius of each wheel: minute 0.95, second 0.85, hour 0.60, date 0.45, month 0.30, year 0.18 | `js/rf-math.js:37` |
| `GRID_MAJOR` / `GRID_MINOR` | Resistance and reactance gradations; no value in both | `js/rf-math.js:53` |
| `PLOT_PAIRS` | Seven wheel pairs that make a locus | `js/rf-math.js:85` |
| `RADIAL_SCALES` | Eleven rulers, each with `rhoOf` and `valueOf` | `js/rf-math.js:429` |
| `LAPSE_SPANS` | `day`, `week` (starts Sunday), `year` | `js/lapse-corners.js:10` |

## RF conventions (the external standard)

| Relation | Kept at |
|---|---|
| `z = (1 + Γ) / (1 − Γ)`, reference `Z0 = 50 Ω` | `SmithMath.gammaToImpedance`, `js/rf-math.js:192` |
| `y = 1/z` | `SmithMath.gammaToAdmittance`, `js/rf-math.js` |
| `SWR = (1 + |Γ|) / (1 − |Γ|)` | `swrFromRho`, `js/rf-math.js:427` |
| Return loss `−20 log10 |Γ|` | `SmithMath.buildDayPath`, `js/rf-math.js:344` |

The composite of two wheels is their vector sum divided by the sum of their lengths, so it stays in the unit circle (`SmithMath.compositePolar`, `js/rf-math.js:326`).

## Test contract

`npm test` runs `test/smith.test.mjs` with Node and no dependencies. It runs the page script headless and checks SWR, the rulers, the grid, the hands and the plot pairs.
